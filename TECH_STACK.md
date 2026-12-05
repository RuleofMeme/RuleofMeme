# Technology overview

This is a short orientation for people learning about the project. It intentionally omits private configuration, data schemas, internal endpoints, and administrative details.

| Area | Technology | Why it fits |
| --- | --- | --- |
| Web and shared logic | TypeScript | Keeps the browser experience and shared rules easier to maintain. |
| Development tools | Node.js | Runs the project's local development and service tooling. |
| Web delivery and edge work | Cloudflare Pages and Workers | Delivers the web experience and supports request handling near players. |
| Saved service information | Managed persistence | Keeps information available across sessions where the experience needs it. |

The table describes the current project technology at a high level. It does not expose deployment identifiers, storage layouts, service routes, credentials, or access instructions.

## Player experience goals

- Keep the first action easy to find on a phone.
- Use short labels and clear buttons; keep detailed rules available when needed.
- Make the web experience work across narrow and wide screens.
- Treat performance, accessibility, privacy, and safe sharing as ongoing work.

These are design goals, not claims that every device or operating condition has been independently certified.
