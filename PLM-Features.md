## Background

webERP, like most "ERP" software is more concerned with accurate financials than the product development and lifecycle process aka [PLM (Product Lifecycle Management)](https://en.wikipedia.org/wiki/Product_lifecycle). PLM is the process used by a business to manage changes to an item from creation to termination (from "cradle to grave"). Changes affect what _exactly_ to build and how, what _exactly_ is counted as stock, what _exactly_ is being ordered from a supplier, etc. The "PLM to ERP" relationship is especially critical for businesses that sell and/or manufacture controlled product for a regulated industry, but the concept is valid in any situation where traceability has value.

Dedicated PLM software has existed for some time to run locally and a number of PLM web apps have appeared recently. Examples include ["Duro"](https://duro.com) - proprietary software first available in 2018 as an MVP and recently purchased by Altium (some may be familiar with Altium's PCB design software and Octaparts parts supply chain portal), ["Dokuly"](https://github.com/Dokuly-PLM/dokuly) - proprietary softwawre that pivoted to open source after exhausting funding in 2025, and ["PartsBox"](https://partsbox.com/) - proprietary software started specifically for electronics parts design and manufacturing. None however are capable of being used on their own for general manufacturing and sales business operations.

ERP software supports PLM to a degree, but generally allows ambuiguity and insufficient for a business that requires rigor (such as a business manufacturing and selling product in a regulated industry).

No popular open source ERP web software (that I am aware of) also can be used for minimal rigorous PLM. webERP can be the solution.

### Product Lifecycle

The simplest "product lifecycle" has three states:

- **Unreleased**: the item is identified in the system with at least some information about it. At minimum, the item name and whether it represents something that is bought, manufactured or a service. However, if bought, then perhaps also supply chain specifications for COTS parts, or fabrication specifications for custom parts. If made, then perhaps also a BOM. A general rule for an unreleased part is not to purchase, manufacture, sell or otherwise transact unless the user knows better.

- **Released**: there are no restrictions on the item and it can be freely purchased, manufactured or sold (or any part of the process thereof).

- **Obsolete**: Per _[The Manual](https://weberp.org/Documentation.html)_, "the item is no longer used" (meaning an item that is not purchased, produced or sold for for any reason and kept in webERP for historical data consistency).

This is evidenced by the success of [Parts&Vendors](https://web.archive.org/web/20220330014132/http://www.trilogydesign.com/), the defacto Windows desktop and group PLM software for small businesses reigning almost 20 years from the mid-1990's to the late '20-teens (I admit I am biased having used Parts&Vendors almost daily since 2006 and will continue to use it until I can replace it with webERP). 

> Fwiw (and as an outsider), Parts&Vendors failed due to product stagnation and not progressing beyond the Windows workgroup to a true shared access system with an SQL database. This allowed Agile to emerge as the leader for medium sized businesses (later acquired by Oracle for BIG enterprise and made unavailable to SMEs). 

However, a business may wish to extend the number of states or use states already used in their business, or allow only certain state transitions. Supporting an adhoc list of lifecycle states and allowed transitions supports any arbitrary change management system - for example the "ECO" (Engineering Change Order) process used by many businesses but each slightly different.
 
Further, different types companies may have different lifecycles, such as:

- a software company releasing software
- a holding company may have no life cycle (although some may argue not recommended)
- a rental company
- a company dealing with physical items

E.g. 1. A business may add a "Superceded" state to use for identifing an item _in the process of being obsoleted_;the item has been superceded but current stock is favored while it lasts (after which the item state will be changed to Obsolete).

E.g. 2. A buiness may want to use its' existing states for finished products:

- Setup
- Test
- Stable
- No more production
- Discounted
- Recycle
- Obsolete

and they may have different states for "Components" (stockid's only used in BOM's but not sellable as independent items).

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
