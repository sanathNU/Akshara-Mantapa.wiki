Akshara-Mantapa exposes its library operations in two forms depending on the runtime environment. In development, the Axum HTTP server handles requests on `localhost:3000`. In production, the same operations are available through a WebAssembly module running in the browser.

Both interfaces accept and return the same data shapes. All responses are JSON.

See [[Architecture]] for how the frontend selects between the two at runtime.

---

## Response Types

### Page object

Returned by all endpoints that generate or navigate to a page.

```json
{
  "raw_address": "93cebf0ea1c7096fe3de...",
  "hierarchical": {
    "mandira_hex": "24ea75265...849e4ebd",
    "mandira_kannada": "ಕವಿರಾಜಮಾರ್ಗ...",
    "gode": 4,
    "patti": 4,
    "pustaka": 23,
    "puta": 325,
    "display_string": "24ea75265...849e4ebd.4.4.23.325"
  },
  "content": "ಕನ್ನಡ...",
  "formatted_content": "ಕನ್ನಡ                    \n..."
}
```

| Field | Type | Description |
|---|---|---|
| `raw_address` | string | Full hex address (~1,578 characters) |
| `hierarchical.mandira_hex` | string | Room identifier as hex |
| `hierarchical.mandira_kannada` | string or null | Room identifier in Kannada script; present only when the mandira value is small enough (under 10,000 bits) |
| `hierarchical.gode` | number | Wall number (1-4) |
| `hierarchical.patti` | number | Shelf number (1-5) |
| `hierarchical.pustaka` | number | Book number (1-32) |
| `hierarchical.puta` | number | Page number (1-410) |
| `hierarchical.display_string` | string | Full hierarchical address as `mandira.gode.patti.pustaka.puta` |
| `content` | string | Page text as a flat string of 400 grapheme clusters |
| `formatted_content` | string | Page text with newlines every 25 clusters (16 lines) |

### Search response object

Returned by search endpoints.

```json
{
  "query": "ಕನ್ನಡ",
  "found": true,
  "location": {
    "raw_address": "93cebf0ea1c7...",
    "hierarchical": { ... }
  },
  "page_preview": "ಕನ್ನಡ..."
}
```

| Field | Type | Description |
|---|---|---|
| `query` | string | The original search query |
| `found` | boolean | Whether a location was found |
| `location` | object or null | Address of the result; null if not found |
| `page_preview` | string or null | First 80 clusters of the page at the found location |

---

## HTTP Endpoints

The server runs on `http://127.0.0.1:3000` in development mode. All endpoints are `GET` requests.

### `GET /`

Health check. Returns basic library information.

```bash
curl http://localhost:3000/
```

```json
{
  "status": "ok",
  "name": "ಅಕ್ಷರ ಮಂಟಪ",
  "description": "A Library of Babel for Kannada",
  "alphabet_size": 57324,
  "page_length": 400
}
```

---

### `GET /api/info`

Returns full library statistics.

```bash
curl http://localhost:3000/api/info
```

```json
{
  "alphabet_size": 57324,
  "clusters_per_page": 400,
  "pages_per_book": 410,
  "books_per_shelf": 32,
  "shelves_per_wall": 5,
  "walls_per_room": 4,
  "total_pages": "57324^400 ≈ 10^1899",
  "address_bits": 6308
}
```

---

### `GET /api/random`

Returns a randomly generated page.

```bash
curl http://localhost:3000/api/random
```

