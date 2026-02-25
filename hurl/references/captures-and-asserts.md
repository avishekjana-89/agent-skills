# Hurl Captures and Asserts

## Captures
Captures extract data from a response to be reused in later requests.

### JSONPath (for JSON)
```hurl
[Captures]
user_id: jsonpath "$.user.id"
items_count: jsonpath "$.items" count
```

### XPath (for XML/HTML)
```hurl
[Captures]
title: xpath "string(//title)"
csrf_token: xpath "string(//meta[@name='csrf-token']/@content)"
```

### Regex
```hurl
[Captures]
session: header "Set-Cookie" regex "session=([a-zA-Z0-9]+)"
```

### Cookie
```hurl
[Captures]
sid: cookie "JSESSIONID"
sid_val: cookie "JSESSIONID[Value]"
sid_exp: cookie "JSESSIONID[Expires]"
```

---

## Asserts
Asserts validate the response content.

### Status and Version
```hurl
HTTP 200      # Check status code
HTTP 1.1 200  # Check version and status
HTTP *        # Any status, manual checks only
```

### Explicit [Asserts]
```hurl
[Asserts]
status == 200
header "Content-Type" == "application/json"
header "Location" contains "login"
jsonpath "$.status" == "success"
jsonpath "$.items" count > 0
xpath "//h1" == "Welcome"
body contains "Hello World"
duration < 1000
```

### Predicates
Commonly used predicates in asserts:
- `==`, `!=`, `<`, `>`, `<=`, `>=`
- `contains`, `not contains`
- `matches`, `not matches` (Regex)
- `exists`, `not exists`
- `isBoolean`, `isInteger`, `isFloat`, `isString`, `isCollection`, `isObject`
- `isIsoDate`
