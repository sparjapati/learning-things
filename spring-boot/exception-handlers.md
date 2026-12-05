# Exception Handlers in Spring Boot

When code behind a controller throws, *something* has to turn that exception into an HTTP response: a status code, a body, and a log line. Spring MVC does this with an ordered chain of **exception resolvers**, the most important of which runs your `@ExceptionHandler` methods (local to one controller, or global in a `@ControllerAdvice`). This note covers who gets the exception, in what order, what the client sees, and the places the chain cannot reach.

See also: [spring-request-lifecycle](spring-request-lifecycle.md) for where this sits in the full request path, and [spring-execution-contexts-and-hooks](spring-execution-contexts-and-hooks.md) for exceptions thrown outside a request thread (`@Async`, `@Scheduled`, transaction hooks), which never reach these handlers.

## Real-life analogy: the complaints desk

- A problem on the factory floor (**an exception thrown in a service or repository**) travels up to the shop counter (**`DispatcherServlet`, which catches whatever escapes the controller method**).
- The counter tries a fixed list of desks in order (**the `HandlerExceptionResolver` chain**). First the department's own help desk (**a local `@ExceptionHandler` inside the controller that handled the request**), then the company-wide complaints office (**`@ControllerAdvice` beans, tried in `@Order` order**), then the printed policy card for well-known cases (**`ResponseStatusExceptionResolver` and `DefaultHandlerExceptionResolver`, which map `@ResponseStatus`, `ResponseStatusException` and Spring's own exceptions to a status code**).
- The first desk that accepts the complaint writes the reply letter (**the handler's return value becomes the response**), and that letter leaves through the same mailroom as ordinary letters (**message converters and `ResponseBodyAdvice`**).
- If no desk accepts it, the building's front-door guard hands out a generic "something went wrong" form (**the servlet container forwards to `/error`, and Spring Boot's `BasicErrorController` writes a 500**).
- Problems that happen at the entrance, before anyone reaches the counter (**exceptions in servlet filters, including the Spring Security filter chain**), are never seen by the complaints office at all; the guard deals with them (**`AuthenticationEntryPoint`, `AccessDeniedHandler`, or `/error`**).
- If the first window of the complaints office is staffed by a clerk who grabs *every* complaint (**a catch-all `@ExceptionHandler(Exception::class)` in the highest-priority advice**), cases the policy card would have answered correctly (**Spring's own 400s, 404s and 405s, and `@PreAuthorize` denials**) get the clerk's generic reply instead (**a 500**).

## The resolver chain

`DispatcherServlet` catches any exception thrown by an interceptor's `preHandle`, argument resolution, the controller method, or anything it calls, and offers it to each `HandlerExceptionResolver` in order. **The first resolver that returns a result wins**; the rest never see it.

| Order | Resolver | Handles | Body comes from |
|---|---|---|---|
| 0 | `DefaultErrorAttributes` (Spring Boot) | Nothing: it only records the exception on the request so `/error` can describe it later | n/a |
| 1 | `ExceptionHandlerExceptionResolver` | Any exception with a matching `@ExceptionHandler` method | Your handler's return value, through the normal message converters |
| 2 | `ResponseStatusExceptionResolver` | `ResponseStatusException`, and exceptions whose class is annotated `@ResponseStatus` | `response.sendError(status)`, so the body is written by `/error` |
| 3 | `DefaultHandlerExceptionResolver` | Spring MVC's own exceptions: unreadable body, `@Valid` failure, missing parameter, type mismatch, unsupported method or media type, no handler or resource found | `sendError`, so again `/error` |
| none | (nothing matched) | `DispatcherServlet` rethrows; the exception goes up through the filters to Tomcat | `/error` → `BasicErrorController`, status 500 |

Two things follow from this table:

- **A catch-all handler shadows resolvers 2 and 3.** `@ExceptionHandler(Exception::class)` matches everything, and resolver 1 runs first. Spring's own 400 / 404 / 405 mappings and every `ResponseStatusException` turn into whatever the catch-all returns, usually a 500. The fix is to extend `ResponseEntityExceptionHandler` in the same advice (below), whose more specific handlers win inside that bean.
- **`@ResponseStatus` and the default resolvers don't write your error format.** They call `sendError`, and the body comes from Spring Boot's `/error` endpoint. That body is `timestamp`, `status`, `error` and `path`; `message`, binding errors and the stack trace are left out by default (`server.error.include-message`, `include-binding-errors` and `include-stacktrace` all default to `never`).

## How a handler is chosen

1. **The controller's own `@ExceptionHandler` methods first.** A handler declared inside the controller that handled the request beats any advice.
2. **Then each `@ControllerAdvice` bean, in `@Order` / `Ordered` order** (unordered advices come last, in no guaranteed order). An advice can be limited to some controllers with `basePackages`, `assignableTypes` or `annotations`.
3. **Inside one bean, the closest exception type wins.** A handler for `OrderNotFoundException` beats one for `RuntimeException`, which beats one for `Exception`, measured by distance in the exception's class hierarchy.
4. **Across beans, the first advice with *any* match wins, not the most specific.** If advice A (higher priority) has only `@ExceptionHandler(Exception::class)` and advice B has `@ExceptionHandler(OrderNotFoundException::class)`, A handles the `OrderNotFoundException`. Keep one global advice, or give catch-all advices the lowest priority.
5. **Causes count.** If nothing matches the thrown exception itself, Spring also matches against its cause chain, so a handler for `OrderNotFoundException` still fires when that exception arrives wrapped in another one.

If the handler method itself throws, the resolver logs a warning and gives up, and the *original* exception moves on to the next resolver.

## A global handler that keeps Spring's mappings

Spring Framework 6 has a standard error body: **`ProblemDetail`**, the RFC 9457 "problem details" format (`type`, `title`, `status`, `detail`, `instance`, plus your own properties), sent as `application/problem+json`. `ResponseEntityExceptionHandler` maps every Spring MVC exception to a `ProblemDetail` with the right status. Extending it keeps those mappings while you add your own. Setting `spring.mvc.problemdetails.enabled=true` registers a bare one for you, if you don't need your own handlers.

```kotlin
/** Client mistakes: the caller referenced something wrong. Log at WARN, show the message. */
open class ClientFaultException(val code: String, message: String) : RuntimeException(message)

class OrderNotFoundException(val orderId: Long) :
    ClientFaultException("ORDER_NOT_FOUND", "Order $orderId not found")

/** The app reached a state it should never be in. Log at ERROR, alert, show a generic message. */
open class ServerFaultException(message: String, cause: Throwable? = null) : RuntimeException(message, cause)

@RestControllerAdvice
class GlobalExceptionHandler : ResponseEntityExceptionHandler() {
    private val log = logger()

    @ExceptionHandler(ClientFaultException::class)
    fun handleClientFault(ex: ClientFaultException, request: HttpServletRequest): ProblemDetail {
        log.warn("client fault code={} uri={} message={}", ex.code, request.requestURI, ex.message)
        val status = if (ex is OrderNotFoundException) HttpStatus.NOT_FOUND else HttpStatus.BAD_REQUEST
        return ProblemDetail.forStatusAndDetail(status, ex.message ?: ex.code).apply {
            setProperty("code", ex.code)
        }
    }

    // Anything not matched above. Inside this bean, Spring's own exceptions still hit the more
    // specific handlers inherited from ResponseEntityExceptionHandler, so they keep their 4xx codes.
    @ExceptionHandler(Exception::class)
    fun handleUnexpected(ex: Exception, request: HttpServletRequest): ProblemDetail {
        log.error("unhandled exception method={} uri={}", request.method, request.requestURI, ex)
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "Internal server error").apply {
            setProperty("code", "INTERNAL_SERVER_ERROR")
        }
    }
}
```

What the client sees for a missing order (response body excerpt):

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "Order 42 not found",
  "instance": "/orders/42",
  "code": "ORDER_NOT_FOUND"
}
```

Rules this handler follows:

- **A 500 never echoes `ex.message`.** Server-side messages can contain SQL, hostnames or internal ids. Log the full exception, return a generic message and a machine-readable code.
- **A 4xx can show its message only when the message was written for the user.** That is why client faults are their own exception family, separate from server faults.
- **Every handler logs.** A handler that returns a response without logging turns a production bug into a silent 500.
- **Returning `ProblemDetail` sets the status from its `status` field;** no `ResponseEntity` wrapper is needed.

## Ways to signal an error from your code

| You write | What happens | Use it when |
|---|---|---|
| `throw ResponseStatusException(HttpStatus.NOT_FOUND, "Order not found")` | `ResponseStatusExceptionResolver` (or your `ResponseEntityExceptionHandler` advice) maps it; body from `/error` or as a `ProblemDetail` | A one-off error in a controller, where a named exception class would be overkill |
| `@ResponseStatus(HttpStatus.CONFLICT) class DuplicateOrderException : RuntimeException()` | The annotation fixes the status; body from `/error` | Rarely: it ties a domain exception to HTTP and gives you no control over the body |
| A domain exception + a handler in `@RestControllerAdvice` | Your handler builds the response | The normal case: services throw domain exceptions, one advice maps them all |
| `ErrorResponseException` subclass | Carries its own `ProblemDetail`; handled by `ResponseEntityExceptionHandler` | Library code that wants a standard body without needing an advice |
| A local `@ExceptionHandler` in one controller | Wins over every advice for that controller | One controller needs a different response for an exception that everyone else maps the same way |

## Where each failure actually ends up

| Thrown from | Reaches `@ControllerAdvice`? | Who answers | Typical status |
|---|---|---|---|
| Controller, service or repository (request thread) | Yes | Your handler | Whatever the handler sets |
| `@Valid @RequestBody` failing | Yes, as `MethodArgumentNotValidException` | `ResponseEntityExceptionHandler` or `DefaultHandlerExceptionResolver` | 400 |
| Method validation on controller parameters (Spring 6.1+, e.g. `@Min` on a `@PathVariable`) | Yes, as `HandlerMethodValidationException` | Same as above | 400 |
| `@Validated` service method failing | Yes, as `ConstraintViolationException` | Only if you handle it; otherwise the catch-all or a 500 | 500 unless mapped (map it to 400 if the input came from the client) |
| No controller for the URL (Boot 3.2+) | Yes, as `NoResourceFoundException` | `DefaultHandlerExceptionResolver`, unless a catch-all swallows it | 404 |
| A servlet filter | **No**: it never reached `DispatcherServlet` | Tomcat → `/error` | 500 |
| Spring Security filter chain (not logged in, wrong role) | **No** | `AuthenticationEntryPoint` / `AccessDeniedHandler` | 401 / 403 |
| `@PreAuthorize` on a controller or service method | **Yes**, as `AccessDeniedException`, because it's thrown inside the MVC call | Your catch-all if you have one (wrongly a 500), else it propagates back to Security's `ExceptionTranslationFilter` | 403 unless a catch-all swallows it |
| `@Async` method, `@Scheduled` job | No: different thread, no request | `AsyncUncaughtExceptionHandler`, the scheduler's error handler | none: the caller already got its response |
| After the response is committed (body partly streamed) | Handler may run, but can't change the status | The connection may just be cut | whatever was already sent |

Two of these deserve a fix in every app:

```kotlin
// 1. Keep @PreAuthorize denials a 403 instead of letting the catch-all make them a 500.
@ExceptionHandler(AccessDeniedException::class)
fun handleAccessDenied(ex: AccessDeniedException): ProblemDetail =
    ProblemDetail.forStatusAndDetail(HttpStatus.FORBIDDEN, "Access denied").apply {
        setProperty("code", "FORBIDDEN")
    }

