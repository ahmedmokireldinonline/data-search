<div align="center">

# Data Search (Data-Pro)

### Internal data-search tool

**This is an internal tool. It is not published for download and it has no public release.**

</div>

Data Search is a desktop program that searches large people-and-ID databases the company already holds, merges results across several of them, and exports what it finds. It is the program behind the private Data-Pro repository, and it is used inside the company, not sold.

## What it does

- **Several databases at once** - the sidebar lists every loaded database with its row count and whether its index is ready.
- **Search by any known field** - Facebook ID, phone, first name, last name, email, language, country, city or hometown. Leave a field empty when you do not know it.
- **Merge and review** - rows that share a colour are the same person or the same number, and a Duplicates tab separates them from the rest.
- **Export** - XLSX, TXT, JSON or CSV, or save the result set to a folder.
- **Other sources in the bar** - further platform sources are listed and marked "coming soon" until they are wired in.
- **Facebook profile refresh across accounts** - each account runs in its own browser profile, with an optional proxy per account and a delay between accounts.
- **Arabic and English** interface.

## Requirements

- Windows.
- Python 3.12 with PySide6 (the admin installer sets this up), or the packaged build.

## Licensing and availability

Internal use only. There is no download, no release and no public licence for this program: it runs on the machines it was installed on, and the data it searches stays where the company keeps it.

## Screenshots

![Data Search: the search screen with two databases loaded, the search fields and the export buttons](docs/screenshots/01-search-data.png)

*The search screen: databases on the left, the search fields in the middle, and the result set with XLSX, TXT, JSON and CSV export.*

## More

- [Ahmed El Sayed on GitHub](https://github.com/ahmedmokireldinonline) - all projects
- [ChatixPro Sender](https://github.com/ahmedmokireldinonline/chatixpro-sender) - WhatsApp message sender for Windows
- [Printer Control](https://github.com/ahmedmokireldinonline/printer-control) - print queue control and diagnostics
- [MarketScout](https://github.com/ahmedmokireldinonline/marketscout) - desktop data collection and analysis

---

Developed by **Ahmed El Sayed** - SaaS developer, AI automation.
