# Trust & Security Architecture — Branded PDF & Word Exporter for Confluence

*Last updated: December 2026*

**Publisher: Aiforve**

## 1. Runs on Atlassian (100% Zero Data Egress)
**Branded PDF & Word Exporter for Confluence** is built natively on **Atlassian Forge** (`nodejs24.x`) and qualifies for the **Runs on Atlassian** trust badge:
- **Zero External Servers:** We operate zero external backend servers, databases, proxies, or AI endpoints.
- **Zero Network Egress:** Our `manifest.yml` declares **no `permissions.external` domains** and **no webtriggers**. Confluence page bodies, tables, and attachments never leave Atlassian Cloud infrastructure and the authenticated user's browser session.
- **Automatic Data Residency:** Because all persistent configuration is stored exclusively in Forge Key-Value Storage (`@forge/kvs`), data residency automatically inherits your Confluence Cloud site's pinned region (EU, US, AU, DE, etc.).

## 2. Authentication & Strict User-Level Authorization (`asUser()`)
- All Confluence REST API v2 reads execute strictly under **`api.asUser()`** — never `api.asApp()`.
- An end user can never export a page, view a space, or inline an attachment that they do not already have Confluence permission to view.
- Space branding presets can only be modified by Space Administrators via Confluence Space Settings.

## 3. Zero Personal Data (PII) Stored
- We store **zero personal data** (no Atlassian `accountId`s, user names, email addresses, or exported document contents).
- `@forge/kvs` stores only non-personal space branding tokens keyed by `brand:space:{spaceId}` (company display label, hex colors, header/footer template strings, paper size, and optional raster space logo `<= 90 KB`).
- Exported PDF and `.docx` files are generated ephemerally in the user's browser memory and downloaded directly to their local device.

## 4. Permission Scopes Justification
| Forge Scope | Exact Purpose |
|---|---|
| `read:page:confluence` | Read the rendered HTML (`export_view`) and version metadata of the single Confluence page being exported by the current user. |
| `read:space:confluence` | Read Space name/key for cover page metadata and verify Space Settings access. |
| `read:attachment:confluence` | Read raster image attachments embedded on the exported page so images render cleanly inside offline PDFs and Word files without external network egress. |
| `storage:app` | Persist per-space branding presets (colors, header/footer text, raster logo) inside encrypted Atlassian Forge Key-Value Storage. |

## 5. Subprocessors
| Provider | Role | Accesses Confluence Data? |
|---|---|---|
| **Atlassian Pty Ltd** | Hosts Forge runtime, Confluence Cloud, and encrypted Forge KVS | Yes (Host Platform) |
| **GitHub Pages** | Hosts static public documentation & legal policies only | **No** |

## 6. Vulnerability Disclosure & Incident Response
If a security vulnerability is discovered, report it via our Marketplace Support channel. Critical security patches are deployed through Atlassian Forge within **48 hours** and reported in accordance with the Atlassian Marketplace Security Incident Process.
