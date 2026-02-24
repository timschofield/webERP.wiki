A "manufacturers" table already exists for storing "brands" (used for sales reporting IIUC) and must be renamed in order to create a true manufacturers table.

1. Change name of "manufacturers" table to "brands"
2. Change script name from "Manufacturers.php" to "BrandManagement.php"
3. Update all references in code accordingly 

Also see:
- (issue) Use "brand" in place of "manufacturer" https://github.com/timschofield/webERP/issues/678
- (discussion) What is purpose of Manufacturers and Brand Management? https://github.com/timschofield/webERP/discussions/668
  (proposed revised script and table names https://github.com/timschofield/webERP/discussions/668#discussioncomment-15807710)

To find all code references, search for each of the column names in the current "manufacturers" table.

<img width="786" height="249" alt="image" src="https://github.com/user-attachments/assets/35d45e92-4a87-4aeb-8be1-44a13927a710" />

Also there are currently no foreign key constraints or internal relationships.

<img width="1333" height="487" alt="image" src="https://github.com/user-attachments/assets/ab8ca2b3-576b-441a-8257-6e71ae6adf9f" />

## 1. manufacturers_id

<img width="1126" height="469" alt="image" src="https://github.com/user-attachments/assets/dc0b8f3e-0ead-4ab4-ab93-e8c3291b29b8" />

## 2. manufacturers_name

<img width="1126" height="469" alt="image" src="https://github.com/user-attachments/assets/63d8a954-9070-4046-af68-d95549b13126" />

## 3. manufacturers_url

<img width="1126" height="469" alt="image" src="https://github.com/user-attachments/assets/208842b9-841a-41dc-94ac-f77f53dd2dbc" />

## 4. manufacturers_image

<img width="1126" height="469" alt="image" src="https://github.com/user-attachments/assets/59205fb6-50b1-4352-8e08-8b877124eb2b" />

