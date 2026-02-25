# Hurl Filters

Filters allow you to process values during capture or assertion. They can be chained using the pipe `|` symbol.

## String Processing
- `urlEncode` / `urlDecode`
- `base64Encode` / `base64Decode`
- `htmlEscape` / `htmlUnescape`
- `replace <pattern> <replacement>`
- `replaceRegex <regex> <replacement>`
- `split <separator>`

## Conversion and Extraction
- `toInt`, `toFloat`, `toString`
- `jsonpath <expr>` (Extract from captured string)
- `xpath <expr>`
- `regex <regex>`
- `nth <index>` / `first` / `last`
- `count`

## Date Processing
- `toDate <format>`
- `dateFormat <format>`
- `daysAfterNow` / `daysBeforeNow`

## Example: Chained Filters
```hurl
# Capture a value, decode it from base64, then extract JSON field
[Captures]
raw_data: header "X-Encoded-Meta"
user_id: header "X-Encoded-Meta" | base64Decode | jsonpath "$.user_id"

# Assert on a filtered value
[Asserts]
header "Set-Cookie" | split "; " | first == "session=123"
```
