# TOTP (Time-based One-Time Password)

> "Something you know, something you have, something you are."
> — the classic three-factors-of-authentication maxim
>
> *TOTP is the "something you have" — which is why it complements a password rather than replacing it.*

See also: [passkeys](passkeys.md) for a contrasting authentication mechanism — passkeys use an asymmetric key pair with no shared secret; TOTP, covered here, still relies on one.

TOTP (RFC 6238) is the algorithm behind the rotating 6-digit codes from apps like Google Authenticator, Authy, or 1Password. Unlike a passkey, it's still built on a shared secret — both your phone and the server hold the exact same secret key. What makes the code useful as a one-time credential is combining that secret with the current time.

## How it works

![Both the authenticator app and the server independently compute HMAC-SHA1 over the same shared secret and time step, arriving at the same 6-digit code without any network call](images/totp-shared-secret-time-step.png)

1. **Enrollment**: when you turn on 2FA, the server generates a random secret (RFC 4226 recommends 160 bits, from a CSPRNG) and shows it to you as a QR code encoding a URI like `otpauth://totp/Example:user@example.com?secret=BASE32SECRET&issuer=Example&algorithm=SHA1&digits=6&period=30`. Your authenticator app scans it and stores that same secret. From this point on, server and app both hold an identical copy. (Many apps ignore `algorithm`, `digits` and `period` and always use SHA-1, 6 digits and 30 s, so changing them risks a code that never matches.)
2. **Time steps**: time is divided into fixed 30-second intervals. The current "time step" is just `floor(current_unix_time / 30)` — an integer that both sides can compute independently, with no network call, as long as their clocks are roughly in sync.
3. **The algorithm (it's HOTP underneath)**: TOTP is literally HOTP (HMAC-based OTP, RFC 4226) with the usual incrementing counter replaced by that time step. Compute `HMAC-SHA1(secret, time_step)`, where the time step is written as an 8-byte big-endian integer, to get a 20-byte hash. Then "dynamic truncation": the low 4 bits of the hash's last byte give an offset (0-15); take the 4 bytes starting there, clear the top bit (so the number is never negative), and take the result mod 10⁶ to get a 6-digit code (zero-padded). SHA-1 is broken for collisions, but HMAC-SHA1 is not affected by that, which is why it is still the default; RFC 6238 also defines SHA-256 and SHA-512 variants.
4. **Both sides compute independently**: because the secret and the time step are the only inputs, and both sides already have both, the server and your phone each compute the same 6-digit code entirely on their own — that's exactly why the app works with no internet connection.
5. **Verification with a small drift window**: since device clocks can be slightly out of sync (and a user takes a few seconds to type), the server checks the submitted code against the current time step and usually one step either side, tolerating roughly ±30 seconds of drift. RFC 6238 only requires allowing for network delay, so the window should stay small: each extra step makes a blind guess more likely to land (3 live codes means 3 in 1,000,000 per attempt, not 1).
6. **Make a code single-use and rate-limit attempts**: the verifier must not accept a second attempt with the same code (store the last accepted time step per account and reject any code from that step or earlier), and it needs a lockout or throttle on failed attempts, because 10⁶ possible codes are easy to guess without one.

## Real-life analogy

Two people each own an identical combination-lock dial (**the phone's authenticator app and the server's verifier**), built with the same secret gear ratio (**the shared secret from enrollment**) and wired to the same wall clock (**the current Unix time**). Every 30 seconds the dial's combination changes (**the time step ticks over and a new code appears**), and because both dials share the gearing and the clock they land on the same combination at the same moment, without either person ever communicating with the other (**no network call**). Anyone who copies the gear ratio can build a working dial (**a leaked secret database lets an attacker generate codes forever**), and a dial that runs a minute slow still works if the lock accepts the neighbouring combination too (**the ±1 step drift window**).

## Why TOTP is not phishing-resistant (the key contrast with passkeys)

A TOTP code is just a string of digits — exactly like a password. A phishing site can prompt you for it and relay it to the real site within its 30-second validity window ("real-time OTP relay phishing": a reverse-proxy toolkit such as Evilginx sits between you and the real site, forwards your password and code, and then steals the resulting session cookie, so even the login that follows is hijacked). Passkeys are immune to exactly this: the browser cryptographically binds the signature to the real origin, so a phishing site can't obtain a usable signature at all, whereas a TOTP code carries no such binding — it's valid wherever it's typed.

There's also a breach-blast-radius difference: TOTP's secret is symmetric, so if the server's secret database leaks, an attacker can generate valid codes for every affected account indefinitely. A passkey server only ever stores a public key, which is useless for producing a valid signature even if leaked.

## Choosing a second factor: SMS, TOTP or passkey?

| Question to ask | SMS code | TOTP app | Passkey |
|---|---|---|---|
| Does it need to resist real-time phishing? | No: the code is typed anywhere. *Example: a fake bank page asks for the texted code and relays it.* | No: same, with a 30 s window. *Example: an Evilginx proxy forwards the six digits within a second.* | Yes: the signature is bound to the real origin. *Example: a lookalike domain is never even offered your passkey.* |
| Must it work with no signal or data? | No, needs a carrier. *Example: travelling abroad with roaming off.* | Yes, the phone only needs a clock. *Example: a flight or a basement server room.* | Yes, local unlock plus a signature. *Example: logging in over a captive-portal Wi-Fi.* |
| How bad is a leak of the server's database? | Phone numbers only. *Example: the leak exposes who to spam, not how to log in.* | Severe: the stored secrets mint every user's codes. *Example: a seed table lets an attacker pass 2FA for every account.* | Harmless: only public keys. *Example: a dumped key table cannot sign anything.* |
| Can users be reached with no smartphone or app? | Yes, any phone. *Example: an older customer with a feature phone.* | No, needs an authenticator app. *Example: a field engineer with a locked-down device.* | Needs a device with an authenticator or a security key. *Example: a kiosk needs a hardware key.* |
| Is SIM-swap or carrier interception in your threat model? | Exposed. *Example: an attacker ports the victim's number.* | Not applicable, no carrier. *Example: a swapped SIM changes nothing about the app.* | Not applicable. *Example: the number is irrelevant to the key.* |

TOTP is the sensible default second factor when passkeys are not yet an option; use SMS only as a fallback, and prefer passkeys wherever the user's devices allow.

## Why it's still worth using

TOTP sits in a useful middle tier: far better than SMS-based OTP (no carrier in the loop at all, so it's immune to SIM-swap attacks and cellular interception, and it works fully offline), even though it's weaker than passkeys against real-time phishing.

## See also

- [dev-random-and-entropy](dev-random-and-entropy.md) — where the shared secret's randomness has to come from, and why a predictable secret defeats TOTP entirely.
- [auth-mechanisms-evolution](../system-design/auth-mechanisms-evolution.md) — how TOTP fits into the broader authentication timeline, and what replaced it.
