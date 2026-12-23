<div align="center">

# Data Search (Data-Pro)

### Desktop search, merge and export for people and ID databases

**This is an internal tool. It is not published for download and it has no public release.**

</div>

Data Search is a Windows desktop program for searching and querying databases of people and ID records. It ships with no data and no database of its own: you point it at your own database files, and it searches inside them, merges what matches across them, and exports the result.

Everything runs on the machine it is installed on: the search, the merge, the session storage and the serial check. The program itself does not send anything out. The only network use is the update check, and it can be switched off.

## What it searches on

Every field below is a column the program looks for in your database. It maps the usual names for each field onto whatever the table really has, so the table does not have to be called `data` and the columns do not have to be in any particular order.

| Field | Column names it recognises |
| --- | --- |
| Facebook ID | `fbid`, `fb_id`, `facebook_id`, `profile_id`, `uid`, `id` |
| Phone | `phone`, `phone_number`, `mobile`, `mobile_number`, `tel`, `telephone`, `number` |
| First name | `first_name`, `firstname`, `fname`, `given_name`, `first` |
| Last name | `last_name`, `lastname`, `lname`, `surname`, `family_name`, `last` |
| Full name | `name`, `full_name`, `fullname`, `display_name`, `person_name` |
| Email | `email`, `e_mail`, `email_address`, `mail` |
| Language | `locale`, `language`, `lang` |
| Country | `country`, `country_name`, `nation` |
| City | `location`, `city`, `town`, `current_city`, `address` |
| Hometown | `hometown`, `home_town`, `birthplace`, `birth_place` |
| Work | `work`, `employer`, `company`, `job`, `occupation`, `workplace` |
| Education | `education`, `school`, `college`, `university`, `study` |
| Relationship | `relationship`, `relationship_status`, `marital_status`, `marital` |
| Religion | `religion`, `faith` |
| Birthday | `birthday`, `birth_date`, `birthdate`, `dob`, `date_of_birth` |
| Birth year | `birthday_year`, `birth_year`, `birthyear`, `year` |
| About | `about_me`, `about`, `aboutme`, `bio`, `description` |
| Gender | `gender`, `sex` |

**How the search works.** Fill in any of the fields and leave the rest empty: a filled field narrows the result, an empty one is ignored. Each field can match **exactly** or **contain** the value, and a field takes one value or a comma-separated list. There is a gender filter, a row limit, and a separate search that takes a file of IDs or phone numbers instead of typing them. Results stream in batches, so a table with hundreds of thousands of rows does not have to fit in memory.

## What it merges

- **Across files.** Pick two or more database files and the program matches the people between them: by Facebook ID first, then by phone, then by the exact name plus city. Anything it is not sure about is not merged, and is listed as a conflict for you to look at.
- **Inside one file.** A duplicate view groups rows that are the same person or the same number; rows that share a colour belong to the same group.

## What it exports

The result set goes out as **XLSX, CSV, TXT or JSON**, saved to a folder you choose. The export carries the full field order above, not only the columns you searched on.

## Name matching

Arabic and Latin names are normalised for comparison only: tashkeel and tatweel are stripped, the alef and hamza forms are unified, `ة` and `ى` are unified, Arabic-Indic digits become Latin digits, and Latin is case-folded. The stored name is never changed and two people are never merged automatically: the report only shows the look-alike pairs, and a person decides.

## The rest of the program

- **Facebook accounts** - each account runs in its own browser profile, with an optional proxy per account (host, port, user, password), and sessions can be imported and exported.
- **Profile refresh** - reads the stored row against what is live on the account and shows the differences; you apply them, or save a modified copy. It runs with a pacing delay between rows.
- **Activation** - a serial per machine, checked without an internet connection.
- **Terms of use** - accepted once, on first run.
- **Arabic and English** interface, Arabic first.

## Sources

The app carries a platform strip. Facebook is the live one today: the profile refresh works against the accounts you have saved. The other sources are announced inside the app and marked "coming soon", so they are listed here as they appear there, not as working features.

| Source | State |
| --- | --- |
| <img src="docs/marks/facebook.svg" width="16" height="16" alt="Facebook"> Facebook | Live: profile refresh across saved accounts |
| <img src="docs/marks/linkedin.svg" width="16" height="16" alt="LinkedIn"> LinkedIn | Coming soon |
| <img src="docs/marks/instagram.svg" width="16" height="16" alt="Instagram"> Instagram | Coming soon |
| <img src="docs/marks/apollo.svg" width="16" height="16" alt="Apollo"> Apollo | Coming soon |
| <img src="docs/marks/zoominfo.svg" width="16" height="16" alt="ZoomInfo"> ZoomInfo | Coming soon |
| <img src="docs/marks/reddit.svg" width="16" height="16" alt="Reddit"> Reddit | Coming soon |
| <img src="docs/marks/maps.png" width="16" height="16" alt="Google Maps"> Google Maps | Coming soon |
| Data Ecommerce | Coming soon (the program's own name and mark) |

The marks are the companies' own artwork, used only to name the platform. Each belongs to its owner, and nothing here implies sponsorship, partnership or endorsement. Apollo, ZoomInfo, LinkedIn, Instagram, Facebook and Reddit marks are the official geometry as published by those companies; the Google Maps mark is Google's published product asset. "Data Ecommerce" is this program's own name and uses a neutral commerce mark drawn for it.

## Screenshots

All screenshots are of the real program, captured from the current build, 3.5.6 (8 December 2026), on a demo database with sample rows.

**The search screen**, with two databases loaded and their row counts:

![Data Search search screen with two databases loaded](docs/screenshots/01-search-screen.png)

**The result set** under the same screen, 800 matching rows from two databases, with the export buttons:

![Data Search results table with matching rows and export buttons](docs/screenshots/02-results.png)

**Facebook accounts**, one browser profile per account and an optional proxy for each:

![Data Search Facebook accounts manager](docs/screenshots/03-facebook-accounts.png)

**Profile refresh**, comparing the stored row with what is live on the account:

![Data Search profile refresh window](docs/screenshots/04-profile-refresh.png)

**Merge databases**, matching people across two or more files:

![Data Search merge databases window](docs/screenshots/05-merge-databases.png)

**Name similarity**, the look-alike report with the normalised form next to the stored name:

![Data Search name similarity report](docs/screenshots/06-name-similarity.png)

**Proxy for the selected account**, host, port, user and password:

![Data Search proxy dialog](docs/screenshots/07-proxy.png)

**Terms of use**, accepted once on first run:

![Data Search terms of use](docs/screenshots/08-terms.png)

## Requirements

- Windows 10 or 11, 64-bit.
- Python 3.12 with PySide6; the admin installer downloads and sets both up, so nothing has to be installed by hand.
- SQLite 3.25 or later, which ships with Python.
- Database files as `.db`, `.sqlite` or `.sqlite3`.

## Licensing and availability

Internal use only. There is no download, no release and no public licence for this program: it runs on the machines it was installed on, with a serial issued per machine.

## More

- [Ahmed El Sayed on GitHub](https://github.com/ahmedmokireldinonline) - all projects
- [ChatixPro Sender](https://github.com/ahmedmokireldinonline/chatixpro-sender) - WhatsApp message sender for Windows
- [Printer Control](https://github.com/ahmedmokireldinonline/printer-control) - print queue control and diagnostics
- [MarketScout](https://github.com/ahmedmokireldinonline/marketscout) - desktop data collection and analysis

---

Developed by **Ahmed El Sayed** - SaaS developer, AI automation.
