# CODING_PRACTICES.md

This document provides **clear, opinionated coding practices** for developers working within this codebase.  
Codex will use these sections as a rubric when performing code reviews or enforcing consistency or making edits/additions.

---

## 1. General Philosophy
- Code should be explicit, predictable, and easy to reason about.
- Avoid cleverness unless it significantly improves clarity.
- Favor composition over inheritance unless inheritance provides a clear benefit.
- Every module should have a single, well-defined responsibility.

---

## 2. TypeScript Usage
- Always enable `strict` mode.
- Prefer `interface` for object shapes, `type` for unions and utility types.
- Avoid `any`; use `unknown` only when necessary and immediately narrow.
- Use enums sparingly; prefer union string literals + type safety.
- All public functions and methods require explicit return types.

---

## 3. Naming Conventions
- Files: `kebab-case.ts`
- Classes: `PascalCase`
- Functions, variables: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- Interfaces prefixed with `I` only if the project explicitly requires it.
- Names must be descriptive; abbreviations should be avoided unless widely understood.

---

## 4. Project Structure
- Each folder should represent a conceptual module or domain boundary.
- No file should exceed ~300–400 lines; refactor when necessary.
- Keep “glue code” thin and modular.
- Avoid circular imports at all costs.

---

## 5. OOP Practices
- Classes should focus on stable business domains, not disposable logic.
- Prefer dependency injection over constructing dependencies internally.
- Static methods only when the logic is stateless and utility-like.
- Private fields (`#field`) for internal state; do not expose mutable internals.

---

## 6. Functions & Methods
- Functions should do **one thing well**.
- Avoid large parameter lists; pass a config object instead.
- Never mutate arguments unless explicitly documented.
- Prefer returning data instead of modifying external state.

---

## 7. Async & Promises
- Always use `async/await` over raw Promises unless streaming is required.
- Catch errors explicitly; avoid silent promise rejections.
- Long-running operations should support cancellation when possible.
- Never block the event loop with CPU-heavy synchronous code.

---

## 8. Error Handling
- Always throw instances of custom Error subclasses.
- Errors must have actionable messages; no ambiguous “Something went wrong.”
- Do not swallow errors; propagate unless explicitly handled.
- Validate inputs early and fail fast.

---

## 9. Data Validation
- Use schemas (Zod or similar) when user-facing or external data is involved.
- Validate at module boundaries — trust nothing at the edges.
- Internal system-to-system data may assume correctness if validated earlier.

---

## 10. Logging & Debugging
- Use structured logs when possible.
- Do not log sensitive data.
- Prefer debug-level logs during development; minimal logging in libraries.
- Logs should aid diagnosis, not spam output.

---

## 11. Documentation
- Functions should be self-documenting through naming.
- Complex logic requires a short comment explaining *why*, not *what*.
- Public classes and methods need JSDoc.
- Avoid redundant comments that repeat obvious behavior.

---

## 12. Testing Practices
- Unit tests for core logic.
- Integration tests for module boundaries.
- Mock external services; do not mock internal domain logic.
- Use descriptive names: `"should calculate inventory capacity correctly"`.

---

## 13. Performance Guidelines
- Optimize only after measuring.
- Avoid premature micro-optimizations.
- Be mindful of memory allocations in tight loops.
- Cache results when repeated high-cost operations occur.

---

## 14. Security Practices
- Escape, sanitize, and validate anything external.
- Never trust client input.
- Avoid storing secrets in code; use environment variables.
- Use safe defaults in API design.

---

## 15. API Design
- Endpoints/functions must have consistent naming and error structures.
- Avoid overloading functions with multiple unrelated behaviors.
- Prefer simple, flat request/response shapes unless nested structure is required.

---

## 16. Git & Version Control
- Small, isolated commits.
- Commit messages: short summary + optional body.
- Branch per feature; no direct pushes to main.
- PRs require review and must pass lint/tests before merging.

---

## 17. Code Review Expectations
Codex and human reviewers should check for:
- Violations of these practices
- Inconsistent naming
- Over-complex functions
- Leaky abstractions
- Unclear data flow
- Missing tests
- Missing or incorrect TypeScript types
- Lack of documentation for complex logic

---

## 18. Anti-Patterns (Forbidden)
- Massive God classes or files
- Circular dependencies
- Using `any` or implicit `any`
- Hidden side effects
- Mutation of shared global state
- Singleton abuse unless absolutely justified
- Silent catch blocks
- Business logic in controllers or routes

---

## 19. Code Aesthetics & Style
- Use a consistent formatter (Prettier or project standard).
- Maintain consistent import ordering:
  1. Node built-ins  
  2. External libraries  
  3. Internal modules  
  4. Relative imports  
- Use blank lines to separate logical sections.

---

## 20. Developer Responsibility Checklist
Each developer is responsible for:
- Following these practices
- Keeping the codebase consistent
- Avoiding unnecessary abstractions
- Favoring readability over cleverness
- Updating this document when standards evolve
- Ensuring Codex does not generate sloppy or inconsistent code

---

This document is intentionally structured to allow **Codex to quiz, enforce, or check compliance** with the listed standards during automated code reviews.
