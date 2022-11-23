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
    * organization_user_id (pk)
    * user_category_id (fk)
    * organization_name
    * organization_email
    * organization_password
    * organization_phone_num
    * date_joined

4. ### address_table
    * address_id (pk)
    * individual_user_id (fk)
    * organization_user_id (fk)
    * street_num
    * street_name
    * city
    * state
    * zip_code

5. ### product_table
6. ### product_categories_table
7. ### service_table
8. ### service_categories_table
9. ### transaction_table
10. ### transaction_categories_table
11. ### dispute_table
12. ### dispute_category_table
13. ### resolution_table
14. ### resolution_status_table
15. ### contest_table
16. ### contest_categories_table
17. ### chat_table