Returns a [Page object](#page-object).

---

### `GET /api/page`

Returns the page at a given address. Accepts both raw hex and hierarchical formats, including hierarchical addresses where the mandira is written in Kannada script.

**Query parameters**

| Parameter | Required | Description |
|---|---|---|
| `address` | yes | Raw hex address, or hierarchical `mandira.gode.patti.pustaka.puta` |

```bash
# Hex address
curl "http://localhost:3000/api/page?address=93cebf0ea1c7..."

# Hierarchical address
curl "http://localhost:3000/api/page?address=24ea75265.4.4.23.325"

# Kannada mandira
curl "http://localhost:3000/api/page?address=ಕವಿರಾಜಮಾರ್ಗ.3.2.1.5"
```

Returns a [Page object](#page-object).

**Error response (400)**

```json
{ "error": "Invalid address format. Use hex or 'mandira.gode.patti.pustaka.puta'" }
```

---

### `GET /api/page-next`

Returns the page immediately after the given address.

**Query parameters**

| Parameter | Required | Description |
|---|---|---|
| `address` | yes | Any valid address format |

```bash
curl "http://localhost:3000/api/page-next?address=24ea75265.4.4.23.325"
```

Returns a [Page object](#page-object). Navigation overflows naturally through puta, pustaka, patti, gode, and mandira in sequence.

---

### `GET /api/page-previous`

Returns the page immediately before the given address.

**Query parameters**

| Parameter | Required | Description |
|---|---|---|
| `address` | yes | Any valid address format |

```bash
curl "http://localhost:3000/api/page-previous?address=24ea75265.4.4.23.325"
```

Returns a [Page object](#page-object).

**Error response (404)** when already at the first page of the library:

```json
{ "error": "Already at the first page of the library" }
```

---

### `GET /api/search`

Finds the location where a Kannada text string appears at the start of a page. This is the deterministic canonical address for that text.

**Query parameters**

| Parameter | Required | Description |
|---|---|---|
| `q` | yes | Kannada text to search for |

```bash
curl "http://localhost:3000/api/search?q=ಕನ್ನಡ"
```

Returns a [Search response object](#search-response-object).

The same query will always return the same address. The text appears at the very beginning of the page, highlighted in blue in the UI.

---

### `GET /api/search-random`

Finds the given text embedded at a random position within a page, with random content before and after it.

**Query parameters**

| Parameter | Required | Description |
|---|---|---|
| `q` | yes | Kannada text to search for |

```bash
curl "http://localhost:3000/api/search-random?q=ಕನ್ನಡ"
```

Returns a [Search response object](#search-response-object).

Each call returns a different address. The text appears somewhere in the middle of the page, highlighted in yellow in the UI.

---

### `GET /api/verify`

Verifies that a given text appears at the start of the page at a given address. Useful for confirming bijection correctness.

**Query parameters**

| Parameter | Required | Description |
|---|---|---|
| `address` | yes | Any valid address format |
| `text` | yes | Expected text at the start of the page |

```bash
curl "http://localhost:3000/api/verify?address=93cebf0...&text=ಕನ್ನಡ"
```

```json
{
  "verified": true,
  "address": "93cebf0...",
  "expected_text": "ಕನ್ನಡ",
  "actual_start": "ಕನ್ನಡ"
}
```

---

## WASM API

In production, the frontend loads `WasmLibrary` from the compiled `.wasm` module. Methods are called directly in JavaScript and return JSON strings that the frontend parses.

All methods mirror their HTTP counterparts and return the same JSON shapes.

### Initialisation

```typescript
const wasm = await import('./wasm/akshara_mantapa.js');
await wasm.default();
const lib = new wasm.WasmLibrary();
```

The library instance is cached as a singleton after the first load.

---

### `lib.browseRandom(count)`

Returns an array of `count` random pages.

```typescript
const json = lib.browseRandom(1);
const pages = JSON.parse(json); // Page[]
```

---

### `lib.getPage(address)`

Returns the page at the given address.

```typescript
const json = lib.getPage("24ea75265.4.4.23.325");
const page = JSON.parse(json); // Page
```

On invalid address:

```json
{ "success": false, "error": "Invalid address format" }
```

---

### `lib.findText(text)`

Finds the canonical location where the text appears at the start of a page.

```typescript
const json = lib.findText("ಕನ್ನಡ");
const result = JSON.parse(json); // SearchResponse
```

---

### `lib.searchText(query)`

Finds the text at a random position within a page.

```typescript
const json = lib.searchText("ಕನ್ನಡ");
const result = JSON.parse(json); // SearchResponse
```

---

### `lib.next_page(address)`

Returns the next page. Includes a `success` field.

```typescript
const json = lib.next_page("24ea75265.4.4.23.325");
const result = JSON.parse(json);
// result.success === true
// result has all Page fields
```

---

### `lib.previous_page(address)`

Returns the previous page, or an error object at the first page.

```typescript
const json = lib.previous_page("0.1.1.1.1");
const result = JSON.parse(json);
// result.success === false at the first page
// result.error === "Already at the first page of the library"
```

---

## Address Format Reference

Both the HTTP and WASM APIs accept addresses in any of these formats:

| Format | Example |
|---|---|
| Raw hex | `93cebf0ea1c7096fe3de...` |
| Hierarchical (hex mandira) | `24ea75265...849e4ebd.4.4.23.325` |
| Hierarchical (Kannada mandira) | `ಕವಿರಾಜಮಾರ್ಗ.3.2.1.5` |

Kannada mandira input is only meaningful for small address values. For full library addresses the mandira is thousands of hex characters long and cannot be represented in the Kannada script display form.

See [[Address Format]] for a full description of the address system.

---

**Related pages:** [[Architecture]] · [[Address Format]] · [[Development Setup]]
