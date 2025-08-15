Welcome to the CRM_Lite_App wiki!

# CRM Lite — Install & Usage

**CRM Lite** is a lightweight Java desktop CRM (JavaFX + SQLite) for quick contact and follow-up management.  
**Runs:** Terminal (`crm-lite`) or desktop icon (`CRM_Lite.command`).  
**Data:** Local SQLite file `crm_lite.db`.

---

## Features
- Contacts: name, company, industry, email, phone
- Log interactions: Call, Email, Meeting (timestamped)
- Search by Name / Company / Industry
- Follow-up date with row highlights (orange = due soon, red = overdue)

---

## Requirements
- Java **17+** (tested with Java **24**)
- JavaFX SDK **24** unzipped locally (e.g. `~/Downloads/javafx-sdk-24.0.2/`)
- Optional: SLF4J jars (included in repo)

> Tip: set the JavaFX path when building/running:
> `export JFX="$HOME/Downloads/javafx-sdk-24.0.2/lib"`

---

## Quick Start (already built)
- **Terminal:** run `crm-lite`
- **Desktop:** double-click `CRM_Lite.command`

If `crm-lite` isn’t found, install it (below).

---

## Install (User-level, no sudo)
```bash
chmod +x installer/install-user.sh
./installer/install-user.sh
# then:
crm-lite
