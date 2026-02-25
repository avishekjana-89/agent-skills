---
name: hurl
description: Run and test HTTP requests defined in a simple plain text format. Use for API testing, chaining requests, capturing values, and asserting response content (JSON/XML/HTML).
allowed-tools: Bash(hurl:*)
---

# HTTP Testing with Hurl

## Quick start

```bash
# Run a Hurl file
hurl test.hurl

# Run in test mode (no response output, summary only)
hurl --test test.hurl

# Use variables
hurl --variable user_id=123 test.hurl

# Follow redirects
hurl --location test.hurl
```

## Hurl File Structure

A `.hurl` file consists of one or more entries. Each entry contains a request and an optional response definition.

```hurl
# Request
GET https://api.example.com/users/{{user_id}}
Authorization: Bearer {{token}}
[Query]
active: true

# Response Asserts
HTTP 200
[Captures]
user_name: jsonpath "$.name"
[Asserts]
jsonpath "$.status" == "active"
header "Content-Type" contains "application/json"
duration < 500
```

## Common Sections

### [Query]
Define URL query parameters without manual escaping.
```hurl
GET https://example.com/search
[Query]
q: hurl testing
limit: 10
```

### [Form]
Send `application/x-www-form-urlencoded` data.
```hurl
POST https://example.com/login
[Form]
username: {{user}}
password: {{pass}}
```

### [Multipart]
Send `multipart/form-data` (e.g., file uploads).
```hurl
POST https://example.com/upload
[Multipart]
description: My File
upload: file,data.txt;
```

### [Captures]
Extract values from the response to use in subsequent requests.
```hurl
[Captures]
token: jsonpath "$.auth_token"
csrf: xpath "string(//meta[@name='_csrf']/@content)"
session_id: cookie "session"
```

### [Asserts]
Define assertions for the response.
```hurl
[Asserts]
status == 200
jsonpath "$.items" count == 5
xpath "//title" == "Welcome"
header "X-Custom-Header" exists
body contains "success"
```

## Options (CLI and In-File)

Options can be passed via CLI or defined per request in an `[Options]` section.

| CLI Option | In-File `[Options]` | Description |
|------------|---------------------|-------------|
| `-L, --location` | `location: true` | Follow redirects |
| `-k, --insecure` | `insecure: true` | Allow insecure SSL |
| `-m, --max-time` | `max-time: <sec>` | Standard timeout |
| `--retry <num>` | `retry: <num>` | Number of retries on failure |
| `-v, --verbose` | `verbose: true` | Debug logs |

## Reference Documentation

* **Captures and Asserts**: [references/captures-and-asserts.md](references/captures-and-asserts.md)
* **Variables and Templates**: [references/variables-and-templates.md](references/variables-and-templates.md)
* **Filters**: [references/filters.md](references/filters.md)
* **Redirections and Retries**: [references/redirections-and-retries.md](references/redirections-and-retries.md)
