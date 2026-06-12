# HTTPie

Modern, user-friendly HTTP client for the terminal. Alternative to `curl` with readable output, JSON support, and sensible defaults.

## Install

```bash
# Linux (apt)
sudo apt install httpie

# macOS
brew install httpie

# pip (always latest)
pip install --upgrade httpie

# Verify
http --version
```

## Basic Syntax

```bash
http [METHOD] URL [ITEMS]
```

## Quick Examples

```bash
# GET (method defaults to GET for URLs without data)
http example.org
http https://api.github.com

# POST (method defaults to POST when data is sent)
http pie.dev/post hello=world
http pie.dev/post name=John age:=29

# PUT
http PUT pie.dev/put name=Jane

# DELETE
http DELETE pie.dev/delete

# Custom method
http MOVE pie.dev/move
```

## Request Items (key=value)

| Syntax        | Description              | Example                     |
|---------------|--------------------------|-----------------------------|
| `key=value`   | String field (JSON)      | `name=John`                 |
| `key:=value`  | Non-string JSON (raw)    | `age:=29` `active:=true`    |
| `key:='...'`  | Nested JSON              | `tags:='["a","b"]'`         |
| `key==value`  | Query string param       | `search==hello`             |
| `key:=@file`  | Read JSON from file      | `data:=@payload.json`       |
| `key@file`    | Read string from file    | `note@note.txt`             |
| `key:value`   | Header                   | `Authorization:Bearer tok`  |
| `key:@file`   | Read header from file    | `X-Sig:@sig.txt`            |

```bash
# Query parameters
http https://api.github.com/search/repositories q==httpie per_page==5

# Headers
http pie.dev/get Authorization:'Bearer my-token'
http pie.dev/get Accept:application/json X-API-Key:12345

# File uploads
http pie.dev/post photo@~/pics/cat.jpg           # multipart
http pie.dev/post raw@~/data.txt                 # binary body

# Form submissions
http --form pie.dev/post name=John email=john@example.com

# Multiple values for same key
http pie.dev/get colors:='["red","blue"]'
```

## Output & Formatting

```bash
# Pretty-print (default)
http https://api.github.com             # colorized
http --pretty=all https://api.github.com
http --pretty=colors https://api.github.com
http --pretty=format https://api.github.com  # no colors
http --pretty=none https://api.github.com    # raw output

# Choose what to show
http --headers https://api.github.com    # response headers only
http --body https://api.github.com       # response body only
http --verbose https://api.github.com    # full request+response
http --quiet https://api.github.com      # suppress output (check exit code)
```

## JSON

```bash
http PATCH pie.dev/patch \
  name="John Doe" \
  age:=30 \
  active:=true \
  tags:='["friend","colleague"]' \
  address:='{"city":"NYC","zip":10001}' \
  score:=null

# Send raw JSON from file
http POST pie.dev/post < payload.json

# Pretty-print response body (jq-like)
http --body https://api.github.com | python -m json.tool
```

## Authentication

```bash
# Basic auth
http -a username:password pie.dev/basic-auth/username/password
http --auth-type=basic -a username:password pie.dev/basic-auth/username/password

# Digest auth
http --auth-type=digest -a username:password pie.dev/digest-auth/username/password

# Bearer token
http pie.dev/bearer Authorization:'Bearer my-token'
http pie.dev/bearer "Authorization: Bearer $(cat ~/.token)"

# Token from env
http pie.dev/bearer "Authorization: Bearer $GITHUB_TOKEN"
```

## Sessions (cookie persistence)

```bash
# Named session (persists cookies & headers)
http --session=logged-in pie.dev/cookies/set/foo/bar
http --session=logged-in pie.dev/cookies

# Read-only session (don't save)
http --session-read-only=logged-in pie.dev/cookies

# With custom headers persisted
http --session=api --auth user:pass pie.dev/basic-auth/user/pass
```

## Download & Redirects

