# Spring Boot Request Lifecycle: Client to Database and Back

> "Write programs that do one thing and do it well. Write programs to work together."
> — Doug McIlroy, the Unix philosophy
>
> *Filters, interceptors, advices, converters: a pipeline of small single-purpose pieces.*

How a single HTTP request travels through a Spring Boot app: Tomcat, filters, `DispatcherServlet`, `RequestBodyAdvice`, interceptors, the controller, AOP, the service and repository layers — and back out via message converters and `ResponseBodyAdvice`, both on the happy path and when something throws. Also covers the supporting beans (`HandlerAdapter`, `WebMvcConfigurer`, `Validator`, `ConversionService`, `ObjectMapper`, CORS, async support) that make each step work.

![All three paths in one diagram: forward path (Tomcat through Controller/Service/Repository), the happy return path, and the exception path via HandlerExceptionResolvers, all rejoining the same message-converter/ResponseBodyAdvice pipeline](images/spring-request-lifecycle-eraser.png)

Editable version (Eraser.io): [Spring Boot Request Lifecycle](https://app.eraser.io/workspace/JLgRjFjapzOnrAqixpQO?diagram=S9_Mqhh6nfC8pv5etzj9&layout=canvas).

## The forward path (request coming in)

See [http-connections-and-tomcat-threading](http-connections-and-tomcat-threading.md) for what happens *before* step 1 below — TCP/TLS keep-alive, HTTP/2 streams, and how Tomcat's poller threads decide when a worker thread picks up the request.

1. **Client → Tomcat**: the embedded servlet container accepts the raw HTTP connection and hands the request into the servlet pipeline. Tomcat doesn't know anything about Spring yet — it only knows "servlets" and "filters."
2. **Filters** (`jakarta.servlet.Filter`): a chain of filters runs before Spring MVC gets involved at all. Filters are part of the servlet spec, not Spring-specific — the same mechanism exists in any Java EE app. Typical uses: CORS headers, request logging, auth token extraction, wrapping request/response streams for later re-reading. **Spring Security is one of these filters** (see "Where Spring Security sits" below). Order matters: Spring Boot registers the security chain at order -100, while a plain `@Component` filter gets the lowest precedence and so runs *after* it; use `@Order` or a `FilterRegistrationBean` to put a logging filter in front.
3. **DispatcherServlet**: itself just a `Servlet`, registered as the last stop in that filter chain. This is Spring MVC's *front controller* — the single entry point every request funnels through.
4. **HandlerMapping**: `DispatcherServlet` asks a `HandlerMapping` (usually `RequestMappingHandlerMapping`) which controller method matches this URL + HTTP method, and which `HandlerInterceptor`s apply to this specific route.
5. **Interceptors — `preHandle()`**: unlike filters, interceptors are Spring MVC-specific and only run for requests that were mapped to a *handler* (a controller method, or the static-resource handler that Spring Boot 3.2+ falls back to for unmatched URLs). Common use: authorization checks that need to know *which controller* is being called. Interceptors run in registration order; if one's `preHandle` returns `false`, it must write the response itself, and the rest of the chain, including the controller, is skipped.
6. **Argument resolution, `RequestBodyAdvice`, and message converters (deserialize)**: before the controller method runs, Spring builds its arguments. For an `@RequestBody` parameter, `RequestResponseBodyMethodProcessor` first calls any registered `RequestBodyAdvice` bean's `beforeBodyRead()` — a chance to wrap or replace the raw input stream (e.g. decrypt the body) before anything else sees it. It then hands that stream to an `HttpMessageConverter` (e.g. Jackson's `MappingJackson2HttpMessageConverter`) to turn the raw JSON bytes into your DTO class, and finally calls the same advice's `afterBodyRead()` with the fully-converted object — a chance to mutate it (trim strings, normalize fields) before the controller ever sees it. If the body is empty, `handleEmptyBody()` runs instead, letting the advice supply a default object rather than `null`. `@PathVariable`/`@RequestParam` are resolved separately, via `ConversionService`/`Formatter` beans rather than message converters (see "Other important beans" below). If the body can't be parsed, `HttpMessageNotReadableException` is thrown here, and a failed `@Valid` throws `MethodArgumentNotValidException`; both happen *before* the controller or any transaction starts. (`MappingJackson2HttpMessageConverter` is the Spring 6 / Spring Boot 3 class; Spring Framework 7 / Boot 4 move to Jackson 3 and rename it `JacksonJsonHttpMessageConverter`.)
7. **Controller**: your method runs, with all arguments already resolved.
8. **AOP proxy**: if the controller calls a `@Transactional` service (or anything else AOP-advised — `@Cacheable`, a custom `@Aspect`), it isn't calling the real object directly — it's calling a Spring-generated proxy wrapping the real bean. The proxy runs "before" logic (start a transaction) before your actual code runs.
9. **Service**: business logic executes, inside that proxy's wrapper.
10. **Repository → DB**: Spring Data JPA (or whatever's in use) issues the actual query.

```kotlin
// 2. Filter — servlet-spec level, runs for every request regardless of routing
class RequestLoggingFilter : Filter {
    override fun doFilter(req: ServletRequest, res: ServletResponse, chain: FilterChain) {
        log.info("incoming: {}", req)
        chain.doFilter(req, res)        // -> next filter, then eventually DispatcherServlet
        log.info("outgoing: {}", res)   // runs on the way back out (skipped if doFilter throws)
    }
}

// 5. Interceptor — Spring MVC-specific, only for requests that matched a handler
class AuthInterceptor : HandlerInterceptor {
    override fun preHandle(req: HttpServletRequest, res: HttpServletResponse, handler: Any): Boolean =
        isAuthorized(req, handler)      // false short-circuits the request here
}

// 6. RequestBodyAdvice — input-side mirror of ResponseBodyAdvice, wraps the @RequestBody read
@RestControllerAdvice
class DecryptingBodyAdvice : RequestBodyAdvice {
    override fun supports(param: MethodParameter, targetType: Type, converterType: Class<out HttpMessageConverter<*>>) =
        true                            // apply to every @RequestBody

    override fun beforeBodyRead(input: HttpInputMessage, param: MethodParameter, targetType: Type, converterType: Class<out HttpMessageConverter<*>>) =
        decrypt(input)                  // runs before the message converter parses JSON

    override fun afterBodyRead(body: Any, input: HttpInputMessage, param: MethodParameter, targetType: Type, converterType: Class<out HttpMessageConverter<*>>) =
        body                            // runs after conversion, before the controller sees it

    override fun handleEmptyBody(body: Any?, input: HttpInputMessage, param: MethodParameter, targetType: Type, converterType: Class<out HttpMessageConverter<*>>) =
        body                            // called instead of the above when there's no request body at all
}

// 7-9. Controller calling a @Transactional service through an AOP proxy
@RestController
class OrderController(private val orderService: OrderService) {  // injected: a proxy, not the raw bean
    @PostMapping("/orders")
    fun placeOrder(@Valid @RequestBody request: OrderRequest): OrderResponse =
        orderService.placeOrder(request)
}

@Service
class OrderService {
    @Transactional                      // the proxy starts the transaction before this runs
    fun placeOrder(request: OrderRequest): OrderResponse { TODO() }
}
```

## Where Spring Security sits

Spring Security is not part of Spring MVC: it is a **servlet filter**. Spring Boot registers a bridge that hands each request to `FilterChainProxy`, which picks a `SecurityFilterChain` (an ordered list of security filters: CSRF, authentication, `ExceptionTranslationFilter`, `AuthorizationFilter`, ...) and runs it *before* `DispatcherServlet` is ever reached.

That placement decides who handles a security failure:

- **Not authenticated** (no or bad token): an `AuthenticationException` is caught by `ExceptionTranslationFilter`, which calls the `AuthenticationEntryPoint` and writes **401** (for a bearer token, with a `WWW-Authenticate` header).
- **Authenticated but not allowed** by a URL rule: an `AccessDeniedException` is caught by the same filter, which calls the `AccessDeniedHandler` and writes **403**.
- In both cases `DispatcherServlet`, interceptors and **`@ControllerAdvice` never run**: advice only wraps controller invocation, and the request never got there. Customise the JSON body by supplying your own entry point and access-denied handler, not an `@ExceptionHandler`.
- **Method security is different.** `@PreAuthorize` runs *inside* the controller or service (an AOP proxy), so its `AccessDeniedException` propagates like any other exception to the `HandlerExceptionResolver`s. A catch-all `@ExceptionHandler(Exception::class)` then swallows it and turns a 403 into a 500; handle `AccessDeniedException` explicitly or rethrow it.
- **CORS preflight (`OPTIONS`) requests carry no credentials**, so the CORS filter must run before the security filters (`http.cors()`), or every preflight gets a 401.

## The return path (happy path, response going out)

11. **DB → Repository → Service**: the result bubbles back up as a normal Java return value.
12. **AOP proxy (commit)**: control returns to the proxy, which runs its "after" logic — commits the transaction (or rolls back on exception, see below).
13. **Controller returns**: your method returns a Java object (a DTO, or `ResponseEntity<T>`).
14. **Return value handling + message converters (serialize)**: a `HandlerMethodReturnValueHandler` recognizes the return type and, for `@ResponseBody`/`@RestController`, hands the object to an `HttpMessageConverter` to serialize it to JSON bytes.
15. **`ResponseBodyAdvice`**: right before those bytes are written, every registered `ResponseBodyAdvice` bean gets a `beforeBodyWrite()` callback with the object about to be serialized. This is the hook for globally wrapping every response in a standard envelope or adding metadata, without touching every controller.
16. **Interceptors — `postHandle()` then `afterCompletion()`**: both run in *reverse* registration order. `postHandle` runs only after the controller succeeds and is skipped on any exception; `afterCompletion` runs for every interceptor whose `preHandle` returned `true`, whether or not an exception occurred. For `@ResponseBody`/`ResponseEntity` the body has already been written by step 14, so `postHandle` is too late to change the body or, once the response is committed, the headers.
17. **Filters (response side)**: control unwinds back through the same filter chain in reverse — filters get a chance to touch the outgoing response too (add a header, log the final status).
18. **Tomcat → Client**: bytes go out over the socket.

```kotlin
// 15. ResponseBodyAdvice — global hook over every @ResponseBody / ResponseEntity result
@RestControllerAdvice
class EnvelopeAdvice : ResponseBodyAdvice<Any> {
    override fun supports(returnType: MethodParameter, converterType: Class<out HttpMessageConverter<*>>) =
        true                            // apply to every response

    override fun beforeBodyWrite(body: Any?, returnType: MethodParameter, mediaType: MediaType,
                                 converterType: Class<out HttpMessageConverter<*>>,
                                 request: ServerHttpRequest, response: ServerHttpResponse): Any =
        Envelope(body)                  // wrap every response the same way
}
```

## The exception path

See also: [exception-handlers](exception-handlers.md) for handler matching order, `ProblemDetail`, and the failures the resolver chain never sees.

An exception can be thrown from the controller, the service, the repository, or the AOP proxy itself (e.g. a `@Transactional` rollback). Wherever it happens, it propagates up as a normal Java exception through the AOP proxy — which sees it and rolls back the transaction instead of committing — and out of the controller method. It never reaches steps 13-16 through the normal path.

Instead, `DispatcherServlet` catches it and hands it to its ordered chain of `HandlerExceptionResolver`s:

- **`ExceptionHandlerExceptionResolver`** — looks for a matching `@ExceptionHandler` method. It checks the *current controller* first (a local `@ExceptionHandler` inside that same class), then falls back to any `@ControllerAdvice`/`@RestControllerAdvice` beans. If multiple candidates match, the most specific matching type in the exception's class hierarchy wins.
- **`ResponseStatusExceptionResolver`** — handles exceptions annotated with `@ResponseStatus`, or thrown as `ResponseStatusException`.
- **`DefaultHandlerExceptionResolver`** — handles Spring's own built-in exceptions (unsupported HTTP method, unreadable body, failed `@Valid`, no resource found), mapping them to sensible status codes (405, 400, 400, 404).

Resolvers are tried **in that order and the first one to handle the exception wins**. Two consequences that bite: a catch-all `@ExceptionHandler(Exception::class)` matches *everything*, so it runs before the other two resolvers and turns Spring's own 400s and 404s and every `ResponseStatusException` into whatever the catch-all returns (usually 500); extend `ResponseEntityExceptionHandler` to keep the built-in mappings. And the second and third resolvers only call `response.sendError(status)`, so the JSON body then comes from Spring Boot's `/error` page (`BasicErrorController`), not from your advice.

**If no resolver handles it**, `DispatcherServlet` rethrows, `afterCompletion` still runs (with the exception), the exception propagates up through the filter chain, and Tomcat forwards to `/error`, which yields a 500. Filter code after `chain.doFilter(...)` is skipped unless it is in a `finally`.

The mirror-image gap: an exception thrown **in a filter** never reaches `DispatcherServlet`, so `@ControllerAdvice` cannot see it. It goes straight to the container's `/error` page. (To route it through your advice anyway, inject the `HandlerExceptionResolver` bean into the filter and call `resolveException(...)`.)

```kotlin
@RestControllerAdvice
class GlobalExceptionHandler {
    @ExceptionHandler(EntityNotFoundException::class)
    fun handleNotFound(ex: EntityNotFoundException): ResponseEntity<ErrorResponse> =
        ResponseEntity.status(404).body(ErrorResponse(ex.message))
}
```

The detail that's easy to miss: **whatever the `@ExceptionHandler` method returns still goes through the exact same message-converter and `ResponseBodyAdvice` pipeline as a normal response** (steps 14-15 above) — an error DTO gets serialized to JSON and can still be globally rewrapped by the `EnvelopeAdvice` above, same as any success response. After that, it flows through interceptors' `afterCompletion` (not `postHandle`, which is skipped on exception) and back through the filter chain exactly like the happy path. Because a resolver handled it, `afterCompletion` receives `ex = null`. The transaction was already rolled back by the proxy before any of this: a `@Transactional` method rolls back on a `RuntimeException` or `Error`, but not, by default, on a checked exception.

## Real-life analogy

Think of an airport. Each element below is labelled with what it stands for.

- The terminal building that lets any traveller in (**Tomcat**).
- The terminal-wide security checkpoint: ID check, metal detector, the same for every airline (**servlet filters, including the Spring Security chain**). Turn a traveller away here and the airline never hears about it: no gate agent, no customer-service desk (**no `DispatcherServlet`, no `@ControllerAdvice`**).
- The central information desk that reads your ticket and points you to a gate (**`DispatcherServlet` with `HandlerMapping`**).
- One airline's check-in staff, who only see travellers booked on their flights and can stop you before the gate (**interceptors: `preHandle`, returning `false` to stop you**). When you leave, they log your departure in reverse order of how you met them (**`postHandle` / `afterCompletion`**).
- The gate agent (**the controller**), who first has your boarding pass scanned and checked for being readable and complete (**argument resolution: the message converter and `@Valid`**).
- A supervisor quietly opening the log book before the gate agent's shift and closing it after (**the AOP proxy starting and committing a `@Transactional` transaction**).
- The airline's operations desk doing the real work (**the service**), and its reservation system (**the repository and database**).
- The automatic boarding-pass printer turning your reservation record into a physical slip (**the message converter serialising the response**), and a customs stamp applied to every outgoing passenger's paperwork, whatever the airline (**`ResponseBodyAdvice`**).
- If something goes wrong at the gate, you are redirected to a customer-service desk that issues a *replacement* slip (**the `@ExceptionHandler` and its error DTO**), which still gets the customs stamp and still leaves through the checkpoint. If no desk can help, the terminal's general-enquiries counter prints a generic apology (**Tomcat's `/error` page**).

