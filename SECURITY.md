# Security Policy

## Supported Versions

This project is maintained by a single developer. Only the latest version on the `main` branch receives security fixes.

| Version         | Supported |
| --------------- | --------- |
| latest (`main`) | ✅        |
| older commits   | ❌        |

## Reporting a Vulnerability

**Please do not open a public issue for security problems.**

Report them privately through GitHub's
[Private vulnerability reporting](https://github.com/Koaio/fivem-debugprint/security/advisories/new)
(**Security** tab → **Report a vulnerability**).

Please include:
- a short description of the issue and its impact,
- the input or code that triggers it (a minimal reproduction is ideal),
- whether it happens client-side, server-side, or both.

I aim to acknowledge reports within **7 days**. Fixes are made on a best-effort basis, and you will be credited in the advisory unless you prefer otherwise.

## Scope

**In scope**
- A crafted Lua value (table, metatable, userdata, proxy…) that makes `debugPrint` crash, hang, or consume excessive CPU/memory despite `maxDepth` and the other safeguards.
- A bug in `debugPrint` that exposes data it should not, or that runs code it should not (e.g. unexpectedly triggering metamethods).

**Out of scope**
- Sensitive data printed because `debugPrint` was called on it. Removing debug calls from production code, especially client-side, where anyone can read the F8 console, is the integrator's responsibility.
- Issues in FiveM / CitizenFX itself. Report those to Cfx.re.
