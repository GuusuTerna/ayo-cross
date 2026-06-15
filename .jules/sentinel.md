## 2023-10-27 - Cross-Site Scripting (XSS) in innerHTML Rendering
**Vulnerability:** Unsanitized user inputs (Leaderboard names/avatars) and API responses (Game Level Clues) were directly injected into the DOM using `innerHTML` in `ayocross.html`.
**Learning:** Vanilla JavaScript applications that rely heavily on string concatenation and `innerHTML` for rendering are highly susceptible to XSS.
**Prevention:** Always use a helper function like `escapeHTML` to sanitize any dynamic data before using `innerHTML`, or prefer using `textContent` for text-only updates.
## 2026-06-15 - XSS in innerHTML and TypeError with escapeHTML
**Vulnerability:** Unsanitized user inputs (Leaderboard names/avatars) and level clues were directly injected into the DOM using `innerHTML` in `ayocross.html`. Additionally, applying `escapeHTML` directly to variables that might be undefined (e.g., `escapeHTML(e.avatar) || '🦁'`) can cause `TypeError` regressions if `escapeHTML` uses `String.prototype.replace`.
**Learning:** Vanilla JavaScript applications using string concatenation for `innerHTML` are highly susceptible to XSS. When mitigating with custom `escapeHTML` functions, we must handle falsy values carefully.
**Prevention:** Sanitize dynamic data using `escapeHTML` and pass the fallback value *into* `escapeHTML` (e.g., `escapeHTML(e.avatar || '🦁')`) rather than escaping the variable before applying the fallback.
