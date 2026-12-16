# DPM Skills Platform

> **Internal tool for Orange Business — Delivery Practice**
> One place for Delivery Project Managers to record their certifications, tools and delivery experience, and for managers to see capability, coverage and gaps across every cluster.

**[Open the platform](https://ahmedwalid4499.github.io/dpm-skills-platform/)** — no login, no installation, runs entirely in the browser.

---

## What it does

| Page | For | What you get |
|------|-----|--------------|
| **Overview** | Everyone | Live team snapshot and entry points to every tool |
| **Team Dashboard** | Managers | Certification coverage, skills matrix, gaps and risks, people directory, side-by-side comparison |
| **Profile Builder** | DPMs | A guided 11-step profile, exported as PDF, Word or a data file |
| **Certifications** | Everyone | 18 curated PM certifications and 15 data-analytics courses with cost, prep time and exam format |
| **Ask a Colleague** | Everyone | Pick colleagues and a topic; Outlook opens with the request filled in |
| **Useful Links** | Everyone | Related internal tools |

---

## Team Dashboard

The dashboard always shows one **team dataset**. Filters at the top (cluster, manager, free-text search) apply to every tab.

| Tab | Content |
|-----|---------|
| **Overview** | Headline figures · certification coverage by cluster · coverage per cluster · certifications per member · gaps and risks (single-holder certifications, members with nothing recorded, cluster gaps, stale or missing profiles) · delivery competencies, tools and products once detailed profiles exist |
| **Skills matrix** | Person × certification grid, grouped by cluster. Also available for delivery competencies, tools and products |
| **People** | Sortable, searchable directory. Click a person for their full profile |
| **Compare** | Two people side by side, with a competency radar when both have detailed profiles |

Cluster colours mean the same thing everywhere: N&S EU orange, DACH blue, Benelux green.

### Where the data comes from

The dataset is built in two layers:

1. **Base dataset** — one of:
   - the **built-in roster** (names, clusters, managers and certifications held in the page itself), or
   - a **team workbook** (`.xlsx` / `.csv`) imported from *Data → Import team workbook*, or
   - a **saved report** (`.json`) opened from *Data → Open saved report*.
2. **Individual profiles** — `.json` files exported from the Profile Builder (*Data → Import profiles*). They are merged on top of the base dataset, matched by name, and add tools, skills, products and languages.

Everything stays in the browser that imported it (`localStorage`). Nothing is uploaded anywhere. *Data → Reset to built-in roster* clears it.

### The team workbook (Excel)

*Data → Download blank Excel template* produces a workbook with the exact layout the dashboard reads. *Export → Excel workbook* writes the current dataset in the same layout, so a file can be exported, edited in Excel and imported again.

Sheet **Team** — one row per person:

| Column | Notes |
|--------|-------|
| Name | Required. People are matched by name |
| Email | |
| Cluster | `N&S EU (Inc. Transversal)`, `DACH (Inc. BASF)` or `Benelux` |
| Manager | |
| Job Role | |
| Certifications | Several values separated by `;` |
| Tools | Several values separated by `;` |
| Skills | Several values separated by `;` |
| Products | Several values separated by `;` |
| Languages | Several values separated by `;`, optional level in brackets: `English (Fluent)` |
| Last Updated | Date, `YYYY-MM-DD` |

Sheet **Lists** holds the standard names for clusters, certifications, tools, skills and products. Sheet **Read me** repeats these rules for whoever maintains the file.

Common spellings are normalised on import (for example `ACP` → `PMI-ACP`, `SAFE` → `SAFe`).

### Loading the workbook automatically

To have every visitor see the same workbook without importing it, set its address in `index.html`:

```js
const DATA_SOURCE = {
  excelUrl:  '',     // link to the team workbook (.xlsx or .csv). Empty = built-in roster.
  sheetName: ''      // optional sheet name; defaults to "Team", then the first sheet
};
```

The link must return the file itself to an anonymous browser request (direct download, cross-origin access allowed). A link that needs a sign-in — most SharePoint and OneDrive links — cannot be read this way. Note that anything written in the page source, including this link, is visible to anyone who can open the site.

### Exports

*Export → Excel workbook* · *Saved report (.json)* · *Print or save as PDF* (overview and skills matrix on A4). *AI summary* drafts a written summary of the current selection using a Claude API key that you enter yourself; the key is stored only in your browser.

---

## Profile Builder

An 11-step guided form. It saves as you go and can be resumed.

| Step | Content |
|------|---------|
| 1 | Basic info — name, role, summary, photo, APM cluster |
| 2 | Education |
| 3 | Languages with proficiency level |
| 4 | Professional links |
| 5 | Certifications — 22 preloaded, plus custom |
| 6 | Tools and platforms — 25 preloaded, plus custom |
| 7 | Professional skills — 28 across 5 PM domains |
| 8 | Products and services — 25 preloaded, plus custom |
| 9 | Work experience |
| 10 | Custom sections |
| 11 | Template and generate — Minimal, Corporate, Modern, Executive, Editorial |

**Exports:** PDF (A4, generated in the browser) · Word document · **profile data file (`.json`)** for the Team Dashboard · print · SharePoint hand-off (downloads the data file and opens your team folder).

To update a profile later, choose *Update an existing profile* and load the `.json` file from last time.

---

## Certifications

18 project-management certifications with provider, exam format, price, preparation time, difficulty and renewal rules, each linking to the official page, plus 15 data-analytics and reporting courses. Searchable and filterable by domain.

## Ask a Colleague

Search the directory across the three clusters, select one or more people, pick a topic and write the message. One click opens Outlook with recipients, subject and body filled in.

| Cluster | Manager |
|---------|---------|
| N&S EU (Inc. Transversal) | Karim ElZarka / Peter Sabet |
| DACH (Inc. BASF) | Peter Sabet |
| Benelux | Maryam Etry |

---

## Technical details

| Detail | Value |
|--------|-------|
| Format | One self-contained file, `index.html` |
| Hosting | GitHub Pages (static) |
| Backend / login | None |
| Libraries | Chart.js 4.4.1 · JSZip 3.10.1 · html2pdf.js and SheetJS (both loaded only when needed) · Google Fonts |
| Fonts | Inter, DM Mono |
| Themes | Light (default) and dark, toggled in the header |
| Layout | Responsive; slide-in navigation on small screens |

### Browser storage

| Key | Purpose |
|-----|---------|
| `obTheme` | Theme preference |
| `ob_dpm_base_v2` | Imported team workbook or saved report |
| `ob_dpm_imports_v2` | Individual profiles merged on top |
| `ob_dpm_draft_v1` | Profile Builder draft |
| `ob_sp_site_url` | SharePoint site address (remembered) |
| `ob_claude_key` | API key for the AI summary, if entered |

### Files

```
/
├── index.html    ← the entire platform
└── README.md
```

---

## Maintaining the built-in roster

The built-in roster is used whenever no workbook or report has been imported. It is made of two lists in `index.html`:

- `CONN_DPMS` — the directory: name, email, cluster, manager. Add or remove people here.
- `HARDCODED_TEAM` — certifications per person. Names must match the directory.

```js
{ name:'Ahmed Osama', certs:["PMP","ACP","PSM1","ITIL Foundation","MSC"] },
```

For anything beyond occasional changes, maintain the team in the Excel workbook instead and import it.

To add an option to the Profile Builder, search for `id="certGrid"`, `id="toolGrid"`, `id="skillGrid"` or `id="productGrid"` and add a line:

```html
<label class="check-label"><input type="checkbox" value="New Tool Name"> New Tool Name</label>
```

---

## Preloaded lists

### Certifications (22 preloaded in wizard)
PMP · PRINCE2 · PRINCE2 Agile · PMI-ACP · PMI-RMP · PMI-PBA · CAPM · CSM · SAFe · AgilePM · ITIL v4 · TOGAF · CISSP · CompTIA Project+ · Six Sigma Green Belt · Six Sigma Black Belt · MSP · MoP · P3O · MoR · OKR Practitioner · Design Thinking

### Tools & Platforms (25 preloaded)
MS Project · Jira · Confluence · Smartsheet · Asana · Monday.com · Trello · Wrike · Notion · ServiceNow · SAP · Oracle · Salesforce · Power BI · Tableau · Excel Advanced · PowerPoint · SharePoint · Teams / Zoom · Miro / Mural · Azure DevOps · GitHub · Python · SQL · Primavera P6

### Products & Services (25 preloaded)
Fortinet · Palo Alto Networks · Cisco Devices · Unified Communications · LAN Devices · WAN / SD-WAN · MPLS Networks · Cloud Connectivity · Microsoft 365 · Microsoft Azure · AWS · Google Cloud · Managed Security Services · SOC / SIEM · Endpoint Security · Zero Trust Network Access · Contact Centre Solutions · Video Conferencing · IoT Solutions · Data Centre Services · Backup & Recovery · Network Monitoring · IP Telephony / VoIP · Business Internet · Digital Workplace

---

## Updating and deploying

1. Edit `index.html`
2. Commit and push to `main`
3. GitHub Pages redeploys within about a minute

---

## Related internal tools

| Tool | Link |
|------|------|
| FTE Calculator | [ahmedwalid4499.github.io/FTE-Calculator](https://ahmedwalid4499.github.io/FTE-Calculator/) |
| DPMs Portal *(in development)* | [ahmedwalid4499.github.io/dpms-portal](https://ahmedwalid4499.github.io/dpms-portal/) |

---

## Author

**Ahmed El-Bourgy**  
Delivery Project Manager — Orange Business, N&S EU (Inc. Transversal)  
[ahmed.elbourgy.ext@orange.com](mailto:ahmed.elbourgy.ext@orange.com)

---

## Internal use only

This platform is built exclusively for internal use within the Orange Business Delivery Practice. It contains no external-facing data and should not be shared outside the organisation. All profile data is processed entirely in the browser — nothing is sent to any server.

---

*© 2026 Ahmed El-Bourgy · All rights reserved*
