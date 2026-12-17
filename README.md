# Hi, I'm Miguel Angel Gonzalez Higuita

**Process Automation Developer (RPA) · Python · Finance · Data**
Medellín, Colombia · Open to remote work (UTC-5)

I build Python bots that automate finance and accounting processes end to end, integrating SAP, web portals, Outlook and Teams, and running unattended in production every day. My invoice-posting workflow processes up to 348 invoices a day in under 40 minutes, replacing a full-time manual workload (about 160 hours a month).

I work as a Junior Software Developer on the Analytics and Automation team of a Colombian fashion retail group, and I'm looking to grow in finance automation, data transformation and data science.

## What I work with

- **Automation and RPA:** Python, Selenium, UiPath, Power Automate, Visual Basic
- **Enterprise systems:** SAP S/4HANA GUI Scripting
- **HTTP automation:** capturing a web app's requests and replaying them without a browser (session reuse, Windows authentication)
- **Data:** SQL, Power BI, pandas, Excel
- **Microsoft 365:** Outlook and Teams automation
- **Bot operations:** Windows Task Scheduler, orchestration, structured logging, retries and resume-from-failure
- **Web:** JavaScript, React, HTML, CSS, Flask
- **Applied AI:** LLM-based document extraction, Claude Code
- **Finance domain:** accounts payable, invoice posting, VAT and withholding taxes, reconciliations

## Featured projects

These are sanitized portfolio versions of automations I built at work. Company names, endpoints, credentials and data were replaced with placeholders.

| Project | What it does | Stack |
|---|---|---|
| [SapInvoicePostingBot](https://github.com/MiguelHiguita/SapInvoicePostingBot) | Daily supplier-invoice posting: downloads the case queue over HTTP, cross-checks the SAP ledger against a master file and posts with SAP GUI scripting | Python, SAP GUI Scripting, Selenium, requests |
| [UtilityInvoiceDownloader](https://github.com/MiguelHiguita/UtilityInvoiceDownloader) | Desktop app that downloads the latest invoice per contract from several utility provider portals, one plugin per provider | Python, Selenium, requests, pywebview, PyInstaller |
| [PowerBiReportExportBot](https://github.com/MiguelHiguita/PowerBiReportExportBot) | Captures Power BI Report Server export requests once, then replays them over HTTP with Windows authentication and emails each store its report | Python, requests, Playwright, Outlook |
| [RpaBotOrchestrator](https://github.com/MiguelHiguita/RpaBotOrchestrator) | Order-file orchestrator that schedules and chains unattended bots, with retries, alerts and remote launch | Python, PowerShell, Task Scheduler |
| [FixedAssetsInvoiceReconciliation](https://github.com/MiguelHiguita/FixedAssetsInvoiceReconciliation) | Looks up fixed-asset invoices in a case management system, extracts each item's description and emails the reconciliation | Python, requests, Selenium, pytest |
| [ExcelWebFormsApp](https://github.com/MiguelHiguita/ExcelWebFormsApp) | Local web app with login, user admin and audit log that writes each area's monthly figures into a shared Excel workbook | Python, Flask, JavaScript, xlwings |

### More automations

- [LeaseInvoiceApprovalBot](https://github.com/MiguelHiguita/LeaseInvoiceApprovalBot): approves lease invoices in a case management system, designed for 750 to 800 invoices a month
- [VatIndicatorsReport](https://github.com/MiguelHiguita/VatIndicatorsReport): compares the VAT indicator used in SAP with the expected one and emails the differences
- [IcaWithholdingIndicatorsReport](https://github.com/MiguelHiguita/IcaWithholdingIndicatorsReport): validates local (ICA) withholding tax against the rate master and reconciles it with the ledger
- [ReferenceKeysReport](https://github.com/MiguelHiguita/ReferenceKeysReport): validates ledger reference keys exported from SAP and emails exceptions to each user
- [SupportDocumentReport](https://github.com/MiguelHiguita/SupportDocumentReport): cross-checks SAP support documents against an e-invoicing portal
- [FranchiseMarginReport](https://github.com/MiguelHiguita/FranchiseMarginReport): weekly franchise margin report built from Power BI exports
- [BioagricolaInvoiceDownloader](https://github.com/MiguelHiguita/BioagricolaInvoiceDownloader): downloads utility invoices by replaying the portal's HTTP calls, no browser
- [TeamsWebhookNotifier](https://github.com/MiguelHiguita/TeamsWebhookNotifier): sends Teams messages and files through webhooks
- [WindowMaximizer](https://github.com/MiguelHiguita/WindowMaximizer): Win32 (ctypes) background monitor that opens application windows maximized

## Education

Software Development Technician, CESDE, Medellín (2025)

## Languages

Spanish (native) · English (intermediate)

## Contact

[LinkedIn](https://www.linkedin.com/in/miguel-angel-gonzalez-higuita-232155440) · miguel.gohi.2006@gmail.com
