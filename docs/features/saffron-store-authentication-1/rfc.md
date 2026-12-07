# Saffron Store authentication — RFC

- Status: ACCEPTED

## Summary

Add email/password login for saffron-store. After a successful API login, open the home page; unauthenticated users stay on login.

## Motivation

The shop needs a gate before home. Without written auth rules, frontend and backend will disagree on tokens, errors, and redirects.

## Detailed design

Web: /login with email+password. POST /auth/login → { token, user }. Store token (memory or localStorage). Protect / (home): no token → redirect /login. API: validate credentials, return JWT; never  │
  │  return passwordHash. Failed login: "Invalid credentials".

## Alternatives

Session cookies only — deferred; JWT is enough for v1 SPA. OAuth/social login — out of scope for first feature.

## Drawbacks

Client-held JWT can be stolen via XSS — keep token handling simple and avoid putting secrets in localStorage long-term if we harden later.