## Other important beans in the pipeline

Beyond the components named in the steps above, these beans do most of the remaining heavy lifting and are worth recognizing by name:

| Bean | Role |
|---|---|
| `HandlerAdapter` (`RequestMappingHandlerAdapter`) | `DispatcherServlet` never calls the controller directly — it delegates to this. It resolves every argument (via the registered `HandlerMethodArgumentResolver`s) and applies the return value (via `HandlerMethodReturnValueHandler`s), which is what actually triggers the message-converter steps. |
| `WebMvcConfigurer` | The central customization hook — override its methods to register your own interceptors, message converters, CORS mappings, formatters, and argument resolvers in one place instead of scattering unrelated `@Bean` definitions. |
| `Validator` (`LocalValidatorFactoryBean`) | Runs Bean Validation (`@Valid`/`@Validated`) against a resolved `@RequestBody`/`@ModelAttribute` argument, after `RequestBodyAdvice.afterBodyRead()` but before the controller runs. A failure throws `MethodArgumentNotValidException`, caught by `ExceptionHandlerExceptionResolver` like any other exception. |
| `ConversionService` / `Formatter<T>` | Converts `@PathVariable`/`@RequestParam` strings into typed arguments (e.g. `"2024-01-01"` → `LocalDate`) — the non-body counterpart to `HttpMessageConverter`, used for anything that isn't a `@RequestBody`. |
| `ObjectMapper` | The actual Jackson serializer/deserializer that `MappingJackson2HttpMessageConverter` delegates to for both directions. Customize it (naming strategy, date format, unknown-property handling) via a `Jackson2ObjectMapperBuilderCustomizer` bean rather than replacing the converter by hand. |
| `CorsConfigurationSource` | The central CORS policy, consulted by `HandlerMapping` for preflight (`OPTIONS`) requests and by the CORS filter — configure allowed origins/methods once instead of scattering `@CrossOrigin` across controllers. |
| `AsyncTaskExecutor` / `WebAsyncManager` | Backs async controller return types (`Callable<T>`, `DeferredResult<T>`, `CompletableFuture<T>`). The request thread is released back to Tomcat's pool while the work runs elsewhere; once it completes, the response resumes through the same interceptor/message-converter pipeline as any other request. |

