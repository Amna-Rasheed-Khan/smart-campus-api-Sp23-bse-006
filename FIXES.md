# Fixes

## Bug 1: App could not start
- File: src/models/ServiceRequest.js
- Why it happened: A comma was missing after the `priority` field, which is a syntax error.
- Fix: Added the comma.

## Bug 2: Students could use admin-only endpoints
- File: src/middleware/auth.js
- Why it happened: `requireAdmin` used `=` (assignment) instead of `===`, so the check was always true.
- Fix: Changed it to `===`.

## Bug 3: Request status could skip steps
- File: src/utils/workflow.js
- Why it happened: `canTransition` accepted any later status.
- Fix: It now accepts only the next status (`next === current + 1`).

## Bug 4: Students could read other students' requests
- File: src/routes/requests.js
- Why it happened: `GET /:id` had no ownership check, unlike edit and delete.
- Fix: Added the `isOwnerOrAdmin` check, which returns 403.

## Bug 5: Unresolved statistics were too high
- File: src/routes/requests.js
- Why it happened: The query excluded only `Resolved`, so `Closed` requests were counted.
- Fix: It now counts only `Submitted`, `Assigned` and `In Progress`.

## Bug 6: Password hash was sent in responses
- File: src/models/User.js
- Why it happened: Register, login and `/me` returned the whole user document, including `password`.
- Fix: Added a `toJSON` transform that removes `password`.

## Bug 7: Errors leaked stack traces and bad input returned 500
- File: src/middleware/errorHandler.js
- Why it happened: The handler sent `err.stack` to the client and treated invalid ids and validation errors as server errors.
- Fix: Removed the stack, return 400 for invalid input and 409 for duplicates, and hide the details of 500 errors.

## Warning: Duplicate schema index on email
- File: src/models/User.js
- Why it happened: The index was declared twice, with `unique: true` and `userSchema.index()`.
- Fix: Removed the `userSchema.index()` line.
