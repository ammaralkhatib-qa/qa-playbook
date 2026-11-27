# API & database testing

Testing below the UI is faster, more precise and exposes what the screen hides. For integrated systems it is often where the real verification happens.

## API testing checklist

Examples use the public [DummyJSON](https://dummyjson.com) API.

**Contract and basics**

- [ ] Correct HTTP method and status code for each outcome (200, 201, 204, 400, 401, 403, 404, 409, 422, 500).
- [ ] Response body matches the schema: field names, types, nullability, required fields.
- [ ] Headers: `Content-Type`, caching, CORS where relevant, no sensitive data in headers.
- [ ] Response time within the agreed threshold on a normal request.

**Input handling**

- [ ] Missing required fields, wrong types, empty strings, nulls.
- [ ] Boundary values and very long strings; Unicode and special characters.
- [ ] Unknown extra fields: ignored or rejected as designed.
- [ ] Malformed JSON.

**Security and access**

- [ ] No token: 401. Valid token without rights: 403.
- [ ] Expired and tampered tokens are rejected.
- [ ] Object-level access: user A cannot read or change user B's record by changing an ID.
- [ ] Error messages do not leak stack traces, SQL or internal paths.
- [ ] Injection attempts are handled safely (SQL, script).

**Behaviour**

- [ ] Idempotency: repeating GET, PUT and DELETE gives the same state; repeated POST behaviour is as designed.
- [ ] Pagination: first page, last page, page beyond the end, `limit=0`, negative values.
- [ ] Filtering and sorting give correct, stable results.
- [ ] Concurrency: two simultaneous updates do not corrupt data.
- [ ] Timeouts and retries of a downstream call behave as specified.

### Example: login and an authorised call

```bash
# 1. Log in (public demo credentials of the practice API)
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"emilys","password":"emilyspass"}'

# 2. Use the returned accessToken
curl -s https://dummyjson.com/auth/me -H "Authorization: Bearer <accessToken>"

# 3. Negative: same call without a token should be rejected
curl -s -o /dev/null -w "%{http_code}\n" https://dummyjson.com/auth/me
```

Assertions to write for step 1: status 200, token present and non-empty, `username` equals the input, password not echoed back. For step 3: status 401.

## Database verification checklist

The UI can say "success" while the data is wrong. Verify the source of truth.

- [ ] **Right rows:** the expected record exists, exactly once (look for duplicates).
- [ ] **Right values:** every field the flow should set, including timestamps, status, amounts and foreign keys.
- [ ] **Nothing extra:** unrelated rows and tables were not changed.
- [ ] **Rollback:** a failed or cancelled flow leaves no half-written data.
- [ ] **Constraints:** unique, not-null and foreign key rules hold; try to violate them through the app.
- [ ] **Data types and precision:** rounding of money, time zones, character encoding.
- [ ] **Audit and history tables** record the change.
- [ ] **Downstream copy:** the data reached the other system or report with the same values.

### Handy query patterns

```sql
-- Exactly one record for the test transaction?
SELECT COUNT(*) FROM orders WHERE reference = :ref;

-- Duplicates created by a double submit
SELECT customer_id, COUNT(*) AS n
FROM orders
WHERE created_at >= :test_start
GROUP BY customer_id
HAVING COUNT(*) > 1;

-- Orphans after a delete
SELECT o.id FROM order_items o
LEFT JOIN orders p ON p.id = o.order_id
WHERE p.id IS NULL;

-- Most recent change on the record (check status and timestamp)
SELECT status, updated_at FROM orders WHERE reference = :ref ORDER BY updated_at DESC;
```

!!! warning "Safe habits"
    - Use read-only access wherever possible; run `SELECT` before any `UPDATE`.
    - Never run data-changing statements on a shared environment without agreement.
    - Filter by your own test data keys so you never expose or touch other people's records.
    - Keep the query and the result together as evidence.

## Combining both

For each integrated flow, verify the same fact at three levels: **UI shows it, API returns it, database stores it**. A mismatch between the three is a defect worth reporting, even if each level looks plausible alone.
