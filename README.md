# Awesome Password Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of high-quality resources for password security — standards, password managers, two-factor authentication, passkeys, and practical tools.

Password security is one of the highest-leverage parts of personal and organizational security: most account takeovers still start with a weak, reused, or breached password. This list collects the references worth actually reading and the tools worth actually using.

## Contents

- [Standards & Guidance](#standards--guidance)
- [Understanding Password Strength](#understanding-password-strength)
- [Password Managers](#password-managers)
- [Two-Factor Authentication & Passkeys](#two-factor-authentication--passkeys)
- [Breach Awareness](#breach-awareness)
- [Tools](#tools)

## Standards & Guidance

- [NIST SP 800-63B — Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — the modern reference. Recommends long passphrases, breach-corpus checks, and *removes* mandatory composition rules and periodic forced rotation.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — practical implementation guidance for developers.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — how to hash passwords (argon2id, scrypt, bcrypt) correctly.

## Understanding Password Strength

- [zxcvbn](https://github.com/dropbox/zxcvbn) — Dropbox's realistic password-strength estimator that models actual guessing instead of naive entropy.
- [EFF Diceware word lists](https://www.eff.org/dice) — generate strong, memorable random passphrases.
- [How key stretching works (PBKDF2/bcrypt/scrypt/argon2)](https://en.wikipedia.org/wiki/Key_stretching) — why slow hashing matters for stored passwords.

## Password Managers

- [Bitwarden](https://bitwarden.com/) — open-source, audited, free tier, self-hostable.
- [KeePassXC](https://keepassxc.org/) — offline, open-source, local database.
- [Proton Pass](https://proton.me/pass) — end-to-end encrypted, from the Proton ecosystem.
- [1Password](https://1password.com/) — widely used commercial manager with strong UX.

## Two-Factor Authentication & Passkeys

- [passkeys.dev](https://passkeys.dev/) — developer-focused guide to FIDO2/WebAuthn passkeys.
- [FIDO Alliance](https://fidoalliance.org/) — the standards body behind passkeys and hardware security keys.
- [TOTP RFC 6238](https://datatracker.ietf.org/doc/html/rfc6238) — the time-based one-time-password standard behind authenticator apps.

## Breach Awareness

- [Have I Been Pwned](https://haveibeenpwned.com/) — check whether your accounts appear in known breaches; its range API uses k-anonymity so the full hash never leaves your machine.

## Tools

- [Have I Been Pwned — Pwned Passwords](https://haveibeenpwned.com/Passwords) — check a password against billions of breached hashes via k-anonymity.
- [zxcvbn demo](https://lowe.github.io/tryzxcvbn/) — interactive guess-estimation in the browser.
- [PwdFortress — Password Strength Checker](https://www.pwdfortress.com/en/tools/password-strength-checker) — browser-based strength estimator (runs client-side; pairs entropy estimation with breach-exposure checks).
- [Check My Password](https://check-my-password.com) — real-time password strength analysis with crack-time estimates, blocked-common-password detection, and 100% client-side processing — your password never leaves the browser.

## Contributing

Suggestions and additions are welcome — open an issue or pull request. Keep entries to genuinely useful, well-maintained resources.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