// 2. Send exceptions from your own filter through the same advice, so filters and controllers
//    share one error format.
@Component
class TenantFilter(
    @Qualifier("handlerExceptionResolver") private val resolver: HandlerExceptionResolver,
) : OncePerRequestFilter() {
    override fun doFilterInternal(request: HttpServletRequest, response: HttpServletResponse, chain: FilterChain) {
        try {
            chain.doFilter(request, response)
        } catch (ex: TenantNotFoundException) {
            resolver.resolveException(request, response, null, ex)
        }
    }
}
```

## Exceptions and transactions

By the time any handler runs, the `@Transactional` proxy around the service has already decided: it rolls back on a `RuntimeException` or `Error`, and **commits** on a checked exception unless you set `rollbackFor`. Handling an exception in an advice doesn't undo or redo anything in the database; it only shapes the response. Catching the exception inside the transactional method and returning normally means the transaction commits.

## How to decide where an error is handled

| Question | Local `@ExceptionHandler` in the controller | Domain exception + global `@RestControllerAdvice` | `throw ResponseStatusException` inline |
|---|---|---|---|
| Who throws it? | Only this controller, or a library only this controller calls | Services and repositories, used from many endpoints | The controller itself, after a check it just made |
| Real-life example | A CSV import controller turning the parser's `MalformedCsvException` into a 400 with the bad line number | `OrderService.get()` throws `OrderNotFoundException`, used by the order, invoice and refund APIs | A controller rejecting `?pageSize=5000` because the limit is 100 |
| Should the service layer know about HTTP? | No: the controller translates | No: services throw domain exceptions, the advice translates | Yes, but only the controller throws it, so that's acceptable |
| Real-life example | The parser is a plain library with no HTTP types | `OrderService` is also called from a Kafka consumer, where an HTTP status means nothing | Status is decided in the web layer, next to the parameter |
| Does the client need a documented error code? | Sometimes; one controller's special format | Yes: one consistent `code` across the whole API | Rarely: a status and a short reason are enough |
| Real-life example | A legacy partner endpoint that must keep its old XML error body | A mobile app switching on `ORDER_NOT_FOUND` vs `ORDER_CANCELLED` | An internal admin tool showing "page size too large" |
| Does the same exception need different responses on different endpoints? | Yes: this controller differs from the rest | No: same exception, same response everywhere | Not applicable: each throw site picks its own status |
| Real-life example | `/public/orders/{id}` returns 404 for someone else's order (to hide that it exists), while the admin API returns 403 | `OrderNotFoundException` is a 404 everywhere | Each endpoint chooses its own validation status |

## Common gotchas

| Symptom | Cause | Fix |
|---|---|---|
| Unknown URLs and bad JSON return 500 instead of 404 / 400 | A catch-all `Exception` handler runs before the default resolvers | Extend `ResponseEntityExceptionHandler`, or don't catch `Exception` in an advice that doesn't |
| A specific handler in one advice is ignored | Another advice with a broader match has higher priority | One global advice, or `@Order(Ordered.LOWEST_PRECEDENCE)` on catch-all advices |
| A filter's exception ignores the advice's JSON format | Filters run before `DispatcherServlet` | Delegate to the `HandlerExceptionResolver` bean from the filter |
| `@PreAuthorize` failures return 500 | The catch-all handles `AccessDeniedException` | Map it to 403 explicitly |
| `@ResponseStatus` exception's message isn't in the body | `/error` hides `message` by default | Use an advice handler, or `server.error.include-message=always` if the messages are safe to show |
| Clients see stack traces or SQL in errors | A handler returns `ex.message` for server errors | Generic message plus code for 5xx; log the details |
| Errors from an `@Async` method vanish | No request, no resolver chain | Return a `CompletableFuture`, or configure an `AsyncUncaughtExceptionHandler` |
| A checked exception left half-saved data | Checked exceptions don't roll back by default | `@Transactional(rollbackFor = [Exception::class])`, or use unchecked domain exceptions |

## Key takeaways

- `DispatcherServlet` offers an exception to a fixed chain of resolvers; your `@ExceptionHandler` methods run first, and the first resolver that handles it wins.
- Local handlers beat advices; inside one bean the closest exception type wins; across advices, the first matching advice wins.
- Extend `ResponseEntityExceptionHandler` so a catch-all doesn't turn Spring's own 4xx errors into 500s, and return `ProblemDetail` for one standard error body.
- Filters, the Security filter chain, `@Async` and `@Scheduled` are outside the chain; each needs its own handling.
- 5xx responses get a generic message and a code; only messages written for users go into 4xx responses; every handler logs.
- The transaction has already committed or rolled back before a handler runs.
