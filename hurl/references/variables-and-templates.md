# Hurl Variables and Templates

## Variables
Variables allow you to parameterize your Hurl files.

### Injecting Variables via CLI
```bash
hurl --variable host=https://example.com --variable user=admin test.hurl
```

### Using Variables in `.hurl` Files
Use double curly braces `{{variable_name}}`.
```hurl
GET {{host}}/api/users
Authorization: Basic {{user}}:{{pass}}
```

### Environment Variables
Environment variables starting with `HURL_VARIABLE_` are automatically available.
```bash
export HURL_VARIABLE_api_key=secret_val
hurl test.hurl # Use as {{api_key}}
```

---

## Templates and Functions
Hurl provides built-in functions for dynamic data.

### Random Data
- `{{newUuid}}`: Generates a random UUID.
- `{{newDate}}`: Generates current date/time in ISO 8601.

### Example Usage
```hurl
POST https://api.example.com/logs
{
  "id": "{{newUuid}}",
  "timestamp": "{{newDate}}",
  "message": "Testing Hurl"
}
```

## Variable Secret Redaction
Use `--secret` to define variables that should be masked in reports/logs.
```bash
hurl --secret api_token=mysecret test.hurl
```
