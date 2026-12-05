# Passkeys

> "The only secure password is the one you can't remember."
> — Troy Hunt
>
> *Passkeys take that to its conclusion: there is no password at all.*

## What problem they solve

Passwords have a structural flaw: they're a **shared secret** — the same string has to exist in your head and on the server, and that string alone is the entire proof of identity. That one fact creates several attack surfaces at once:

- **Phishing**: since a password is "just a string," you can be tricked into typing it into a fake site that looks real. The password itself carries no information about which site it was meant for.
- **Credential reuse**: people reuse passwords across sites; one site's breach lets attackers try the same password everywhere else ("credential stuffing").
- **Server-side breaches**: even hashed, a stolen password database is a target for offline cracking, especially for weak/common passwords.
- **Brute force / guessing**: a password is a fixed secret that can simply be guessed or tried repeatedly.
- **OTP/SMS-based MFA weaknesses**: the common fix (a second factor like an SMS code, or [TOTP](totp.md) from an authenticator app) is itself phishable (an attacker's fake site can relay the OTP in real time) and, for SMS specifically, vulnerable to SIM-swap attacks.

Passkeys eliminate the shared secret entirely. There is no string that both sides know — so there's nothing to phish, reuse, leak from a breach, or brute-force.

## How they work (WebAuthn / FIDO2)

Instead of a shared secret, a passkey is a **key pair**: a private key that never leaves your device (usually generated inside a hardware-backed secure enclave) and a public key handed to the website. Logging in means proving you hold the private key by signing a server-issued challenge — the private key itself is never transmitted.

### Registration (creating a passkey)

![Passkey registration: server sends a challenge, the device's authenticator generates a new key pair and signs the challenge, the browser returns the public key which the server stores](images/passkey-registration.png)

1. The site ("relying party") sends the browser a random challenge plus its own identity (the **rpId**, its domain, e.g. `realbank.com`).
2. The browser checks that the page's origin is allowed to use that rpId (its own domain or a parent of it), then calls the WebAuthn API, which hands off to an authenticator — the device's secure enclave (Face ID/Touch ID/Windows Hello) or an external key.
3. After a local unlock, the authenticator generates a brand-new key pair specific to this rpId and this account, and returns the public key and a credential ID. The browser adds `clientDataJSON` (the challenge and the real origin, written by the browser).
4. The browser sends that to the server, which checks the challenge is the one it issued, the origin and rpId hash are its own, and the user was verified, then stores the public key against the account. Nothing secret was ever sent over the network — a public key is safe to store in plaintext, since it can verify signatures but can't create them. (Most sites ask for no *attestation*, so the server does not learn what kind of authenticator made the key; the registration response is not a signature over the challenge by the new key.)

### Authentication (logging in)

![Passkey authentication: server sends a fresh challenge, the device unlocks the private key locally and signs it, the server verifies the signature against the stored public key](images/passkey-authentication.png)

1. The server sends a fresh random challenge.
2. The browser asks the OS for a passkey matching this exact domain; the OS prompts you to unlock it locally (fingerprint, face, or PIN) — this unlock never leaves the device either.
3. The authenticator signs, with the private key tied to that site, the **authenticator data** (a hash of the rpId, flags saying the user was present and verified, and a sign counter) followed by the hash of `clientDataJSON` (which holds the challenge and the origin the browser is really on).
4. The server runs its checks, in order: the challenge is the one it issued (and is then discarded, so it works once), the origin and rpId hash are its own, the user-verified flag is set, the signature verifies against the stored public key, and the sign counter went up (where the authenticator reports one: synced passkeys usually report 0, so the check is skipped). A valid signature proves the request came from whoever holds the matching private key, for this challenge, on this site.

When the passkey lives on a phone and you log in on a laptop, the browser uses the *hybrid* transport: a QR code plus a Bluetooth proximity check, so a remote phisher cannot relay the prompt to a victim who is not physically near the screen.

## Why this resists phishing specifically

The browser, not the website's own code, fills in the true origin (domain) into the data being signed, and the OS's passkey lookup is itself scoped to that origin. A fake site at `evil-bank.com` mimicking `realbank.com` can't even get the browser to offer up your `realbank.com` passkey — the mechanism that finds "which key applies here" is bound to the real domain, not to anything the page can influence. This is a structural difference from a password, which you can always be tricked into typing anywhere. Even if a signature for the wrong site existed, the real server would reject it: the signed data contains the origin and the rpId hash, and the server compares both with its own.

## What passkeys do not stop

- **Malware or a stolen session after login**: the passkey protects the login ceremony, not the session cookie that follows; an infostealer that lifts the cookie needs no passkey.
- **A weak recovery path**: if "I lost my device" falls back to an emailed link or an SMS code, that fallback is now the weakest link.
- **A cloned or extracted private key** (a software authenticator, a compromised sync account): the sign counter can reveal a copy that lags the original, but only where the authenticator reports a counter, and it cannot catch a copy that signs ahead.

## Synced vs. device-bound passkeys

A hardware security key keeps the private key on one physical chip forever — most secure, but losing it means losing that credential (you need a backup authenticator registered too). Most consumer passkeys today are "synced" — encrypted and synced across your own devices via your platform account (iCloud Keychain, Google Password Manager), so losing one device doesn't lock you out, while the sync itself stays end-to-end encrypted so even the cloud provider can't read the key.

## Choosing between synced and device-bound

| Question to ask | Synced passkey (iCloud Keychain, Google Password Manager) | Device-bound (hardware security key) |
|---|---|---|
| What happens when the user loses their only device? | Nothing: the passkey is on their other devices and restores on a new one. *Example: a consumer who drops a phone in a lake signs back in from the laptop.* | The credential is gone; a second registered key or a recovery process is needed. *Example: an engineer registers two keys and keeps one in a safe.* |
| Must you control exactly which authenticator is used? | No: the site cannot tell which device made it. *Example: a retailer happy to accept any phone.* | Yes: attestation can require a certified hardware key. *Example: a bank's admin console allows only approved FIDO keys.* |
| How much do you trust the user's platform account? | Inherits it: whoever controls the iCloud or Google account can get the passkeys. *Example: a family tablet signed in to one shared account.* | Independent of any cloud account; the key is one physical chip. *Example: a sysadmin whose access must not depend on a personal Google login.* |
| Does the user need it on many devices? | Yes: it follows them across devices. *Example: a shopper on phone, laptop and tablet.* | Only where the key is plugged in or tapped. *Example: a shared workstation where staff bring their own key.* |

Most consumer sites should accept synced passkeys; reserve device-bound keys, with a backup key registered, for high-assurance accounts.

## Real-life analogy

A password is a secret word whispered to a bouncer (**a shared secret, typed at login**), and the venue has to keep that same word on its guest list (**the server stores the password, even if hashed**). If the guest list leaks (**a server breach**), or you whisper it to a fake doorman next door (**phishing**), anyone holding the word gets in as you, at this venue and every other one where you used it (**credential reuse**).

A passkey is a lock cut for one building's door (**a key pair created for one site and one account**). The building keeps only the lock's design (**the public key**), which opens nothing on its own, so a stolen copy of the building's records is useless (**nothing to leak in a breach**). Your key physically won't fit a lookalike door next door (**the browser binds the signature to the real origin**), so you can't be tricked into using it in the wrong place. And the keychain only opens for your fingerprint (**local unlock with biometrics or a PIN, which never leaves the device**), so a stolen keychain is no good in someone else's hand.

## See also

- [dev-random-and-entropy](dev-random-and-entropy.md) — the kernel CSPRNG behind keypair generation, and why a device generating keys on first boot is the classic way this goes wrong.
- [auth-mechanisms-evolution](../system-design/auth-mechanisms-evolution.md) — where passkeys sit in the wider evolution from Basic auth through sessions, JWTs, OAuth/OIDC and MFA.
