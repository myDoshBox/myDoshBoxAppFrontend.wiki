# List of Tables

## a. Keys
- Primary Key - PK
- Foreign Key - FK
- Auto Increment - AI
- Unique - UQ
- Not Null - NN

## b. Table Details

1. ### user_categories_table
    * user_category_id - INT(11, PK), NN, UQ, AI - (1, 2, 3, 4, 5)
    * user_categories - VARCHAR(60), NN, UQ - (Admin, Customer Care, Neutrals, Organization, Individual User)

2. ### individual_users_table
    * individual_user_id - INT(11, PK), NN, UQ, AI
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
    * organization_user_id - INT(11, PK), NN, UQ, AI
    * user_category_id - INT(11, FK), NN
    * organization_name - VARCHAR(70), NN
    * organization_email - VARCHAR(50), NN, UQ
    * organization_password - VARCHAR(20), NN
    * organization_phone_num - VARCHAR(20), UQ
    * date_joined - TIMESTAMP

4. ### address_table
    * address_id - INT(11, PK), NN, UQ, AI
    * individual_user_id - INT(FK), NN
    * organization_user_id - INT(FK), NN
    * street_num - VARCHAR(5)
    * street_name - VARCHAR(70), NN
    * city - VARCHAR(70), NN
    * state - VARCHAR(70), NN
    * zip_code - VARCHAR(10), NN

5. ### product_categories_table
    * product_category_id - INT(11, PK), NN, UQ, AI
    * product_category - VARCHAR(70), NN, UQ

6. ### product_table
    * product_id - INT(11, PK), NN, UQ, AI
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
    * service_category_id - INT(11, PK), NN, UQ, AI
    * service_category - VARCHAR(70), NN, UQ

8. ### service_table
    * service_id - INT(11, PK), NN, UQ, AI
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
    * transaction_category_id - INT(11, PK), NN, UQ, AI
    * transaction_category - VARCHAR(70), NN, UQ

10. ### transaction_table
    * transaction_id - INT(11, PK), NN, UQ, AI
    * transaction_category_id - INT(FK), NN
    * individual_user_id - INT(FK), NN
    * organization_user_id - INT(FK), NN
    * product_id - INT(FK), NN
    * service_id - INT(FK), NN
    * transaction_charge - DECIMAL(10, 0)
    * transaction_link- VARCHAR(100), NN
    * transaction_date- TIMESTAMP, NN

11. ### dispute_category_table
    * transaction_category_id - INT(11, PK), NN, UQ, AI
    * transaction_category - VARCHAR(70), NN, UQ

12. ### dispute_table
    * dispute_id - INT(11, PK), NN, UQ, AI
    * dispute_category_id - INT(FK), NN
    * individual_user_id - INT(FK), NN
    * organization_user_id - INT(FK), NN
    * product_id - INT(FK), NN
    * service_id - INT(FK), NN
    * transaction_id - INT(FK), NN
    * dispute_description- VARCHAR(400), NN
    * dispute_img- BLOB, NN
    * dispute_date_time - TIMESTAMP, NN

13. ### contest_categories_table
    * contest_category_id - INT(11, PK), NN, UQ, AI
    * contest_category - VARCHAR(70), NN, UQ

14. ### contest_table
    * contest_id - INT(11, PK), NN, UQ, AI
    * contest_category_id - INT(FK), NN
    * individual_user_id - INT(FK), NN
    * organization_user_id - INT(FK), NN
    * product_id - INT(FK), NN
    * service_id - INT(FK), NN
    * transaction_id - INT(FK), NN
    * dispute_id- INT(FK), NN
    * contest_img - BLOB
    * contest_description - VARCHAR(400), NN
    * contest_date_time - TIMESTAMP, NN

15. ### resolution_status_table
    * resolution_status_id - INT(11, PK), NN, UQ, AI
    * resolution_status - VARCHAR(70), NN, UQ

16. ### resolution_table
    * resolution_id - INT(11, PK), NN, UQ, AI
    * resolution_status_id - INT(FK), NN
    * individual_user_id - INT(FK), NN
    * organization_user_id - INT(FK), NN
    * product_id - INT(FK), NN
    * service_id - INT(FK), NN
    * transaction_id - INT(FK), NN
    * dispute_id- INT(FK), NN
    * contest_id- INT(FK), NN
    * resolution_msg- VARCHAR(400), NN
    * resolution_date_time - TIMESTAMP, NN

17. ### chat_table
    * chat_id - INT(11, PK), NN, UQ, AI
    * individual_user_id - INT(FK), NN
    * organization_user_id - INT(FK), NN
    * msg_sent - VARCHAR(500), NN
    * msg_received - VARCHAR(500), NN
    * msg_sent_at - TIMESTAMP, NN
    * msg_received_at - TIMESTAMP, NN
