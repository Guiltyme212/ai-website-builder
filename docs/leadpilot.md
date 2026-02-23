# LeadPilot — Website Preview Generator (Full Spec)

## The Big Picture

A Google Sheet contains scraped business leads from Outscraper (Dutch plumbers, electricians, auto repair shops, etc). Each row has business name, website URL, phone, email, address, Google rating, opening hours — everything.

**When Dan changes a row's Status cell (column A) to "Go"**, the n8n workflow:

1. Reads that row's data from the sheet
2. Fetches the business's current website to extract their services/content
3. Sends all data to Claude API → generates a beautiful preview website as HTML
4. Deploys the HTML to Netlify → live at `businessname.netlify.app`
5. Writes the preview URL back to the sheet + updates status

---

## The Google Sheet

**Sheet URL:** https://docs.google.com/spreadsheets/d/1OzWg8ofzCUvXpuqPNklItCCeCLM97G6Lqq1TMpFU9-0/
**Sheet name:** Results from selected FROM OUTSCRAPER

### Column Mapping

| Column | Header | Content | Example |
|---|---|---|---|
| A | Status | Trigger column | `Needed preview` → `Go` → `Scraping` → `Building` → `Deployed` |
| B | Website | Their current site URL | http://www.klusservicenijdam.nl/ |
| C | PRoffesion | Business type | Plumber |
| D | Email | Contact email | info@klusservicenijdam.nl |
| E | Email status | Validation | RECEIVING / INVALID / BLACKLISTED |
| F | phone | Phone number | +31 6 24179897 |
| G | specialization | Full business name from Google | Klus-Service Nijdam Joure. Ook voor uw badkamer... |

### Additional Outscraper Columns (further right)

| Data | Example |
|---|---|
| Subtypes | Plumber, Bathroom remodeler, Construction company, Handyman |
| Address | Roefke 6, 8502 BV Joure |
| City | Joure |
| Postal code | 8502 BV |
| Rating | 5 |
| Reviews | 4 |
| Working hours | Monday 8am-8pm, Tuesday 8am-8pm... |
| Website description | Klus-Service Nijdam Joure, Klusbedrijf / Onderhoudsbedrijf... |
| Company description | Onderhoud, Verbouw, Klusjesman, Tegelzetter, Stukadoor... |
| Photo URL | Google Maps photo |
| Logo URL | Google Maps logo |

**The sheet already has ALL the business data. The workflow does NOT need to scrape Google Maps.**

---

## Status Flow (column A)

```
Needed preview  →  (Dan manually changes to:)
Go              →  (workflow picks up, changes to:)
Scraping        →  (fetching their current website content)
Building        →  (Claude API generating HTML)
Deploying       →  (pushing to Netlify)
Deployed        →  (done — preview URL written to sheet)
Error           →  (something failed — error info in notes)
```

**Trigger logic:** Poll the sheet every 2 minutes. Find rows where column A = "Go". Process ONE row at a time.

---

## Workflow Nodes (in order)

```
1. Schedule Trigger (every 2 min)
       ↓
2. Google Sheets — Read all rows from sheet
       ↓
3. IF — Filter: column A (Status) equals "Go"
       ↓
4. Limit — Take only first matching row (process one at a time)
       ↓
5. Google Sheets — Update row: set Status = "Scraping"
       ↓
6. HTTP Request — GET the URL from column B (their current website)
       ↓
7. Code — Extract text content from HTML
       ↓
8. Google Sheets — Update row: set Status = "Building"
       ↓
9. HTTP Request — POST to Claude API with all business data + scraped content
       ↓
10. Code — Extract HTML from Claude response (content[0].text)
       ↓
11. Google Sheets — Update row: set Status = "Deploying"
       ↓
12. Code — Slugify business name + create ZIP buffer with index.html
       ↓
13. HTTP Request — POST to Netlify API: create site
       ↓
14. HTTP Request — POST to Netlify API: deploy ZIP
       ↓
15. Google Sheets — Update row: set Status = "Deployed" + write Preview URL
```

If any step fails → catch with Error Trigger → set Status = "Error".

---

## External APIs

### Claude API (generates the preview website HTML)

- **Endpoint:** `https://api.anthropic.com/v1/messages`
- **Model:** `claude-sonnet-4-20250514`
- **Headers:**
  - `x-api-key: {stored as n8n credential}`
  - `anthropic-version: 2023-06-01`
  - `Content-Type: application/json`

**Request body:**
```json
{
  "model": "claude-sonnet-4-20250514",
  "max_tokens": 8000,
  "system": "SYSTEM PROMPT (see below)",
  "messages": [
    {"role": "user", "content": "BUSINESS DATA (see below)"}
  ]
}
```

