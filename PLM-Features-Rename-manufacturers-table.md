A "manufacturers" table already exists for storing "brands" (used for sales reporting IIUC) and must be renamed in order to create a true manufacturers table.

Also see:
- (issue) Use "brand" in place of "manufacturer" https://github.com/timschofield/webERP/issues/678
- (discussion) What is purpose of Manufacturers and Brand Management? https://github.com/timschofield/webERP/discussions/668

## 1. Change name table to "brands" and update column names and indexes.

<img width="885" height="593" alt="image" src="https://github.com/user-attachments/assets/2a6add57-a893-4212-9c85-4e03db891ef4" />

## 2. Change script name from "Manufacturers.php" to "Brands.php"

``% git mv Manufacturers.php Brands.php``

## 3. Update code table and column references

To update code references
- search for each of the old column names
- replace the old column name with with the new name
- find and replace the old table name for the commit with the new table name

<img width="786" height="249" alt="image" src="https://github.com/user-attachments/assets/35d45e92-4a87-4aeb-8be1-44a13927a710" />

Also no foreign key constraints or internal relationships exist.

<img width="1333" height="487" alt="image" src="https://github.com/user-attachments/assets/ab8ca2b3-576b-441a-8257-6e71ae6adf9f" />

## 3.1. manufacturers_id

<img width="1126" height="469" alt="image" src="https://github.com/user-attachments/assets/dc0b8f3e-0ead-4ab4-ab93-e8c3291b29b8" />

## 3.2. manufacturers_name

<img width="1126" height="469" alt="image" src="https://github.com/user-attachments/assets/63d8a954-9070-4046-af68-d95549b13126" />

## 3.3 manufacturers_url

<img width="1126" height="469" alt="image" src="https://github.com/user-attachments/assets/208842b9-841a-41dc-94ac-f77f53dd2dbc" />

## 3.4. manufacturers_image

<img width="1126" height="469" alt="image" src="https://github.com/user-attachments/assets/59205fb6-50b1-4352-8e08-8b877124eb2b" />