## Common gotchas

- **AOP self-invocation**: `@Transactional` (and other AOP advice) only takes effect when the method is called *through the proxy* — i.e., from another bean. Calling `this.placeOrder(...)` from another method inside the *same* class bypasses the proxy entirely, silently skipping the transaction.
- **Filters vs. interceptors**: filters run for every request Tomcat receives, whether or not it matches a Spring handler (they run even for 404s); interceptors only run for requests that were mapped to a handler, which in Spring Boot 3.2+ includes the static-resource fallback that answers unmatched URLs with a 404.
- **`postHandle` vs. `afterCompletion`**: `postHandle` is skipped whenever an exception occurred or a `preHandle` returned `false`; `afterCompletion` runs for every interceptor whose `preHandle` returned `true`, making it the right place for cleanup logic that must happen unconditionally (e.g. closing a resource opened in `preHandle`). An interceptor whose own `preHandle` returned `false` does not get its `afterCompletion`.
- **Async requests run the pipeline twice**: for a `Callable`/`DeferredResult` the first dispatch ends with `afterConcurrentHandlingStarted` (on `AsyncHandlerInterceptor`) instead of `postHandle`/`afterCompletion`, and the result is processed on a second dispatch where `preHandle` runs again.
- **Exceptions thrown in a filter or in the security chain bypass `@ControllerAdvice`**, and a catch-all advice handler hides Spring's own 4xx errors (see "The exception path").

