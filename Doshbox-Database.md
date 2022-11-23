# List of Tables
Primary Key - pk
Foreign Key - fk

1. ### user_categories_table
    * user_category_id - INT(pk) - (1, 2, 3, 4, 5)
    * user_categories - VARCHAR(60) - (Admin, Customer Care, Neutrals, Organization, Individual User)

2. ### individual_users_table
    * individual_user_id - INT(pk)
    * user_category_id - INT(fk)
    * first_name - VARCHAR(70)
    * middle_name - VARCHAR(70)
    * last_name - VARCHAR(70)
    * user_email - VARCHAR(60)
    * user_password - VARCHAR(20)
    * user_name - VARCHAR(45)
    * user_phone_num - VARCHAR(20)
    * date_joined - TIMESTAMP

3. ### organization_users_table
    * organization_user_id - INT(pk)
    * organization_name - VARCHAR(70)
    * organization_email - VARCHAR(50)
    * organization_password - VARCHAR(20)
    * organization_phone_num - VARCHAR(20)
    * date_joined - TIMESTAMP

4. ### address_table
    * address_id - INT(pk)
    * individual_user_id - INT(fk)
    * organization_user_id - INT(fk)
    * street_num - VARCHAR(5)
    * street_name - VARCHAR(70)
    * city - VARCHAR(70)
    * state - VARCHAR(70)
    * zip_code - VARCHAR(10)

5. ### product_categories_table
    * product_category_id - INT(pk)
    * product_category - VARCHAR(60)

6. ### product_table
    * product_id - INT(pk)
    * product_category_id - INT(fk)
    * individual_user_id - INT(fk)
    * organization_user_id - INT(fk)
    * product_name - VARCHAR(70)
    * product_description - VARCHAR(200)
    * product_img - BLOB
    * product_quantity - FLOAT
    * product_price - DECIMAL
    * date_added - TIMESTAMP


7. ### service_categories_table
    * service_category_id - INT(pk)
    * service_category - VARCHAR(70)

8. ### service_table
    * service_id - INT(pk)
    * service_category_id - INT(fk)
    * individual_user_id - INT(fk)
    * organization_user_id - INT(fk)
    * service_name - VARCHAR(70)
    * service_description - VARCHAR(200)
    * service_img - BLOB
    * service_timeline - VARCHAR(15)
    * service_price - DECIMAL
    * date_added - TIMESTAMP


# PLEASE ADD UNIQUE AND NOT NULL FIELDS
9. ### transaction_table
10. ### transaction_categories_table
11. ### dispute_table
12. ### dispute_category_table
13. ### resolution_table
14. ### resolution_status_table
15. ### contest_table
16. ### contest_categories_table
17. ### chat_table
