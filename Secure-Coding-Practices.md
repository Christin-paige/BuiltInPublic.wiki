# 🔒 Secure Coding Practices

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

> 📚 [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)

---

## ✅ Best Practices

- Use TypeScript’s strict mode (`strict: true`) for strong typing.
- Always validate and sanitize user inputs.
- Leverage built-in security features of Next.js (e.g., CSP headers, SSR input validation).
- Use tools like ESLint, Prettier, Semgrep, and Gitleaks to enforce secure code styles.

---

## 📌 References

- [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [Next.js Security Docs](https://nextjs.org/docs/advanced-features/security)

---

