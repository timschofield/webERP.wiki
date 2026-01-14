**This page will be updated a lot for a while, for now, please refrain from making changes.**_

webERP, like most ERP systems, is largely unconcerned with product life-cycle, from inception to termination (or from "cradle to grave" as it were).

At it simplest, a "product lifecycle" has three states:

- **Unreleased**: the item is identified in the system with at least some information about it. At minimum, the item name and whether it represents something that is bought, manufactured or a service. However, if bought, then perhaps also supply chain specifications for COTS parts, or fabrication specifications for custom parts. If made, then perhaps also a BOM. A general rule for an unreleased part is not to purchase, manufacture, sell or otherwise transact unless the user knows better.

- **Released**: there are no restrictions on the item and it can be freely purchased, manufactured or sold (or any part of the process thereof).

- **Obsolete**: Per _[The Manual](https://weberp.org/Documentation.html)_, "the item is no longer used" (per or more specifially as "TODO_INSERT_SUMMARY HERE" as agreed to by the development team.

This is the mimimum number of states requuired for PLM (Product Lifecycle Management), as evidenced by [Parts&Vendors](https://web.archive.org/web/20220330014132/http://www.trilogydesign.com/), the defacto Windows desktop and group PLM software for small businesses that reigned almost 20 years from the mid-1990's to the late 20-teens (I admit I am biased having used Parts&Vendors almost daily since 2006 and will continue to use it until I can replace it with webERP). 

However, a business may wish to add intermediary or sub-states to meet the needs of their particular product and business processes.

Also, different companies may require different lifecycle states, such as:
- a software company releasing software
- a holding company may have no life cycle (although some may argue not recommended)
- a rental company
- a company dealing with physical items

E.g. 1. Add a "Superceded" state to identify stock _in the process of_ being obsoleted in favor of another part but current stock is preferred while it lasts.

E.g. 2. Add an arbitrary list of lifecycle states currently used by a business and potentially specifying allowed transitions. This ability supports a change management process. You may be familiar with the "ECO" (Engineering Change Order) process, which is the change management process used by many businesses.

E.g. for finished products:

- Setup
- Test
- Stable
- No more production
- Discounted
- Recycle
- Obsolete

with "Components" (stockid's only used in BOM's but not sellable as independent items) having different states.


> sidebar - webERP includes QA features to record that a specific lot or serial number of an item met some specification (e.g. an incoming or outgoing QA procedure) and can generate a certification report attesting to it.

> Fwiw, as an outsider, Parts&Vendors failed due to product stagnation and not progressing beyund a Windows workgroup to true shared access and SQL database. This allowed Agile to emerge as the leader for medium sized businesses (later acquired by Oracle for BIG enterprise and unavailable to SMEs). More recently there have more than a few commercial software-as-a-service PLM web apps. E.g. "Duro", a startup with an MVP in 2018 that was recently purchased by Altium (which some may know of from Altium Designer PCB design software and the Octaparts parts supply chain portal), a startup called [Dokuly](https://github.com/Dokuly-PLM/dokuly) that exhaused funding and re-branded as an open source project.  

## Related discussions
