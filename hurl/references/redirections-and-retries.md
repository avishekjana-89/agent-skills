# Hurl Redirections and Retries

## Redirections
By default, Hurl does **not** follow redirects. You can handle them manually or automatically.

### Manual Redirects (Step-by-Step)
Recommended for testing the intermediate redirect states.
```hurl
GET https://example.com/old-url
HTTP 301
Location: https://example.com/new-url

GET https://example.com/new-url
HTTP 200
```

### Automatic Redirects
Use `--location` (CLI) or `location: true` (Options).
```hurl
GET https://example.com/old-url
[Options]
location: true
HTTP 200
[Asserts]
url == "https://example.com/new-url"
redirects count == 1
```

---

## Retries and Polling
Use retries to poll an endpoint until a condition is met.

### Basic Retry
```hurl
GET https://api.example.com/status
[Options]
retry: 10
retry-interval: 2000 # milliseconds
HTTP 200
[Asserts]
jsonpath "$.status" == "ready"
```

### Complex Polling
Hurl will retry the **entire entry** (request and asserts) if any assertion fails, until `retry` limit is reached or it succeeds.
```hurl
# Wait for job completion
GET https://api.example.com/jobs/123
[Options]
retry: 5
HTTP 200
[Asserts]
jsonpath "$.state" == "COMPLETED"
```
