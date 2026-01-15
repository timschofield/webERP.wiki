## Background

webERP, like most "ERP" software is more concerned with accurate financials than the product development and lifecycle process aka [PLM (Product Lifecycle Management)](https://en.wikipedia.org/wiki/Product_lifecycle). PLM is the process used by a business to manage changes to an item from creation to termination (from "cradle to grave"). Changes affect what _exactly_ to build and how, what _exactly_ is counted as stock, what _exactly_ is being ordered from a supplier, etc. The "PLM to ERP" relationship is especially critical for businesses that sell and/or manufacture controlled product for a regulated industry, but the concept is valid in any situation where traceability has value.

Dedicated PLM software has existed for some time and many suppliers of engineering design software (think Autodesk, SolidWorks, Onshape, etc.) either have built-in PLM features or integrate with third-party software (often later acquiring the third-party software). More recently a number of PLM web apps have appeared - examples including ["Duro"](https://duro.com) - proprietary software first available in 2018 as an MVP and recently purchased by Altium (some may be familiar with Altium's PCB design software and Octaparts parts supply chain portal), ["Dokuly"](https://github.com/Dokuly-PLM/dokuly) - proprietary software that pivoted to open source after exhausting funding in 2025, and ["PartsBox"](https://partsbox.com/) - proprietary software started specifically for electronics parts design and manufacturing.

Generally, PLM software by itself is insufficient to manage general business operations because it is missing financials and ERP software by itself is insufficient to manage product lifecycle for businesses requiring rigor because it allows ambuiguity. Either the ERP must support PLM or be integrated with seperate PLM software - which makes the resulting system even more complex and costly!

No popular open source ERP web software (that I am aware of) supports rigorous PLM and webERP can fill that gap.

### Product Lifecycle

The simplest "product lifecycle" for an item has three states:

- **Unreleased**: the item is identified in the system with at least some information about it. At minimum, the item name and whether it represents something that is bought, manufactured or a service. However, if bought, then perhaps also supply chain specifications for COTS parts, or fabrication specifications for custom parts. If made, then perhaps also a BOM. A general rule for an unreleased part is not to purchase, manufacture, sell or otherwise transact unless the user knows better.

- **Released**: there are no restrictions on the item and it can be freely purchased, manufactured or sold (or any part of the process thereof).

- **Obsolete**: Per _[The Manual](https://weberp.org/Documentation.html)_, "the item is no longer used" (meaning an item  which cannot be purchased, produced or sold for any reason but maintained for historical data consistency).

These three states are proven by the success of [Parts&Vendors](https://web.archive.org/web/20220330014132/http://www.trilogydesign.com/), the defacto Windows desktop and group PLM software for small businesses reigning almost 20 years from the mid-1990's to the late '20-teens (I admit I am biased having used Parts&Vendors almost daily since 2006 and will continue to use it until I can replace it with webERP). 

> Fwiw (and as an outsider), Parts&Vendors failed due to not progressing from a Windows workgroup to a true shared access system with an SQL database and allowed "Agile" to emerge as the leading PLM software for medium sized businesses (Agile would later be acquired by Oracle for selling to BIG enterprise and become unavailable to SMEs).

However, a business may wish to extend the number of states or use states already used in their business, or allow only certain state transitions. Supporting an adhoc list of lifecycle states and allowed transitions supports any arbitrary change management system - for example the "ECO" (Engineering Change Order) process used by many businesses but each slightly different.
 
Further, different types companies may have different lifecycles, such as:

- a software company releasing software
- a holding company may have no life cycle (although some may argue not recommended)
- a rental company
- a company dealing with physical items

E.g. 1. A business may wish to add a "Superceded" state for identifing an item _in the process of being obsoleted_ - it has been superceded by another item but current stock is favored while it lasts (after which item state will be changed to Obsolete).

E.g. 2. A buiness may wish to use its' existing item states for finished products:

- Setup
- Test
- Stable
- No more production
- Discounted
- Recycle
- Obsolete

and use different states for "Components" (items only used as part of an assembly but not sellable as an independent item).

> sidebar - webERP includes QA features to record that a specific lot or serial number of an item met some specification (e.g. an incoming or outgoing QA procedure) and can generate a certification report attesting to it.


## Synopsis

TODO summarize feature and provide images with proposed UI (e.g. screenshot mockups).

### Supported Use Cases

TODO describe specific use cases for users and for high-level guidance to developers.


## Database Changes

TODO summarize expected database schema changes.


## New and/or Modified Scripts

TODO list scripts and their salient features in sufficent detail for coding to.

### LifecycleState.php

Manage lifecycle states and allowed transitions.


## Related Discussions

Related webERP discussions:

- PLM-Lite https://github.com/timschofield/webERP/discussions/813

- Propose increase size of stockmaster StockID and Description https://github.com/timschofield/webERP/discussions/812

- Z_ImportPartCodes.php fails https://github.com/timschofield/webERP/issues/741

- Schema is missing an Item "Notes" field https://github.com/timschofield/webERP/issues/592

- How to Import BOMs https://github.com/timschofield/webERP/discussions/591

- What is purpose of Manufacturers and Brand Management? https://github.com/timschofield/webERP/discussions/668

- BOM item quantity needs more decimal places for accuracy https://github.com/timschofield/webERP/issues/702

- Sales Orden Items with CSV with obsolete items error https://github.com/timschofield/webERP/discussions/808
(specifically comment https://github.com/timschofield/webERP/discussions/808#discussioncomment-15470985)