## Choosing where to put cross-cutting logic

| Question | Servlet filter | Real-life example (filter) | Interceptor | Real-life example (interceptor) | AOP / `@ControllerAdvice` | Real-life example (AOP / advice) |
|---|---|---|---|---|---|---|
| Must it run for **every** request, even ones that match no controller? | Yes: runs before routing | Request logging that must also record 404s and 401s | No: only mapped handlers | Per-route metrics for real endpoints only | No: only controller/bean calls | Not applicable to unmatched URLs |
| Does it need to know **which controller method** will run? | No: it sees only the raw request | A rate limiter keyed by client IP | Yes: receives the handler | An `@RequiresTenant` annotation check that reads the method's annotations | Yes: the advice or aspect targets annotated methods | A `@Transactional` or `@Cacheable` annotation on a service method |
| Must it **wrap or replace the request/response stream**? | Yes: can substitute request and response wrappers | Decompressing or caching the body so it can be read twice | No | Not possible | Partly: `RequestBodyAdvice` / `ResponseBodyAdvice` for `@RequestBody`/`@ResponseBody` only | Wrapping every response in a standard envelope |
| Must it handle **errors thrown inside controllers** in one place? | No: it never sees exceptions the resolvers handled | Not applicable | Only observe, in `afterCompletion` | Record the duration and the exception for metrics | Yes: `@ExceptionHandler` in `@ControllerAdvice` | One error DTO for every `EntityNotFoundException` |
| Is it **authentication** (who are you)? | Yes: Spring Security's filter chain | Bearer-token validation returning 401 | Rarely: too late, after mapping | Not recommended | No | Not applicable |
