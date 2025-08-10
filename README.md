# WebUnlocker API

WebUnlocker is an API that bypasses advanced anti-bot protections on approved domains. It blends our Website Rendering and Website Crawler technologies to reliably return the final content of protected pages (Cloudflare, DataDome, PerimeterX, Akamai, etc.).

- **Cost**: 2 credits per request.
- **Allowlist**: the target domain must be allowlisted. Contact us to add a domain.

Useful links: [Website WebUnlocker docs](https://piloterr.com/api/v2/website/webunlocker) • [Status](https://status.piloterr.com) • [Create an account (50 free requests)](https://piloterr.com)

Real‑world example: the `norauto.es` website is protected by DataDome. WebUnlocker returned the final content in 4.38 seconds.

![Norauto.es example](./norauto-example.png)

---

### Endpoint and authentication

- **Method**: `GET`
- **URL**: `https://piloterr.com/api/v2/website/webunlocker`
- **Required header**: `x-api-key: <YOUR_API_KEY>`

---

### Query parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `query` | string (URL) | Not required, but recommended | — | Full page URL to fetch (must include `http` or `https`). |
| `allow_redirects` | boolean | No | `true` | Follow HTTP redirects. |
| `return_page_source` | boolean | No | `false` | Response mode. See “Responses” below. |

Notes:
- If `query` is missing, the endpoint may return a default example for testing. For production, always provide a URL.

---

### Responses

Two modes based on `return_page_source`:

1) `return_page_source=true` → **Raw HTML** (page body)
- `Content-Type: text/html; charset=utf-8`
- The response body is the rendered HTML.

2) `return_page_source=false` (default) → **Structured JSON**
```json
{
  "status": 200,
  "url": "https://example.com/",
  "headers": { "content-type": "text/html; charset=UTF-8" },
  "body": "<!doctype html><html>...",
  "timings_ms": { "total": 1234 }
}
```

Remarks:
- On approved domains, the API handles anti‑bot challenges automatically.
- Depending on the site, content may be client‑side rendered (JavaScript) before returning.

---

### Prerequisites

1) Create a [Piloterr account](https://piloterr.com/register) and obtain your `x-api-key`.
2) Request allowlisting for target domains if needed.
3) Optional: store the key in an environment variable `PILOTERR_API_KEY`.

---

### Usage examples

Always replace `YOUR_API_KEY` with your key. You can test with `https://example.com`.

#### cURL

```bash
curl -G "https://piloterr.com/api/v2/website/webunlocker" \
  -H "x-api-key: YOUR_API_KEY" \
  --data-urlencode "query=https://example.com" \
  --data-urlencode "allow_redirects=true" \
  --data-urlencode "return_page_source=true"
```

To get **JSON** instead of raw HTML:

```bash
curl -G "https://piloterr.com/api/v2/website/webunlocker" \
  -H "x-api-key: YOUR_API_KEY" \
  --data-urlencode "query=https://example.com" \
  --data-urlencode "return_page_source=false"
```

#### Python (requests)

```python
import os
import requests

API_URL = "https://piloterr.com/api/v2/website/webunlocker"
API_KEY = os.getenv("PILOTERR_API_KEY", "YOUR_API_KEY")

params = {
    "query": "https://example.com",
    "allow_redirects": "true",
    "return_page_source": "true"  # Raw HTML
}

headers = {"x-api-key": API_KEY}

resp = requests.get(API_URL, headers=headers, params=params, timeout=60)
resp.raise_for_status()
print(resp.text)  # HTML

# For structured JSON
params["return_page_source"] = "false"
resp = requests.get(API_URL, headers=headers, params=params, timeout=60)
resp.raise_for_status()
print(resp.json())
```

#### Node.js (native fetch ≥ 18)

