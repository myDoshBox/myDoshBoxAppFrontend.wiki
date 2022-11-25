# List of Tables

## a. Keys
- Primary Key - PK
- Foreign Key - FK
- Unique - UQ
- Not Null - NN

## b. Table Details

1. ### user_categories_table
    * user_category_id - INT(11, PK), NN, UQ - (1, 2, 3, 4, 5)
    * user_categories - VARCHAR(60), NN, UQ - (Admin, Customer Care, Neutrals, Organization, Individual User)

2. ### individual_users_table
    * individual_user_id - INT(11, PK), NN, UQ
    * user_category_id - INT(11, FK), NN
    * first_name - VARCHAR(70)
    * middle_name - VARCHAR(70)
    * last_name - VARCHAR(70)
    * user_email - VARCHAR(60), NN, UQ
    * user_password - VARCHAR(20), NN
    * user_name - VARCHAR(45), UQ
    * user_phone_num - VARCHAR(20), UQ
    * date_joined - TIMESTAMP

3. ### organization_users_table
    * organization_user_id - INT(11, FK), NN, UQ
    * user_category_id - INT(11, FK), NN
    * organization_name - VARCHAR(70), NN
    * organization_email - VARCHAR(50), NN, UQ
    * organization_password - VARCHAR(20), NN
    * organization_phone_num - VARCHAR(20), UQ
    * date_joined - TIMESTAMP

4. ### address_table
    * address_id - INT(11, PK), UQ
    * individual_user_id - INT(FK), NN
    * organization_user_id - INT(FK), NN
    * street_num - VARCHAR(5)
    * street_name - VARCHAR(70), NN
    * city - VARCHAR(70), NN
    * state - VARCHAR(70), NN
    * zip_code - VARCHAR(10), NN

5. ### product_categories_table
    * product_category_id - INT(11, PK), UQ
    * product_category - VARCHAR(70), UQ

6. ### product_table
    * product_id - INT(11, PK), UQ
    * product_category_id - INT(FK), NN
    * individual_user_id - INT(FK), NN
    * organization_user_id - INT(FK), NN
    * product_name - VARCHAR(70), NN
    * product_description - VARCHAR(200), NN
    * product_img - BLOB, NN
    * product_quantity - FLOAT, NN
    * product_price - DECIMAL, NN
    * date_added - TIMESTAMP, NN


7. ### service_categories_table
    * service_category_id - INT(11, PK), UQ
    * service_category - VARCHAR(70), NN

8. ### service_table
    * service_id - INT(11, PK), UQ
    * service_category_id - INT(FK), NN
    * individual_user_id - INT(FK), NN
    * organization_user_id - INT(FK), NN
    * service_name - VARCHAR(70), NN
    * service_description - VARCHAR(200), NN
    * service_img - BLOB
    * service_timeline_from - DATE, NN
    * service_timeline_to - DATE, NN
    * service_price - DECIMAL
    * date_added - TIMESTAMP

9. ### transaction_categories_table
    * transaction_category_id - INT(11, PK), UQ
    * transaction_category - VARCHAR(70), NN

10. ### transaction_table
    * service_id - INT(11, PK), UQ
    * service_category_id - INT(FK), NN
    * individual_user_id - INT(FK), NN
    * organization_user_id - INT(FK), NN
    * service_name - VARCHAR(70), NN
    * service_description - VARCHAR(200), NN
    * service_img - BLOB
    * service_timeline_from - DATE, NN
    * service_timeline_to - DATE, NN
    * service_price - DECIMAL
    * date_added - TIMESTAMP

11. ### dispute_table
12. ### dispute_category_table
13. ### resolution_table
14. ### resolution_status_table
15. ### contest_table
16. ### contest_categories_table
17. ### chat_table