**System prompt:**
```
You are an expert web designer. Generate a complete single-file HTML website for a local Dutch business.

RULES:
- Single HTML file. ALL CSS in a <style> tag. No external CSS files.
- Mobile-first responsive design.
- Language: Dutch.
- Use ONLY the real business data provided. NEVER invent or placeholder anything.
- If data is missing, omit that section entirely.

DESIGN:
- Background: #0a0a0a
- Accent: #10b981 (emerald green), gradient to #059669
- Text: #f2f2f4 primary, #9a9aaa secondary
- Fonts: Google Fonts — Sora for headings, Outfit for body
- Cards: rgba(255,255,255,0.05) background, rgba(255,255,255,0.1) borders
- Subtle green glow on hero. Smooth, modern, premium feel.

SECTIONS (in this order):
1. HERO — Business name large, description, green "Bel ons" button with real tel: link, city
2. DIENSTEN — Grid of their actual services, clean layout
3. WAAROM ONS — Google rating with stars, review count, experience/trust signals
4. OPENINGSTIJDEN — Table with their real opening hours (if available)
5. CONTACT — Phone (click-to-call), email, full address, Google Maps embed
6. FOOTER — Business name, © 2026, "Website gemaakt door AiBoostly" linking to https://aiboostly.com

OUTPUT: Return ONLY the complete HTML starting with <!DOCTYPE html>. No explanation, no markdown fences.
```

**User prompt template:**
```
Build a website for this business:

Business: {column G - specialization / business name}
Type: {column C - PRoffesion}
Services: {subtypes column from sheet}
Phone: {column F}
Email: {column D}
Address: {address from sheet}
City: {city from sheet}
Postal code: {postal code}
Google Rating: {rating} stars ({reviews} reviews)
Opening hours: {working_hours from sheet}
Description: {website_description or company_description from sheet}

Content scraped from their current website:
---
{scraped text from step 7}
---

Use ALL the real information above. Build the website in Dutch.
```

**Response parsing:** HTML is in `response.content[0].text` — extract directly.

### Netlify API (deploys the preview site)

- **Base:** `https://api.netlify.com/api/v1`
- **Auth:** `Authorization: Bearer {token from n8n credential}`

**Step 1 — Create site:**
```
POST https://api.netlify.com/api/v1/sites
Body: {"name": "klus-service-nijdam"}
→ returns { "id": "site_id", "name": "klus-service-nijdam" }
```

**Step 2 — Deploy HTML:**
```
POST https://api.netlify.com/api/v1/sites/{site_id}/deploys
Headers: Content-Type: application/zip
Body: ZIP file containing index.html at root
→ site goes live at https://klus-service-nijdam.netlify.app
```

**Slugify logic:**
- Lowercase everything
- Replace spaces and special chars with hyphens
- Remove consecutive hyphens
- Strip "B.V.", "B.V", parentheses, dots
- Max 63 characters
- Example: "Klus-Service Nijdam Joure. Ook voor uw badkamer..." → `klus-service-nijdam-joure`

**ZIP creation in Code node:**
```javascript
const JSZip = require('jszip');
const zip = new JSZip();
zip.file('index.html', $input.first().json.html);
const buffer = await zip.generateAsync({ type: 'nodebuffer' });
return [{ json: { data: buffer.toString('base64') }, binary: { file: { data: buffer.toString('base64'), mimeType: 'application/zip', fileName: 'site.zip' } } }];
```

### Website Scraping (Code node)

```javascript
const html = $input.first().json.data || $input.first().json.body || '';
const text = html
  .replace(/<script[\s\S]*?<\/script>/gi, '')
  .replace(/<style[\s\S]*?<\/style>/gi, '')
  .replace(/<[^>]+>/g, ' ')
  .replace(/\s+/g, ' ')
  .trim()
  .substring(0, 4000);
return [{ json: { scraped_content: text } }];
```

---

## Important Rules

1. **Process ONE row at a time.** Don't batch — Claude API and Netlify have rate limits.
2. **Update status at EVERY step** so Dan can see progress in the sheet in real time.
3. **If any step fails**, set Status = "Error" and move on.
4. **Every generated website MUST include** "Website gemaakt door AiBoostly" in the footer linking to https://aiboostly.com
5. **All websites in Dutch.** The businesses are Dutch, the customers are Dutch.
6. **Netlify site names** must be lowercase, a-z 0-9 and hyphens only, max 63 chars.
7. **Don't process rows where email status is INVALID or BLACKLISTED** — skip them, set status to "Skipped - invalid email".

---

## Already Deployed (Working Examples)

- https://boerhof-accountants.netlify.app
- https://sjonnie-gitaar.netlify.app
