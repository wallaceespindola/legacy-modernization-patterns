# Glossary: legacy-modernization-patterns

Acronyms and abbreviations used across this project's documentation (README, articles, slides, templates, diagrams).
COBOL reserved words (COMPUTE, ROUNDED, REDEFINES...), copybook field names (ACCT-*) and diagram node IDs are not listed.

| Acronym | Meaning | Area |
|---|---|---|
| **ACL** | Anti-Corruption Layer: translation layer that keeps the legacy model from leaking into the new domain model (DDD pattern). | Architecture |
| **ACM** | Association for Computing Machinery. | General |
| **ACT/365** | Actual/365 day-count convention: real days elapsed over a 365-day year (contrast with 30/360). | Banking |
| **ADR** | Architecture Decision Record. | Architecture |
| **AI** | Artificial Intelligence. | AI |
| **API** | Application Programming Interface. | Integration |
| **AWS** | Amazon Web Services. | Cloud |
| **BCBS** | Basel Committee on Banking Supervision (BCBS 239: principles for risk data aggregation and reporting). | Banking |
| **BCBS 239** | Basel Committee on Banking Supervision standard 239: principles for risk data aggregation and risk reporting (data lineage). | Regulation |
| **CDC** | Change Data Capture: streaming row-level changes out of a database's log. | Data |
| **CI** | Continuous Integration. | DevOps |
| **CICS** | Customer Information Control System: IBM's mainframe transaction processing monitor. | Mainframe |
| **COBOL** | COmmon Business-Oriented Language. | Mainframe |
| **COMP-3** | COBOL COMPUTATIONAL-3 usage: packed decimal (two digits per byte, sign in the last nibble). | Mainframe |
| **CQRS** | Command Query Responsibility Segregation: separate write and read models. | Architecture |
| **CTO** | Chief Technology Officer. | Business |
| **DB** | Database. | Data |
| **DDD** | Domain-Driven Design. | Architecture |
| **DECIMAL128** | java.math.MathContext.DECIMAL128: IEEE 754R Decimal128 precision (34 digits, HALF_EVEN). | Java |
| **DLQ** | Dead-Letter Queue: holds messages that failed processing, for later reprocessing. | Integration |
| **DORA** | Digital Operational Resilience Act: EU Regulation 2022/2554 on ICT risk for financial entities. | Regulation |
| **DR** | Disaster Recovery. | Operations |
| **DSS** | Data Security Standard (see PCI DSS). | Regulation |
| **DTO** | Data Transfer Object. | Java |
| **EBCDIC** | Extended Binary Coded Decimal Interchange Code: IBM mainframe character encoding (e.g. code page IBM037). | Mainframe |
| **EDA** | Event-Driven Architecture. | Architecture |
| **EU** | European Union. | Regulation |
| **GDPR** | General Data Protection Regulation (EU 2016/679). | Regulation |
| **GFM** | GitHub Flavored Markdown. | Tooling |
| **GIF** | Graphics Interchange Format. | Format |
| **HTML** | HyperText Markup Language. | Format |
| **HTTP** | HyperText Transfer Protocol. | Integration |
| **IBM** | International Business Machines. | Vendor |
| **ICT** | Information and Communication Technology (DORA's term for IT systems and third-party providers). | Regulation |
| **ID** | Identifier. | General |
| **IMS** | Information Management System: IBM hierarchical database and transaction manager. | Mainframe |
| **IP** | Intellectual Property. | Business |
| **JAVAPRO** | Name of the Java magazine (written in capitals), not an acronym. | General |
| **JCL** | Job Control Language: describes and runs mainframe batch jobs. | Mainframe |
| **JDBC** | Java Database Connectivity. | Java |
| **JDK** | Java Development Kit. | Java |
| **JMS** | Java Message Service (Jakarta Messaging). | Java |
| **JOBOL** | Slang for "Java written like COBOL": line-by-line translation that keeps COBOL structure. | Modernization |
| **JPEG** | Joint Photographic Experts Group image format. | Format |
| **JPG** | JPEG image file extension (Joint Photographic Experts Group). | General |
| **JSON** | JavaScript Object Notation. | Format |
| **KB** | Kilobyte. | General |
| **KB / MB / TB** | Kilobyte / Megabyte / Terabyte. | General |
| **KYC** | Know Your Customer: customer identity verification obligations. | Banking |
| **MB** | Megabyte. | General |
| **MIPS** | Millions of Instructions Per Second: mainframe capacity unit, often the basis of software licensing cost. | Mainframe |
| **MQ** | Message Queue; usually IBM MQ in mainframe estates. | Integration |
| **MSU** | Millions of Service Units: IBM's z/OS capacity unit used for software pricing. | Mainframe |
| **OK** | Success status; in the examples the legacy response code `"00"` (record found). | General |
| **PCI** | Payment Card Industry (PCI DSS: the card data security standard). | Banking |
| **PCI DSS** | Payment Card Industry Data Security Standard. | Regulation |
| **PDF** | Portable Document Format. | Format |
| **PIC** | COBOL PICTURE clause: declares a field's type, length, decimals and sign (e.g. PIC S9(11)V99). | Mainframe |
| **PNG** | Portable Network Graphics. | Format |
| **PPTX** | PowerPoint Open XML presentation file. | Format |
| **R/A** | Responsible/Accountable (combined RACI cell). | Governance |
| **REST** | REpresentational State Transfer. | Integration |
| **SE** | Java Standard Edition. | Java |
| **SIGMOD** | ACM Special Interest Group on Management of Data (conference where Sagas were published, 1987). | General |
| **SLO** | Service Level Objective. | Operations |
| **SMF** | System Management Facilities: z/OS records of resource usage, used for capacity and cost analysis. | Mainframe |
| **SVG** | Scalable Vector Graphics. | Format |
| **TL;DR** | Too Long; Didn't Read: summary. | General |
| **UI** | User Interface. | General |
| **UTF-8** | Unicode Transformation Format, 8-bit. | Data |
| **UX** | User Experience. | General |
| **VSAM** | Virtual Storage Access Method: IBM mainframe file/record storage (KSDS, ESDS, RRDS). | Mainframe |
| **WEBP** | WebP image format (Google). | Format |
| **z/OS** | IBM's 64-bit mainframe operating system (z/OS Connect exposes mainframe programs as REST APIs). | Mainframe |

---

Author: Wallace Espindola, Solution Architect, [LinkedIn](https://www.linkedin.com/in/wallaceespindola/), [GitHub](https://github.com/wallaceespindola/)
