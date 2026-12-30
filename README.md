<div align="center">

<img src="images/logo.svg" width="96" alt="Folio logo">

# Folio

**Does your ERP match the tax records?**

Folio reads supplier invoices, checks them against ARCA, Argentina's tax authority,<br>and shows exactly where the accounting system disagrees.

[Demo](#demo) · [Features](#features) · [How it works](#how-it-works) · [Architecture](#architecture) · [Engineering decisions](#engineering-decisions)

<img src="https://img.shields.io/badge/status-in_production-2ea44f" alt="status: in production"> <img src="https://img.shields.io/badge/ERP_access-read_only-c62a3a" alt="ERP access: read only"> <img src="https://img.shields.io/badge/source-private-555555" alt="source: private">

<img src="https://img.shields.io/badge/React-TypeScript-a3142d?logo=react&logoColor=white" alt="React: TypeScript"> <img src="https://img.shields.io/badge/Node.js-Express-a3142d?logo=nodedotjs&logoColor=white" alt="Node.js: Express"> <img src="https://img.shields.io/badge/PostgreSQL-Drizzle_ORM-a3142d?logo=postgresql&logoColor=white" alt="PostgreSQL: Drizzle ORM"> <img src="https://img.shields.io/badge/Python-PDF_worker-a3142d?logo=python&logoColor=white" alt="Python: PDF worker">

**English** | [Español](README.es.md)

</div>

## Demo

https://github.com/user-attachments/assets/811276f5-e049-4faa-9d7f-bdffb167d8ce

> [!NOTE]
> This is a showcase repository: the source code is private. The screens come from the real system running on fictional data: every company, supplier, tax ID and invoice is invented, and the tax and ERP records were loaded for the demo. Some waiting times are shortened. The interface is in Spanish.

## Why Folio

A supplier invoice lives in three places: the PDF that arrives, the tax authority's records and the ERP where someone types it in. When they disagree, the difference tends to surface late, and finding it means comparing spreadsheets line by line.

Folio puts the three side by side and answers what accounting needs to know: **what is missing, what is wrong, and why?**

## Features

- **From PDF to data.** Drop several invoices at once. Folio identifies the supplier from the tax QR code and extracts the amounts.
- **Checked before anyone approves.** Number, date, total and authorization code are compared with the QR code and the tax records.
- **Reconciliation in one click.** Tax records and ERP purchases are matched invoice by invoice, and the differences are sorted by priority.
- **The cause, not just the gap.** "The VAT amount was entered as the perception" is more useful than "the total is off by $60,657.51".
- **New suppliers with AI.** For a supplier with its own format, AI proposes a reader from sample PDFs. This part is not in the video.
- **Ready for the ERP.** Approved invoices become a batch and an Excel file to import.

| Invoice next to its original | Reconciliation |
|:---:|:---:|
| ![Extracted data next to the original PDF](images/invoice.jpg) | ![Differences sorted by priority](images/reconciliation.jpg) |
| **The error and its cause** | **Batch for the ERP** |
| ![A difference explained](images/difference.jpg) | ![Batch of approved invoices](images/batch.jpg) |

## How it works

1. **Receive.** Invoices arrive as PDF uploads or by email.
2. **Read.** The worker decodes the QR code and extracts the amounts.
3. **Check.** Each invoice is compared with the tax records. A person approves it.
4. **Reconcile.** Tax records, ERP and Folio are matched, and each difference gets a type, a priority and an explanation.
5. **Load.** Approved invoices are exported as a batch. Folio then confirms in the ERP that they are really there.

## Architecture

```mermaid
flowchart LR
  U["Browser<br/>React"] --> A["API<br/>Node.js + Express"]
  A --> D[("PostgreSQL<br/>data · job queue")]
  W["Worker<br/>Python"] --> D
  E["ERP"] -- read only --> A
  T["Tax records"] --> W
```

The API owns the business rules, permissions, auditing and database schema. The worker reads documents. They only talk through the database.

## Engineering decisions

| Decision | Why |
|---|---|
| **AI writes the reader, not the reading** | AI is used once per supplier, to propose a template. From then on, every invoice is read by deterministic code: same PDF, same result, no cost per document. |
| **The math decides** | A proposed template is accepted only if net + VAT + exempt + perceptions equals the total in every sample, with at least three samples. If it does not add up, the diagnosis goes back to the AI to be corrected. |
| **Reconciliation is a pure function** | No database and no clock inside, and amounts are compared in cents. The same input always gives the same result, so it can be tested against reference cases. |
| **Folio never writes to the ERP** | It reads with a read-only user and hands over a file. The accounting system stays under the control of its team. |
| **The job queue lives in PostgreSQL** | `FOR UPDATE SKIP LOCKED` on a plain table that both Node.js and Python understand, with retries and history, and no extra service to run. |

## Author

Designed and built by **Jesús Verdini**, Technical Product Manager and Product Engineer. See also [Talento](https://github.com/pipo508/talento-showcase), an AI recruiting platform.

[GitHub profile](https://github.com/pipo508)

<sub>© 2026. All rights reserved. No license is granted to copy or reuse the contents of this repository. Folio is not affiliated with ARCA.</sub>
