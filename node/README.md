# BuiltWith AI First SDK

## Current API endpoints

Existing unversioned registry methods now use v2; explicit v2 aliases remain available. Registry JSON is an array with per-endpoint tools and discovery `Overview` objects.

Relationships requests return one page (up to 1000 records). Pass `next_page` as `PAGE` while `more_results` is true, keeping the lookup domain and IP option unchanged. `OFFSET` and `SKIP` are not supported. Bulk Domain retains its separate `/v23/domain/bulk` routes.

## Domain API

Domain metadata includes ranked `BusinessModel`, `TargetCustomer`, and `CustomerSize` arrays. Each entry has a `Name` and a `Likelihood` score from 0 to 100. Technology records include numeric `confidence` scores from 0 to 1. Full JSON responses include `Meta.company_reg`, an array of company registration records with string `type` and `number` fields; registration numbers preserve leading zeros. The array is empty when unavailable or metadata is excluded. See the [API reference](https://api.builtwith.com/llms.txt). Full domain methods preserve metadata; live technology lookups include `confidence` and return technology records only.

Official SDK for the [BuiltWith](https://builtwith.com) MCP API. Available for **Node.js** and **.NET**.

## API Key

Get your API key at [https://api.builtwith.com](https://api.builtwith.com).

Set it as an environment variable:

```bash
export BUILTWITH_API_KEY=your-key-here
```

---

## Node.js

### Requirements

- Node.js >= 22.0.0

### Installation

```bash
npm install @builtwith/sdk
```

### Quick Start

```js
const { BuiltWithClient } = require('@builtwith/sdk');

const client = new BuiltWithClient(process.env.BUILTWITH_API_KEY);

const result = await client.domain_lookup_live({ domain: 'spotify.com' });
if (result.ok) {
  console.log(result.data);
} else {
  console.log(result.error);
}
```

### Available Methods

| Method | Parameter | Description |
|---|---|---|
| `domain_lookup_live({ domain })` | Root domain | Live technology lookup |
| `domain_lookup({ lookup })` | Root domain | Full domain API data |
| `change({ lookup, since? })` | Root domain or domain array | Technology additions/removals since a date |
| `lists({ tech, otherTechs?, business_model?, meta?, filters?, ... })` | Technology name | Sites using a technology with optional business classifications and numeric filters such as `REVENUE`, `SPEND`, and `EMPLOYEES` |
| `ecommerce_categories()`, `primary_businesses()` | — | List valid category and primary business filter IDs |
| `relationships({ lookup })` | Root domain | Related websites |
| `free_summary({ lookup })` | Root domain | Free category/group counts |
| `company_to_url({ company })` | Company name | Domains from a company name |
| `tags_lookup({ lookup })` | IP or attribute | Related domains from IP or attributes |
| `recommendations({ lookup })` | Root domain | Technology recommendations |
| `redirects({ lookup })` | Root domain | Live and historical redirects |
| `keywords({ lookup })` | Root domain | Keyword data |
| `trends({ tech })` | Technology name | Technology trend data |
| `product_search({ query })` | Search query | Ecommerce product search |
| `trust({ lookup })` | Root domain | Trust scoring |
| `vat({ lookup })` | Root domain(s), comma-separated (1–16) | VAT, GST, and other company registration numbers |
| `vat_types()` | — | Reference list of registration types (no API key required) |
| `whoami()` | — | Account limits, credit costs, endpoint inventory (no API credits) |
| `usage()` | — | Current credit balance (no API credits) |
| `mcp_registry({ search?, category?, offset? })` | — | Search/browse the BuiltWith MCP registry (v1) of discovered remote MCP servers (no API credits) |
| `mcp_registry_v2({ search?, category?, offset? })` | — | Search/browse the BuiltWith MCP registry (v2) of discovered remote MCP servers, with per-endpoint auth flags and first/last detected dates (no API credits) |
| `vector_search({ query, limit? })` | Search query | Semantic technology/category search |
| `ask({ query, commit?, nextOffset?, meta? })` | Natural language query | Natural language website list lookup; set `commit: true` for a full report (up to 1000 results); paginate with `nextOffset` |
| `payment_discovery()` | — | Agent Payment API: credit balance |
| `payment_configuration()` | — | Agent Payment API: spending limits |
| `payment_purchase({ credits })` | Integer ≥ 2000 | Agent Payment API: purchase credits |
| `BuiltWithClient.agent_auth_start()` | — | Start Device-Code Authorization (static, no key required) |
| `BuiltWithClient.agent_auth_token(device_code)` | Device code string | Poll for auth result and access token (static, no key required) |

### Response Format

Every method returns:

```js
{
  ok: true | false,
  data: { ... },      // parsed result (null on error)
  raw: { ... },       // raw JSON-RPC response
  error: { ... },     // error details (null on success)
  meta: { request_id, tool, cached }
}
```

### Running Examples

```bash
cd node
BUILTWITH_API_KEY=your-key npm run example
```

---

## .NET (C#)

### Requirements

- .NET 8.0 or .NET Framework 4.8

### Quick Start

```csharp
using BuiltWith.Sdk;

var apiKey = Environment.GetEnvironmentVariable("BUILTWITH_API_KEY");
using var client = new BuiltWithClient(apiKey);

var result = await client.domain_lookup_live("spotify.com");
if (result.Ok)
    Console.WriteLine(result.Data);
else
    Console.WriteLine(result.Error.Message);
```

### Available Methods

All methods accept a `CancellationToken` as an optional last parameter.

| Method | Parameter | Description |
|---|---|---|
| `domain_lookup_live(domain)` | `string` | Live technology lookup |
| `domain_lookup(lookup)` | `string` | Full domain API data |
| `lists(tech, ..., businessModel?, targetCustomer?, customerSize?, meta?)` | `string` | Sites using a technology with optional business classifications and numeric filters such as `REVENUE`, `SPEND`, and `EMPLOYEES` |
| `ecommerce_categories()`, `primary_businesses()` | — | List valid category and primary business filter IDs |
| `relationships(lookup)` | `string` | Related websites |
| `free_summary(lookup)` | `string` | Free category/group counts |
| `company_to_url(company)` | `string` | Domains from a company name |
| `tags_lookup(lookup)` | `string` | Related domains from IP or attributes |
| `recommendations(lookup)` | `string` | Technology recommendations |
| `redirects(lookup)` | `string` | Live and historical redirects |
| `keywords(lookup)` | `string` | Keyword data |
| `trends(tech)` | `string` | Technology trend data |
| `product_search(query)` | `string` | Ecommerce product search |
| `trust(lookup)` | `string` | Trust scoring |
| `vat(lookup)` | `string` | VAT, GST, and other company registration numbers |
| `vat_types()` | — | Reference list of registration types (no API key required) |
| `whoami()` | — | Account limits, credit costs, endpoint inventory (no API credits) |
| `usage()` | — | Current credit balance (no API credits) |
| `mcp_registry(search?, category?, offset?)` | `string?`, `string?`, `int?` | Search/browse the BuiltWith MCP registry (v1) of discovered remote MCP servers (no API credits) |
| `mcp_registry_v2(search?, category?, offset?)` | `string?`, `string?`, `int?` | Search/browse the BuiltWith MCP registry (v2) of discovered remote MCP servers, with per-endpoint auth flags and first/last detected dates (no API credits) |
| `vector_search(query, limit?)` | `string`, `int?` | Semantic technology/category search |
| `payment_discovery()` | — | Agent Payment API: credit balance |
| `payment_configuration()` | — | Agent Payment API: spending limits |
| `payment_purchase(credits)` | `int` ≥ 2000 | Agent Payment API: purchase credits |
| `BuiltWithClient.agent_auth_start()` | — | Start Device-Code Authorization (static, no key required) |
| `BuiltWithClient.agent_auth_token(deviceCode)` | `string` | Poll for auth result and access token (static, no key required) |

### Response Format

Every method returns an `SdkResult`:

```csharp
result.Ok       // bool
result.Data     // object - parsed result
result.Raw      // object - raw JSON-RPC response
result.Error    // SdkError - error details (null on success)
result.Meta     // SdkMeta - request_id, tool, cached
```

### Running Examples

```bash
cd csharp/Examples
BUILTWITH_API_KEY=your-key dotnet run
```

---

## Agent Device-Code Authorization

Agents can obtain a temporary `bw-` prefixed API token without the user pasting their key. These are **static methods** — no API key or client instance required.

```js
// Node.js
const { BuiltWithClient } = require('@builtwith/sdk');

// Step 1: start the flow
const start = await BuiltWithClient.agent_auth_start();
// start.data => { device_code, verification_uri }

console.log(`Open in browser: ${start.data.verification_uri}`);

// Step 2: poll every 5 seconds
const token = await BuiltWithClient.agent_auth_token(start.data.device_code);
// token.data => { status: 'pending' | 'approved' | 'denied', access_token? }

if (token.data.status === 'approved') {
  const client = new BuiltWithClient(token.data.access_token);
  // use client normally
}
```

```csharp
// C#
var start = await BuiltWithClient.agent_auth_start();
// start.Data => { device_code, verification_uri }

var token = await BuiltWithClient.agent_auth_token(deviceCode);
// token.Data => { status, access_token }
```

---

## Agent Payment API

The payment methods let AI agents check credit balances, view spending configuration, and purchase credits. They route through the standard MCP endpoint using your existing API key. Configure billing at [payments.builtwith.com/agent-payment-api-config](https://payments.builtwith.com/agent-payment-api-config).

```js
// Node.js
const result = await client.payment_discovery();
// result.data => { credits_total, credits_used, credits_available }
```

```csharp
// C#
var result = await client.payment_discovery();
```

---

## Prompt Helpers

Both SDKs include prompt helper methods for use with AI agents:

- `prompt_analyze_tech_stack(domain)`
- `prompt_find_related_websites(domain)`
- `prompt_get_technology_recommendations(domain)`
- `prompt_research_company(company)`
- `prompt_check_domain_trust(domain)`

These return structured prompt objects for MCP-compatible AI workflows.

## License

MIT

Relationships paging: `client.relationships({ lookup: "example.com", page: 2, ip: true })`. Use MCP server 1.13.0 or later for these endpoint versions and paging options.
