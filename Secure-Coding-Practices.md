# 🔒 Secure Coding Practices
### Updated 8/10/25
These practices help ensure code quality, prevent vulnerabilities, and support secure-by-design development in our TypeScript, React, and Next.js project.

Here is a great OWASP resource with checklists covering things that should be checked for different use cases.
[OWASP Checklists for Secure Coding](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/stable-en/02-checklist/)

---

## 🧨 Insecure Patterns to Avoid

### 1. `eval()` and Similar Dynamic Code Execution

```ts
// ❌ Insecure
const result = eval(userInput);
```

**Why it’s insecure:** `eval()` executes arbitrary code and exposes your application to injection attacks.

**Safe Alternative:**
Avoid interpreting user input as code. Use strict parsing or JSON-safe methods.

```ts
// ✅ Secure
const result = JSON.parse(userInput);
```

> 📚 [OWASP eval() Risks](https://owasp.org/www-community/attacks/Code_Injection)

---

### 2. Unsanitized User Input in JSX

```tsx
// ❌ Insecure
<div dangerouslySetInnerHTML={ __html: userInput } />
```

**Why it’s insecure:** Can lead to XSS (Cross-Site Scripting) attacks if input isn’t sanitized.

**Safe Alternative:**
Avoid `dangerouslySetInnerHTML` or sanitize input using libraries like DOMPurify.

```tsx
// ✅ Secure
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userInput) }} />
```

> 📚 [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)

---

### 3. Hardcoded Secrets or API Keys

```ts
// ❌ Insecure
const apiKey = 'my-secret-api-key';
```

**Why it’s insecure:** Secrets should never be committed to source control.

**Safe Alternative:**
Use environment variables and access them via `process.env`.

```ts
// ✅ Secure
const apiKey = process.env.NEXT_PUBLIC_API_KEY;
```

> 📚 [OWASP Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

### 4. Insecure `fetch()` Usage Without Input Validation

```ts
// ❌ Insecure
fetch(`/api/data?user=${userInput}`);
```

**Why it’s insecure:** Allows manipulation of request URLs or injection into APIs.

**Safe Alternative:**
Sanitize and validate all inputs, and use parameterized APIs.

```ts
// ✅ Secure
const safeUser = encodeURIComponent(userInput);
fetch(`/api/data?user=${safeUser}`);
```

> 📚 [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)

---

## ✅ Best Practices

- Use TypeScript’s strict mode (`strict: true`) for strong typing.
- Always validate and sanitize user inputs.
- Leverage built-in security features of Next.js (e.g., CSP headers, SSR input validation).
- Use tools like ESLint, Prettier, Semgrep, and Gitleaks to enforce secure code styles.

---

## 📌 References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [Next.js Security Docs](https://nextjs.org/docs/advanced-features/security)

---
# 🍽️ Hungry for more security knowledge? SEE BELOW!
---
# Additional Guidelines

## 1. Authentication & Authorization Checks
- Always verify user identity server-side before returning sensitive data.

- Don’t rely solely on client-side checks like if (user.role === 'admin') — these can be bypassed.

- Use Supabase RLS policies or equivalent server-side access control.

## 2. Dependency Security
- Run npm audit and review results before merging.

- Avoid adding packages with low weekly downloads, poor maintenance, or unresolved security issues.

- Only import what you need (tree-shake imports) to reduce attack surface.


## 3. API & Data Handling
- Never expose private API endpoints to the client — wrap them with server-side API routes when needed.

- Use schema validation (e.g., Zod) on all incoming requests to the backend or API routes.

- Avoid sending sensitive data to the frontend unless absolutely required.

## 4. File Upload Safety
- Validate file type, size, and content server-side.

- Store uploaded files outside of the web root if possible.

- For Supabase storage, enforce signed URLs with expiration.

## 5. Environment Variable Hygiene
- Never log secrets or sensitive environment variables.

- Keep .env files out of source control (.gitignore).

- Use separate env files for development, staging, and production.

## 6. Secure Redirects & Navigation
- Validate redirect URLs — prevent open redirects by whitelisting allowed domains.

- Avoid window.location with unvalidated user input.

## 7. Logging & Error Handling
- Don’t expose stack traces in production, use generic error messages for users.

- Log security-relevant events (failed logins, permission denials) server-side for monitoring.
