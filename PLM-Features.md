## Background

webERP, like most ERP software, is more concerned with accurate financials than product development lifecycle processes generally called [PLM (Product Lifecycle Management)](https://en.wikipedia.org/wiki/Product_lifecycle). PLM is the combination of processes used by an organisation to manage changes to an item from creation to termination ("cradle to grave") that effect _exactly_ what to build, _exactly_ what must be purchased from a supplier, _exactly_ how to assemble the components and _exactly_ how the finished product is tested or validated, etc. PLM is especially important to businesses that sell and/or manufacture product within a regulated industry to have a traceible supply chain and manufacturing process.

Dedicated PLM software has existed for many years. Many suppliers of engineering CAD / CAM design software (e.g. Autodesk, SolidWorks, Onshape, Altium, etc.) either extend their CAD/CAM design software with PLM features or can be integrated with seperate PLM software, often provided by a sibling or parent company or a third-party. Within a higher-level business system, PLM software may also include [QMS (Quality Management System)](https://en.wikipedia.org/wiki/Quality_management_system) software features, particulary for specialized industries such as medical devices (e.g. Greenlight Guru), or integrated with seperate QSM software from the PLM software provider or a third-party. 

Some examples of recent web-based PLM software:

* [Duro](https://duro.com) - a proprietary cloud MVP released in 2018 and recently purchased by Altium to augment its' electronics industry CAE software.
* [Dokuly](https://github.com/Dokuly-PLM/dokuly) - initially a proprietary cloud MVP that pivoted to open source in 2025 after exhausting funding .
* [PartsBox](https://partsbox.com/) - proprietary cloud software specifically for electronics industry design and manufacturing.

A QMS controls and managing quality documents, such as standards, procedures and work instrustions, and quality records, which demonstrate compliance with a standard, procedure or work instruction (e.g. drawings, meeting minutes, test results, OEM datasheets and compliance statements). Stand-alone QMS software exists but generally is suited for large organisations. Small organizations often reply on ad hoc strategies such as controlled network directories and general-purpose content management systems (e.g. Nextcloud, Sharepoint, Jira/Trelo and Wiki software. 

ERP software is insufficient for PLM or QSM, PLM and QSM software alone are insufficient for general business operations, and QSM software is insufficient or inadequate for PLM and vice versa. A successful design and manufacturing organization relies on the three pillars of ERP, PLM and QSM together.

_A final general business process is issue management. A large variety of issue management software is available. Large organizations tend to use custom or highly configurable commercial systems while small organizations tend towards either ad hoc software such as spreadsheets or adapting issue management software originally intended for software development projects (the first issue tracking software to become readily available). Preferably the issue management software is integrated with ERP and PLM software, making it simple to navigate from issue to item and then to the item quality records, vice versa and combinations thereof._

### Product Lifecycle

The simplest "product lifecycle" for an item has three states:

- **Unreleased**: the item is identified in the system with at least some information about it. At minimum, the item name and whether it represents something that is bought, manufactured or a service. However, if bought, then perhaps also supply chain specifications for COTS parts, or fabrication specifications for custom parts. If made, then perhaps also a BOM. A general rule for an unreleased part is not to purchase, manufacture, sell or otherwise transact unless the user knows better.

- **Released**: there are no restrictions on the item and it can be freely purchased, manufactured or sold (or any part of the process thereof).

- **Obsolete**: Per _[The Manual](https://weberp.org/Documentation.html)_, "the item is no longer used" (meaning an item  which cannot be purchased, produced or sold for any reason but maintained for historical data consistency).

These three states are proven by the success of [Parts&Vendors](https://web.archive.org/web/20220330014132/http://www.trilogydesign.com/), the defacto Windows desktop and group PLM software for small businesses reigning almost 20 years from the mid-1990's to the late '20-teens (I admit I am biased having used Parts&Vendors almost daily since 2006 and will continue to use it until I can replace it with webERP). 

> Fwiw (and as an outsider), Parts&Vendors eventually failed by not progressing from a Windows workgroup to true shared access with an SQL database, allowing "Agile" to emerge as the leading PLM software for medium sized businesses (Agile would later be acquired by Oracle for selling to BIG enterprise and become unavailable to SMEs).

**However**, a business may desire to extend the number of lifecycle states or use the states already in use by their business, and allow only certain transistions between states according to desired or established business processes.
 
Different types of companies may have different lifecycle states:

- a software development company releasing software
- a holding company may have no life cycle
- a rental company
- a company dealing with physical items

E.g. 1. A business may wish to add a "Superceded" state for identifing an item _in the process of being obsoleted_ - it has been superceded by another item but current stock is favored while it lasts (after which item state will be changed to Obsolete).

E.g. 2. A buiness may wish to use existing lifecycle states for finished products:

- Setup
- Test
- Stable
- No more production
- Discounted
- Recycle
- Obsolete

and different states for "Components" (items only used as part of an assembly but not sellable as an independent item).

> sidebar - webERP includes QA features to record that a specific lot or serial number of an item met some specification (e.g. an incoming or outgoing QA procedure) and can generate a certification report attesting to it.


## Synopsis

### Use Cases

TODO describe specific use cases for users and for high-level guidance to developers.

### User Interface

TODO summarize features and provide mockup of proposed UI.

## Database Changes

TODO summarize expected database schema changes.

**1. Increase size of stockmaster.stockid from 20 char to 64 char**

The stockid field is small compared to competition and user expectations.

The stockid field is used both in both explicit child foreign key constraints, explicit grandchild foreign key constraints as well as informal foreign key constraints and possibly also stored as a value (and not used in a constraint, either explicit or implicit).

Identifying all possible columns that must be re-sized is complex and discussed further here: [[Increasing stockid Size|PLM Features/Increasing stockid size]]

* Parts&Vendors allows 50 char
* @pakricard OpenCart store allows 64 char

Discussion: https://github.com/timschofield/webERP/discussions/812

**2. Increase size of stockmaster.description from 50 char to 255 char**

The description field is small compared to competition and user expectations.

* Parts&Vendors allows 255 char
* @pakricard OpenCart store allows 255 char 

Discussion: https://github.com/timschofield/webERP/discussions/812

**3. Add stockmaster.notes column**

The Notes column is to store ad hoc notes about a stock item.
* resolves issue 592 "Schema is missing an Item "Notes" field" https://github.com/timschofield/webERP/issues/592
* Parts&Vendors allows "approximately 60K" char

The MariaDB "text" column type allows 65K one-byte characters or less if multi-byte. However, Z_ImportStocks.php limits the total char per row in a CSV to only 4KB (TODO confirm)

Discussion:
* https://github.com/timschofield/webERP/issues/592#issuecomment-3770372715
* https://github.com/timschofield/webERP/discussions/812#discussioncomment-15543024

**4. Add stockrefs table to store links to documents or websites related to stock items (many to many)**

Table stores references to documents (filename and filesystem path) or website URLs related to a stock item for future reference (e.g. drawings, datasheets, product web page, etc.).

TODO confirm number of characters supported by Parts&Vendors.

Fyi, a planned future feature is to support using a seperate DMS (e.g. [SeedDMS](https://www.seeddms.org)) for when formal document change control and traceability is required.

**5. Add vendor "line card" table**

Table stores relationships between a vendor and the OEMs (original manufactures) whose product(s) are sold by the vendor.

**6, 7. Add manufacturer and manufacturer part number tables**

The manufacturer and manufacturer part number tables store original manufacturers and part numbers for control and reference. Purchases for a stock item are made to a vendor using a vendor part number but if needed an associated OEM manufacturer and manufacturer part number can be specified.

A vendor may be a manufacturer but a manufacturer is not a vendor and a manufacturer cannot be purchased from. If a manufacturer only sells direct, only a vendor must be created. However, if a manufacturer both sells direct and through a distributor, both a vendor AND a manufacturer will need to be created with a mapping from vendor/vendor-partnumber to manufacturer/manufacturer-partnumber.

Often an item is satisfied by a particular manufacturer and manufacture part number and the vendor the item is purchased from is determined based on price, availability or some other criteria (e.g. a strategic purchasing agreement).

A "manufacturers" table already exists for storing "brands" (used for sales reporting IIUC), which must first be renamed (to e.g. "brands") and all references in code revised accordingly. Identifying code references is complex and discussed further here: [[Renaming existing manufacturers table|PLM Features/Rename manufacturers table]]

Also see:
- Issue: Use "brand" in place of "manufacturer" https://github.com/timschofield/webERP/issues/678
- Discussion: What is purpose of Manufacturers and Brand Management? https://github.com/timschofield/webERP/discussions/668

**8. Add lifecycle table and lifecycle state in stockmaster table**

The lifecycle table stores an arbitrary set of lifecycle states and allowable state transitions.

## New and/or Modified Scripts

TODO list scripts and their salient features in sufficent detail for coding to.

### LifecycleState.php

Manage lifecycle states and allowed transitions.


## Related Discussions

Related webERP discussions:

- Support "lite but rigorous" PLM in webERP (aka PLM-Lite) [#813](https://github.com/timschofield/webERP/discussions/813)

- Propose increase size of stockmaster StockID and Description [#812](https://github.com/timschofield/webERP/discussions/812)

- Z_ImportPartCodes.php fails [#741](https://github.com/timschofield/webERP/issues/741)

- Schema is missing an Item "Notes" field [#592](https://github.com/timschofield/webERP/issues/592)

- How to Import BOMs https://github.com/timschofield/webERP/discussions/591

- What is purpose of Manufacturers and Brand Management? https://github.com/timschofield/webERP/discussions/668

- BOM item quantity needs more decimal places for accuracy [#702](https://github.com/timschofield/webERP/issues/702)

- Sales Orden Items with CSV with obsolete items error https://github.com/timschofield/webERP/discussions/808#discussioncomment-15470985

- Work Orders for Controlled item [#744](https://github.com/timschofield/webERP/discussions/744) (more within the jurisdiction of operations than Engineering/PLM but still included as indirectly related).