# Saffron Store authentication — Scouting

| Question | Current | Expected | Decision | Status |
|---|---|---|---|---|
| Login fields? | Unknown | To be decided | email + password | READY |
| After login? | Unknown | To be decided | redirect to home / | READY |
| Backend? | Unknown | To be decided | saffron-store API session/JWT | READY |
| Guest home? | Unknown | To be decided | No — must auth first | READY |
| Is it business critical? | Unknown | To be decided | Yes — blocks all shopping until login works | READY |
| Which test type is required? (Unit / Integration / E2E) | Unknown | To be decided | Unit (validation) + E2E (login → home) | READY |
| Is it shared across pages? | Unknown | To be decided | Yes — auth gate wraps protected routes including home | READY |
| Does it affect API requests? | Unknown | To be decided | Yes — authenticated API calls send session/JWT | READY |
| What triggers the need for authentication on the home page? | Unknown currently. | Any specific conditions that require login. |  | INVESTIGATING |
| How does the frontend store authentication credentials? | To be determined. | Details on storage mechanism like cookies or localStorage. |  | INVESTIGATING |
| What measures prevent brute force attacks during login? | Not yet known. | Any rate limiting, lockouts, or CAPTCHA implementations. |  | INVESTIGATING |
| How are authentication tokens or sessions managed? | Pending clarification. | Clarify session vs token based auth. |  | INVESTIGATING |