```bash
# Download file (follows redirects)
http --download https://example.com/file.zip
http --download https://example.com/file.zip --output custom-name.zip

# Don't follow redirects
http --follow=false https://httpbin.org/redirect/3

# Max redirects
http --max-redirects=5 pie.dev/redirect/10
```

## Timeouts & Rate Limits

```bash
# Timeout (seconds)
http --timeout=30 https://slow.example.com

# With timeout connect/read separate (HTTPie 3+)
http --timeout=connect=5,read=30 https://slow.example.com
```

## SSL / TLS

```bash
# Skip verification (self-signed certs)
http --verify=no https://self-signed.example.com

# Custom CA bundle
http --verify=/path/to/ca-bundle.crt https://example.com

# Client cert
http --cert=/path/to/cert.pem --cert-key=/path/to/key.pem https://example.com

# Client cert with password
http --cert=/path/to/cert.pem --cert-key-pass=secret https://example.com
```

## Proxies

```bash
# HTTP/HTTPS proxy
http --proxy=http:http://proxy.local:8080 https://example.com
http --proxy=https:socks5://proxy.local:1080 https://example.com

# Via environment
http https://example.com   # uses $HTTP_PROXY, $HTTPS_PROXY, $ALL_PROXY
```

## Offline / Dry Run

```bash
# Print request but don't send
http --offline pie.dev/post hello=world
```

## Piping & Scripting

```bash
# Pipe output
http pie.dev/get | jq '.headers'

# Pipe body only to jq
http --body pie.dev/get | jq '.url'

# Extract specific field
http --body https://api.github.com/users/octocat | jq -r '.location'

# POST with piped data
echo '{"name":"John"}' | http POST pie.dev/post

# POST from file
http POST pie.dev/post < data.json

# Upload with curl-like pipe
cat photo.jpg | http POST pie.dev/post Content-Type:image/jpeg
```

## Offline Mode (generate request without sending)

```bash
http --offline POST pie.dev/post name=John
```

## Useful One-Liners

```bash
# Check if URL returns 200
http --check-status --timeout=5 https://example.com && echo "OK"

# Pretty-print headers as JSON
http --headers https://api.github.com | jq -R -s 'split("\n")'

# Quick health check (exit code only)
http --quiet --check-status https://health.example.com/status

# Test endpoint with multiple methods
for m in GET POST PUT PATCH DELETE; do
  http $m https://pie.dev/$m 2>&1 | head -3
done

# API with paginated results
http "https://api.github.com/user/repos?per_page=100&page=1"
http "https://api.github.com/user/repos?per_page=100&page=2"

# GraphQL query via POST
echo '{"query":"query { viewer { login } }"}' | \
  http POST https://api.github.com/graphql \
    Authorization:"Bearer $GITHUB_TOKEN" \
    Content-Type:application/json

# Rate limit is_header_only
http --headers https://api.github.com/rate_limit

# Upload multiple files
http pie.dev/post \
  avatar@~/pics/avatar.jpg \
  banner@~/pics/banner.png \
  bio='Hello world'
```

## Output Options in Detail

```bash
# Print specific parts
http --print=HbhBb pie.dev/get
# H = request headers
# B = request body
# h = response headers
# b = response body

# History/redirect chain (--all implied with --download)
http --all --print=Hbh pie.dev/redirect/3

# Stream response
http --stream https://stream.example.com/events
```

## Configuration

```bash
# Default options via ~/.httpie/config.json
{
  "default_options": [
    "--timeout=30",
    "--check-status",
    "--style=monokai"
  ]
}
```

## Tips

- `http pie.dev/get` is great for testing — accepts any path/query/header and echoes it back
- Combine with `jq` for powerful JSON querying
- Use `--check-status` in scripts to get exit code 0 on success
- Use `--offline` to debug request construction
- HTTPie colours JSON, highlights headers, and formats the output by default
- For raw bytes/binary, use `--pretty=none`