```js
const API_URL = "https://piloterr.com/api/v2/website/webunlocker";
const API_KEY = process.env.PILOTERR_API_KEY || "YOUR_API_KEY";

const params = new URLSearchParams({
  query: "https://example.com",
  allow_redirects: "true",
  return_page_source: "true" // Raw HTML
});

const res = await fetch(`${API_URL}?${params.toString()}`, {
  method: "GET",
  headers: { "x-api-key": API_KEY }
});

if (!res.ok) {
  const errorText = await res.text();
  throw new Error(`HTTP ${res.status}: ${errorText}`);
}

const html = await res.text();
console.log(html);

// For structured JSON
params.set("return_page_source", "false");
const resJson = await fetch(`${API_URL}?${params.toString()}`, {
  headers: { "x-api-key": API_KEY }
});
console.log(await resJson.json());
```

#### Node.js (axios)

```js
import axios from "axios";

const API_URL = "https://piloterr.com/api/v2/website/webunlocker";
const API_KEY = process.env.PILOTERR_API_KEY || "YOUR_API_KEY";

const { data: html } = await axios.get(API_URL, {
  headers: { "x-api-key": API_KEY },
  params: {
    query: "https://example.com",
    return_page_source: true
  },
  responseType: "text"
});

console.log(html);
```

#### PHP (cURL)

```php
<?php
$apiUrl = 'https://piloterr.com/api/v2/website/webunlocker';
$apiKey = getenv('PILOTERR_API_KEY') ?: 'YOUR_API_KEY';

$query = http_build_query([
  'query' => 'https://example.com',
  'return_page_source' => 'true' // Raw HTML
]);

$ch = curl_init($apiUrl . '?' . $query);
curl_setopt_array($ch, [
  CURLOPT_HTTPHEADER => ["x-api-key: $apiKey"],
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_TIMEOUT => 60
]);

$body = curl_exec($ch);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($body === false || $status >= 400) {
  throw new Exception('HTTP ' . $status . ': ' . curl_error($ch));
}

echo $body; // HTML
```

#### Ruby (Net::HTTP)

```ruby
require 'uri'
require 'net/http'

api_url = URI('https://piloterr.com/api/v2/website/webunlocker')
params = {
  query: 'https://example.com',
  return_page_source: 'true' # Raw HTML
}
api_url.query = URI.encode_www_form(params)

req = Net::HTTP::Get.new(api_url)
req['x-api-key'] = ENV.fetch('PILOTERR_API_KEY', 'YOUR_API_KEY')

http = Net::HTTP.new(api_url.host, api_url.port)
http.use_ssl = true
http.read_timeout = 60

res = http.request(req)
raise "HTTP #{res.code}: #{res.body}" unless res.is_a?(Net::HTTPSuccess)

puts res.body # HTML
```

---

### Error handling

- HTTP codes: `4xx` (invalid input, unauthorized, domain not allowlisted), `5xx` (internal/transient error).
- JSON error example:

```json
{
    "error": "Bad Request"
}
```

or

```json
{
    "error": "Internal Error",
}
```

Tips:
- Check allowlist status, URL validity, and your API key.
- Use reasonable timeouts (50–60s) for heavy pages.
- Implement retry with backoff for transient `5xx` errors.

---

### Best practices

- **Pick the right product**:
  - Website Crawler: fastest/lowest cost (1 credit), no JS execution; ideal for APIs/static HTML.
  - Website Rendering: executes JS and waits for DOM; higher cost (2 credits).
  - Website WebUnlocker: advanced anti‑bot, approved domains, 2 credits.
- **Compliance**: follow site terms and applicable laws.
- **Security**: keep `x-api-key` in environment variables, never hardcode.
- **Observability**: log URL, status, latency, and return mode (HTML/JSON).

---

### Support

Need help enabling a domain, troubleshooting an error, or optimizing calls? Reach out via the [Piloterr website](https://piloterr.com) or our [Discord community](https://discord.gg/piloterr). We respond quickly to keep your production workflows healthy.
