# isp_system_management documentation
## Summary

- [Introduction](#introduction)
- [Database Type](#database-type)
- [Table Structure](#table-structure)
	- [users](#users)
	- [roles](#roles)
	- [permissions](#permissions)
	- [user_roles](#user_roles)
	- [role_permissions](#role_permissions)
	- [user_sessions](#user_sessions)
	- [auth_tokens](#auth_tokens)
	- [partners](#partners)
	- [customers](#customers)
	- [customer_contacts](#customer_contacts)
	- [customer_addresses](#customer_addresses)
	- [leads](#leads)
	- [sales_activities](#sales_activities)
	- [service_plans](#service_plans)
	- [subscriptions](#subscriptions)
	- [subscription_status_histories](#subscription_status_histories)
	- [billing_cycles](#billing_cycles)
	- [invoices](#invoices)
	- [invoice_items](#invoice_items)
	- [payment_methods](#payment_methods)
	- [payments](#payments)
	- [payment_transactions](#payment_transactions)
	- [ticket_categories](#ticket_categories)
	- [tickets](#tickets)
	- [ticket_messages](#ticket_messages)
	- [ticket_assignments](#ticket_assignments)
	- [ticket_attachments](#ticket_attachments)
	- [work_orders](#work_orders)
	- [work_order_materials](#work_order_materials)
	- [product_categories](#product_categories)
	- [products](#products)
	- [warehouses](#warehouses)
	- [inventory_stocks](#inventory_stocks)
	- [stock_movements](#stock_movements)
	- [equipment](#equipment)
	- [equipment_assignments](#equipment_assignments)
	- [network_sites](#network_sites)
	- [nas_devices](#nas_devices)
	- [olt_devices](#olt_devices)
	- [pon_ports](#pon_ports)
	- [distribution_points](#distribution_points)
	- [ont_devices](#ont_devices)
	- [ip_pools](#ip_pools)
	- [ip_addresses](#ip_addresses)
	- [radius_accounts](#radius_accounts)
	- [radius_sessions](#radius_sessions)
	- [radius_accounting](#radius_accounting)
	- [network_events](#network_events)
	- [provisioning_jobs](#provisioning_jobs)
	- [provisioning_logs](#provisioning_logs)
	- [device_configurations](#device_configurations)
	- [device_config_logs](#device_config_logs)
	- [integration_providers](#integration_providers)
	- [webhook_events](#webhook_events)
	- [notifications](#notifications)
- [Relationships](#relationships)
- [Database Diagram](#database-diagram)

## Introduction

## Database type

- **Database system:** MySQL
## Table structure

### users

| Name                  | Type         | Settings                   | References | Note |
| --------------------- | ------------ | -------------------------- | ---------- | ---- |
| **id**                | BIGINT       | 🔑 PK, null, autoincrement |            |      |
| **name**              | VARCHAR(150) | not null                   |            |      |
| **email**             | VARCHAR(150) | not null, unique           |            |      |
| **password**          | VARCHAR(255) | not null                   |            |      |
| **phone**             | VARCHAR(30)  | null                       |            |      |
| **status**            | VARCHAR(20)  | not null, default: active  |            |      |
| **email_verified_at** | DATETIME     | null                       |            |      |
| **phone_verified_at** | DATETIME     | null                       |            |      |
| **remember_token**    | VARCHAR(100) | null                       |            |      |
| **created_at**        | DATETIME     | null                       |            |      |
| **updated_at**        | DATETIME     | null                       |            |      | 


### roles

| Name            | Type         | Settings                   | References | Note |
| --------------- | ------------ | -------------------------- | ---------- | ---- |
| **id**          | BIGINT       | 🔑 PK, null, autoincrement |            |      |
| **name**        | VARCHAR(100) | not null                   |            |      |
| **slug**        | VARCHAR(100) | not null, unique           |            |      |
| **description** | TEXT         | null                       |            |      |
| **created_at**  | DATETIME     | null                       |            |      |
| **updated_at**  | DATETIME     | null                       |            |      | 


### permissions

| Name            | Type         | Settings                   | References | Note |
| --------------- | ------------ | -------------------------- | ---------- | ---- |
| **id**          | BIGINT       | 🔑 PK, null, autoincrement |            |      |
| **name**        | VARCHAR(100) | not null                   |            |      |
| **slug**        | VARCHAR(150) | not null, unique           |            |      |
| **description** | TEXT         | null                       |            |      |
| **created_at**  | DATETIME     | null                       |            |      |
| **updated_at**  | DATETIME     | null                       |            |      | 


### user_roles

| Name            | Type     | Settings        | References                  | Note |
| --------------- | -------- | --------------- | --------------------------- | ---- |
| **user_id**     | BIGINT   | 🔑 PK, not null | fk_user_roles_user_id_users |      |
| **role_id**     | BIGINT   | 🔑 PK, not null | fk_user_roles_role_id_roles |      |
| **assigned_at** | DATETIME | null            |                             |      | 


### role_permissions

| Name              | Type   | Settings        | References                                    | Note |
| ----------------- | ------ | --------------- | --------------------------------------------- | ---- |
| **role_id**       | BIGINT | 🔑 PK, not null | fk_role_permissions_role_id_roles             |      |
| **permission_id** | BIGINT | 🔑 PK, not null | fk_role_permissions_permission_id_permissions |      | 


### user_sessions

| Name              | Type         | Settings                   | References                     | Note |
| ----------------- | ------------ | -------------------------- | ------------------------------ | ---- |
| **id**            | BIGINT       | 🔑 PK, null, autoincrement |                                |      |
| **user_id**       | BIGINT       | not null                   | fk_user_sessions_user_id_users |      |
| **token_hash**    | VARCHAR(255) | not null, unique           |                                |      |
| **ip_address**    | VARCHAR(45)  | null                       |                                |      |
| **user_agent**    | TEXT         | null                       |                                |      |
| **last_activity** | DATETIME     | null                       |                                |      |
| **expires_at**    | DATETIME     | null                       |                                |      |
| **created_at**    | DATETIME     | null                       |                                |      | 


### auth_tokens

| Name           | Type         | Settings                   | References                   | Note |
| -------------- | ------------ | -------------------------- | ---------------------------- | ---- |
| **id**         | BIGINT       | 🔑 PK, null, autoincrement |                              |      |
| **user_id**    | BIGINT       | not null                   | fk_auth_tokens_user_id_users |      |
| **token_type** | VARCHAR(30)  | not null                   |                              |      |
| **token_hash** | VARCHAR(255) | not null, unique           |                              |      |
| **expires_at** | DATETIME     | not null                   |                              |      |
| **used_at**    | DATETIME     | null                       |                              |      |
| **created_at** | DATETIME     | null                       |                              |      | 


### partners

| Name                 | Type          | Settings                   | References | Note |
| -------------------- | ------------- | -------------------------- | ---------- | ---- |
| **id**               | BIGINT        | 🔑 PK, null, autoincrement |            |      |
| **partner_code**     | VARCHAR(50)   | not null, unique           |            |      |
| **name**             | VARCHAR(150)  | not null                   |            |      |
| **partner_type**     | VARCHAR(30)   | not null                   |            |      |
| **phone**            | VARCHAR(30)   | null                       |            |      |
| **email**            | VARCHAR(150)  | null                       |            |      |
| **commission_type**  | VARCHAR(20)   | null                       |            |      |
| **commission_value** | DECIMAL(15,2) | not null, default: 0       |            |      |
| **status**           | VARCHAR(20)   | not null, default: active  |            |      |
| **notes**            | TEXT          | null                       |            |      |
| **created_at**       | DATETIME      | null                       |            |      |
| **updated_at**       | DATETIME      | null                       |            |      | 


### customers

| Name               | Type          | Settings                   | References                       | Note |
| ------------------ | ------------- | -------------------------- | -------------------------------- | ---- |
| **id**             | BIGINT        | 🔑 PK, null, autoincrement |                                  |      |
| **user_id**        | BIGINT        | null, unique               | fk_customers_user_id_users       |      |
| **partner_id**     | BIGINT        | null                       | fk_customers_partner_id_partners |      |
| **customer_code**  | VARCHAR(50)   | not null, unique           |                                  |      |
| **name**           | VARCHAR(150)  | not null                   |                                  |      |
| **customer_type**  | VARCHAR(30)   | not null                   |                                  |      |
| **identity_no**    | VARCHAR(100)  | null                       |                                  |      |
| **tax_no**         | VARCHAR(50)   | null                       |                                  |      |
| **email**          | VARCHAR(150)  | null                       |                                  |      |
| **phone**          | VARCHAR(30)   | null                       |                                  |      |
| **credit_balance** | DECIMAL(15,2) | not null, default: 0       |                                  |      |
| **status**         | VARCHAR(30)   | not null, default: active  |                                  |      |
| **notes**          | TEXT          | null                       |                                  |      |
| **created_at**     | DATETIME      | null                       |                                  |      |
| **updated_at**     | DATETIME      | null                       |                                  |      |
| **deleted_at**     | DATETIME      | null                       |                                  |      | 


### customer_contacts

| Name              | Type         | Settings                   | References                                 | Note |
| ----------------- | ------------ | -------------------------- | ------------------------------------------ | ---- |
| **id**            | BIGINT       | 🔑 PK, null, autoincrement |                                            |      |
| **customer_id**   | BIGINT       | not null                   | fk_customer_contacts_customer_id_customers |      |
| **contact_type**  | VARCHAR(30)  | not null                   |                                            |      |
| **contact_value** | VARCHAR(255) | not null                   |                                            |      |
| **is_primary**    | BOOLEAN      | not null, default: false   |                                            |      |
| **created_at**    | DATETIME     | null                       |                                            |      |
| **updated_at**    | DATETIME     | null                       |                                            |      | 


### customer_addresses

| Name               | Type          | Settings                   | References                                  | Note |
| ------------------ | ------------- | -------------------------- | ------------------------------------------- | ---- |
| **id**             | BIGINT        | 🔑 PK, null, autoincrement |                                             |      |
| **customer_id**    | BIGINT        | not null                   | fk_customer_addresses_customer_id_customers |      |
| **label**          | VARCHAR(100)  | null                       |                                             |      |
| **recipient_name** | VARCHAR(150)  | null                       |                                             |      |
| **address_line**   | TEXT          | not null                   |                                             |      |
| **village**        | VARCHAR(100)  | null                       |                                             |      |
| **district**       | VARCHAR(100)  | null                       |                                             |      |
| **city**           | VARCHAR(100)  | null                       |                                             |      |
| **province**       | VARCHAR(100)  | null                       |                                             |      |
| **postal_code**    | VARCHAR(20)   | null                       |                                             |      |
| **latitude**       | DECIMAL(10,7) | null                       |                                             |      |
| **longitude**      | DECIMAL(10,7) | null                       |                                             |      |
| **is_primary**     | BOOLEAN       | not null, default: false   |                                             |      |
| **created_at**     | DATETIME      | null                       |                                             |      |
| **updated_at**     | DATETIME      | null                       |                                             |      | 


### leads

| Name                      | Type         | Settings                   | References                               | Note |
| ------------------------- | ------------ | -------------------------- | ---------------------------------------- | ---- |
| **id**                    | BIGINT       | 🔑 PK, null, autoincrement |                                          |      |
| **lead_code**             | VARCHAR(50)  | not null, unique           |                                          |      |
| **name**                  | VARCHAR(150) | not null                   |                                          |      |
| **phone**                 | VARCHAR(30)  | null                       |                                          |      |
| **email**                 | VARCHAR(150) | null                       |                                          |      |
| **source**                | VARCHAR(50)  | null                       |                                          |      |
| **status**                | VARCHAR(30)  | not null, default: new     |                                          |      |
| **assigned_sales_id**     | BIGINT       | null                       | fk_leads_assigned_sales_id_users         |      |
| **partner_id**            | BIGINT       | null                       | fk_leads_partner_id_partners             |      |
| **converted_customer_id** | BIGINT       | null                       | fk_leads_converted_customer_id_customers |      |
| **notes**                 | TEXT         | null                       |                                          |      |
| **created_at**            | DATETIME     | null                       |                                          |      |
| **updated_at**            | DATETIME     | null                       |                                          |      | 


### sales_activities

| Name                  | Type         | Settings                   | References                                | Note |
| --------------------- | ------------ | -------------------------- | ----------------------------------------- | ---- |
| **id**                | BIGINT       | 🔑 PK, null, autoincrement |                                           |      |
| **lead_id**           | BIGINT       | null                       | fk_sales_activities_lead_id_leads         |      |
| **customer_id**       | BIGINT       | null                       | fk_sales_activities_customer_id_customers |      |
| **user_id**           | BIGINT       | not null                   | fk_sales_activities_user_id_users         |      |
| **activity_type**     | VARCHAR(50)  | not null                   |                                           |      |
| **subject**           | VARCHAR(200) | null                       |                                           |      |
| **notes**             | TEXT         | null                       |                                           |      |
| **next_follow_up_at** | DATETIME     | null                       |                                           |      |
| **created_at**        | DATETIME     | null                       |                                           |      | 


### service_plans

| Name                        | Type          | Settings                   | References | Note |
| --------------------------- | ------------- | -------------------------- | ---------- | ---- |
| **id**                      | BIGINT        | 🔑 PK, null, autoincrement |            |      |
| **plan_code**               | VARCHAR(50)   | not null, unique           |            |      |
| **name**                    | VARCHAR(150)  | not null                   |            |      |
| **description**             | TEXT          | null                       |            |      |
| **speed_down_mbps**         | DECIMAL(10,2) | not null                   |            |      |
| **speed_up_mbps**           | DECIMAL(10,2) | not null                   |            |      |
| **radius_profile**          | VARCHAR(100)  | null                       |            |      |
| **isolated_radius_profile** | VARCHAR(100)  | null                       |            |      |
| **price**                   | DECIMAL(15,2) | not null                   |            |      |
| **tax_included**            | BOOLEAN       | not null, default: false   |            |      |
| **billing_cycle_days**      | INT           | not null, default: 30      |            |      |
| **grace_period_days**       | INT           | not null, default: 3       |            |      |
| **status**                  | VARCHAR(20)   | not null, default: active  |            |      |
| **created_at**              | DATETIME      | null                       |            |      |
| **updated_at**              | DATETIME      | null                       |            |      | 


### subscriptions

| Name                      | Type          | Settings                   | References                                                 | Note |
| ------------------------- | ------------- | -------------------------- | ---------------------------------------------------------- | ---- |
| **id**                    | BIGINT        | 🔑 PK, null, autoincrement |                                                            |      |
| **subscription_code**     | VARCHAR(50)   | not null, unique           |                                                            |      |
| **customer_id**           | BIGINT        | not null                   | fk_subscriptions_customer_id_customers                     |      |
| **service_plan_id**       | BIGINT        | not null                   | fk_subscriptions_service_plan_id_service_plans             |      |
| **service_address_id**    | BIGINT        | not null                   | fk_subscriptions_service_address_id_customer_addresses     |      |
| **distribution_point_id** | BIGINT        | null                       | fk_subscriptions_distribution_point_id_distribution_points |      |
| **partner_id**            | BIGINT        | null                       | fk_subscriptions_partner_id_partners                       |      |
| **status**                | VARCHAR(30)   | not null, default: pending |                                                            |      |
| **start_date**            | DATE          | null                       |                                                            |      |
| **end_date**              | DATE          | null                       |                                                            |      |
| **next_billing_at**       | DATETIME      | null                       |                                                            |      |
| **suspended_at**          | DATETIME      | null                       |                                                            |      |
| **installation_fee**      | DECIMAL(15,2) | not null, default: 0       |                                                            |      |
| **notes**                 | TEXT          | null                       |                                                            |      |
| **created_at**            | DATETIME      | null                       |                                                            |      |
| **updated_at**            | DATETIME      | null                       |                                                            |      | 


### subscription_status_histories

| Name                | Type        | Settings                   | References                                                     | Note |
| ------------------- | ----------- | -------------------------- | -------------------------------------------------------------- | ---- |
| **id**              | BIGINT      | 🔑 PK, null, autoincrement |                                                                |      |
| **subscription_id** | BIGINT      | not null                   | fk_subscription_status_histories_subscription_id_subscriptions |      |
| **old_status**      | VARCHAR(30) | null                       |                                                                |      |
| **new_status**      | VARCHAR(30) | not null                   |                                                                |      |
| **changed_by**      | BIGINT      | null                       | fk_subscription_status_histories_changed_by_users              |      |
| **reason**          | TEXT        | null                       |                                                                |      |
| **created_at**      | DATETIME    | null                       |                                                                |      | 


### billing_cycles

| Name             | Type         | Settings                   | References | Note |
| ---------------- | ------------ | -------------------------- | ---------- | ---- |
| **id**           | BIGINT       | 🔑 PK, null, autoincrement |            |      |
| **name**         | VARCHAR(100) | not null                   |            |      |
| **period_start** | DATE         | not null                   |            |      |
| **period_end**   | DATE         | not null                   |            |      |
| **due_day**      | INT          | not null                   |            |      |
| **created_at**   | DATETIME     | null                       |            |      |
| **updated_at**   | DATETIME     | null                       |            |      | 


### invoices

| Name                 | Type          | Settings                   | References                                  | Note |
| -------------------- | ------------- | -------------------------- | ------------------------------------------- | ---- |
| **id**               | BIGINT        | 🔑 PK, null, autoincrement |                                             |      |
| **invoice_number**   | VARCHAR(100)  | not null, unique           |                                             |      |
| **customer_id**      | BIGINT        | not null                   | fk_invoices_customer_id_customers           |      |
| **subscription_id**  | BIGINT        | null                       | fk_invoices_subscription_id_subscriptions   |      |
| **billing_cycle_id** | BIGINT        | null                       | fk_invoices_billing_cycle_id_billing_cycles |      |
| **issue_date**       | DATE          | not null                   |                                             |      |
| **due_date**         | DATE          | not null                   |                                             |      |
| **subtotal**         | DECIMAL(15,2) | not null                   |                                             |      |
| **tax_amount**       | DECIMAL(15,2) | not null, default: 0       |                                             |      |
| **discount_amount**  | DECIMAL(15,2) | not null, default: 0       |                                             |      |
| **credit_applied**   | DECIMAL(15,2) | not null, default: 0       |                                             |      |
| **total**            | DECIMAL(15,2) | not null                   |                                             |      |
| **paid_amount**      | DECIMAL(15,2) | not null, default: 0       |                                             |      |
| **status**           | VARCHAR(30)   | not null, default: unpaid  |                                             |      |
| **created_at**       | DATETIME      | null                       |                                             |      |
| **updated_at**       | DATETIME      | null                       |                                             |      | 


### invoice_items

| Name               | Type          | Settings                        | References                           | Note |
| ------------------ | ------------- | ------------------------------- | ------------------------------------ | ---- |
| **id**             | BIGINT        | 🔑 PK, null, autoincrement      |                                      |      |
| **invoice_id**     | BIGINT        | not null                        | fk_invoice_items_invoice_id_invoices |      |
| **item_type**      | VARCHAR(30)   | not null, default: subscription |                                      |      |
| **reference_type** | VARCHAR(50)   | null                            |                                      |      |
| **reference_id**   | BIGINT        | null                            |                                      |      |
| **description**    | VARCHAR(255)  | not null                        |                                      |      |
| **quantity**       | DECIMAL(12,2) | not null, default: 1            |                                      |      |
| **unit_price**     | DECIMAL(15,2) | not null                        |                                      |      |
| **total**          | DECIMAL(15,2) | not null                        |                                      |      |
| **created_at**     | DATETIME      | null                            |                                      |      | 


#### Indexes
| Name | Unique | Columns                      |
| ---- | ------ | ---------------------------- |
|      |        | reference_type, reference_id |
### payment_methods

| Name            | Type         | Settings                   | References                                           | Note |
| --------------- | ------------ | -------------------------- | ---------------------------------------------------- | ---- |
| **id**          | BIGINT       | 🔑 PK, null, autoincrement |                                                      |      |
| **provider_id** | BIGINT       | null                       | fk_payment_methods_provider_id_integration_providers |      |
| **code**        | VARCHAR(50)  | not null, unique           |                                                      |      |
| **name**        | VARCHAR(100) | not null                   |                                                      |      |
| **type**        | VARCHAR(30)  | not null                   |                                                      |      |
| **status**      | VARCHAR(20)  | not null, default: active  |                                                      |      |
| **created_at**  | DATETIME     | null                       |                                                      |      |
| **updated_at**  | DATETIME     | null                       |                                                      |      | 


### payments

| Name                  | Type          | Settings                   | References                                    | Note |
| --------------------- | ------------- | -------------------------- | --------------------------------------------- | ---- |
| **id**                | BIGINT        | 🔑 PK, null, autoincrement |                                               |      |
| **invoice_id**        | BIGINT        | not null                   | fk_payments_invoice_id_invoices               |      |
| **payment_method_id** | BIGINT        | not null                   | fk_payments_payment_method_id_payment_methods |      |
| **collected_by**      | BIGINT        | null                       | fk_payments_collected_by_users                |      |
| **verified_by**       | BIGINT        | null                       | fk_payments_verified_by_users                 |      |
| **payment_reference** | VARCHAR(150)  | null                       |                                               |      |
| **amount**            | DECIMAL(15,2) | not null                   |                                               |      |
| **paid_at**           | DATETIME      | null                       |                                               |      |
| **verified_at**       | DATETIME      | null                       |                                               |      |
| **status**            | VARCHAR(30)   | not null, default: pending |                                               |      |
| **notes**             | TEXT          | null                       |                                               |      |
| **created_at**        | DATETIME      | null                       |                                               |      |
| **updated_at**        | DATETIME      | null                       |                                               |      | 


### payment_transactions

| Name                        | Type         | Settings                   | References                                                | Note |
| --------------------------- | ------------ | -------------------------- | --------------------------------------------------------- | ---- |
| **id**                      | BIGINT       | 🔑 PK, null, autoincrement |                                                           |      |
| **payment_id**              | BIGINT       | not null                   | fk_payment_transactions_payment_id_payments               |      |
| **provider_id**             | BIGINT       | null                       | fk_payment_transactions_provider_id_integration_providers |      |
| **external_transaction_id** | VARCHAR(150) | null                       |                                                           |      |
| **transaction_type**        | VARCHAR(50)  | null                       |                                                           |      |
| **request_payload**         | JSON         | null                       |                                                           |      |
| **response_payload**        | JSON         | null                       |                                                           |      |
| **status**                  | VARCHAR(30)  | not null                   |                                                           |      |
| **created_at**              | DATETIME     | null                       |                                                           |      |
| **updated_at**              | DATETIME     | null                       |                                                           |      | 


### ticket_categories

| Name            | Type         | Settings                   | References | Note |
| --------------- | ------------ | -------------------------- | ---------- | ---- |
| **id**          | BIGINT       | 🔑 PK, null, autoincrement |            |      |
| **name**        | VARCHAR(100) | not null                   |            |      |
| **description** | TEXT         | null                       |            |      |
| **created_at**  | DATETIME     | null                       |            |      | 


### tickets

| Name                | Type         | Settings                   | References                               | Note |
| ------------------- | ------------ | -------------------------- | ---------------------------------------- | ---- |
| **id**              | BIGINT       | 🔑 PK, null, autoincrement |                                          |      |
| **ticket_number**   | VARCHAR(100) | not null, unique           |                                          |      |
| **customer_id**     | BIGINT       | not null                   | fk_tickets_customer_id_customers         |      |
| **subscription_id** | BIGINT       | null                       | fk_tickets_subscription_id_subscriptions |      |
| **category_id**     | BIGINT       | null                       | fk_tickets_category_id_ticket_categories |      |
| **created_by**      | BIGINT       | null                       | fk_tickets_created_by_users              |      |
| **subject**         | VARCHAR(200) | not null                   |                                          |      |
| **description**     | TEXT         | null                       |                                          |      |
| **priority**        | VARCHAR(20)  | not null, default: medium  |                                          |      |
| **status**          | VARCHAR(30)  | not null, default: open    |                                          |      |
| **resolved_at**     | DATETIME     | null                       |                                          |      |
| **created_at**      | DATETIME     | null                       |                                          |      |
| **updated_at**      | DATETIME     | null                       |                                          |      | 


### ticket_messages

| Name            | Type        | Settings                   | References                           | Note |
| --------------- | ----------- | -------------------------- | ------------------------------------ | ---- |
| **id**          | BIGINT      | 🔑 PK, null, autoincrement |                                      |      |
| **ticket_id**   | BIGINT      | not null                   | fk_ticket_messages_ticket_id_tickets |      |
| **user_id**     | BIGINT      | null                       | fk_ticket_messages_user_id_users     |      |
| **sender_type** | VARCHAR(20) | not null, default: user    |                                      |      |
| **message**     | TEXT        | not null                   |                                      |      |
| **is_internal** | BOOLEAN     | not null, default: false   |                                      |      |
| **created_at**  | DATETIME    | null                       |                                      |      | 


### ticket_assignments

| Name              | Type     | Settings                   | References                              | Note |
| ----------------- | -------- | -------------------------- | --------------------------------------- | ---- |
| **id**            | BIGINT   | 🔑 PK, null, autoincrement |                                         |      |
| **ticket_id**     | BIGINT   | not null                   | fk_ticket_assignments_ticket_id_tickets |      |
| **assigned_to**   | BIGINT   | not null                   | fk_ticket_assignments_assigned_to_users |      |
| **assigned_by**   | BIGINT   | null                       | fk_ticket_assignments_assigned_by_users |      |
| **assigned_at**   | DATETIME | null                       |                                         |      |
| **unassigned_at** | DATETIME | null                       |                                         |      | 


### ticket_attachments

| Name           | Type         | Settings                   | References                                       | Note |
| -------------- | ------------ | -------------------------- | ------------------------------------------------ | ---- |
| **id**         | BIGINT       | 🔑 PK, null, autoincrement |                                                  |      |
| **ticket_id**  | BIGINT       | not null                   | fk_ticket_attachments_ticket_id_tickets          |      |
| **message_id** | BIGINT       | null                       | fk_ticket_attachments_message_id_ticket_messages |      |
| **file_name**  | VARCHAR(255) | not null                   |                                                  |      |
| **file_path**  | VARCHAR(500) | not null                   |                                                  |      |
| **mime_type**  | VARCHAR(100) | null                       |                                                  |      |
| **file_size**  | BIGINT       | null                       |                                                  |      |
| **created_at** | DATETIME     | null                       |                                                  |      | 


### work_orders

| Name                  | Type         | Settings                   | References                                   | Note |
| --------------------- | ------------ | -------------------------- | -------------------------------------------- | ---- |
| **id**                | BIGINT       | 🔑 PK, null, autoincrement |                                              |      |
| **ticket_id**         | BIGINT       | null                       | fk_work_orders_ticket_id_tickets             |      |
| **subscription_id**   | BIGINT       | null                       | fk_work_orders_subscription_id_subscriptions |      |
| **assigned_to**       | BIGINT       | not null                   | fk_work_orders_assigned_to_users             |      |
| **partner_id**        | BIGINT       | null                       | fk_work_orders_partner_id_partners           |      |
| **work_order_number** | VARCHAR(100) | not null, unique           |                                              |      |
| **description**       | TEXT         | null                       |                                              |      |
| **status**            | VARCHAR(30)  | not null, default: pending |                                              |      |
| **scheduled_at**      | DATETIME     | null                       |                                              |      |
| **started_at**        | DATETIME     | null                       |                                              |      |
| **completed_at**      | DATETIME     | null                       |                                              |      |
| **result_notes**      | TEXT         | null                       |                                              |      |
| **created_at**        | DATETIME     | null                       |                                              |      |
| **updated_at**        | DATETIME     | null                       |                                              |      | 


### work_order_materials

| Name              | Type          | Settings                   | References                                        | Note |
| ----------------- | ------------- | -------------------------- | ------------------------------------------------- | ---- |
| **id**            | BIGINT        | 🔑 PK, null, autoincrement |                                                   |      |
| **work_order_id** | BIGINT        | not null                   | fk_work_order_materials_work_order_id_work_orders |      |
| **product_id**    | BIGINT        | not null                   | fk_work_order_materials_product_id_products       |      |
| **equipment_id**  | BIGINT        | null                       | fk_work_order_materials_equipment_id_equipment    |      |
| **quantity**      | DECIMAL(12,2) | not null                   |                                                   |      |
| **notes**         | TEXT          | null                       |                                                   |      |
| **created_at**    | DATETIME      | null                       |                                                   |      | 


### product_categories

| Name            | Type         | Settings                   | References | Note |
| --------------- | ------------ | -------------------------- | ---------- | ---- |
| **id**          | BIGINT       | 🔑 PK, null, autoincrement |            |      |
| **name**        | VARCHAR(100) | not null                   |            |      |
| **description** | TEXT         | null                       |            |      |
| **created_at**  | DATETIME     | null                       |            |      |
| **updated_at**  | DATETIME     | null                       |            |      | 


### products

| Name               | Type          | Settings                   | References                                 | Note |
| ------------------ | ------------- | -------------------------- | ------------------------------------------ | ---- |
| **id**             | BIGINT        | 🔑 PK, null, autoincrement |                                            |      |
| **category_id**    | BIGINT        | null                       | fk_products_category_id_product_categories |      |
| **sku**            | VARCHAR(100)  | not null, unique           |                                            |      |
| **name**           | VARCHAR(150)  | not null                   |                                            |      |
| **description**    | TEXT          | null                       |                                            |      |
| **unit**           | VARCHAR(30)   | null                       |                                            |      |
| **is_serialized**  | BOOLEAN       | not null, default: false   |                                            |      |
| **purchase_price** | DECIMAL(15,2) | not null, default: 0       |                                            |      |
| **status**         | VARCHAR(20)   | not null, default: active  |                                            |      |
| **created_at**     | DATETIME      | null                       |                                            |      |
| **updated_at**     | DATETIME      | null                       |                                            |      | 


### warehouses

| Name           | Type         | Settings                   | References | Note |
| -------------- | ------------ | -------------------------- | ---------- | ---- |
| **id**         | BIGINT       | 🔑 PK, null, autoincrement |            |      |
| **name**       | VARCHAR(150) | not null                   |            |      |
| **address**    | TEXT         | null                       |            |      |
| **status**     | VARCHAR(20)  | not null, default: active  |            |      |
| **created_at** | DATETIME     | null                       |            |      |
| **updated_at** | DATETIME     | null                       |            |      | 


### inventory_stocks

| Name             | Type          | Settings                   | References                                  | Note |
| ---------------- | ------------- | -------------------------- | ------------------------------------------- | ---- |
| **id**           | BIGINT        | 🔑 PK, null, autoincrement |                                             |      |
| **product_id**   | BIGINT        | not null                   | fk_inventory_stocks_product_id_products     |      |
| **warehouse_id** | BIGINT        | not null                   | fk_inventory_stocks_warehouse_id_warehouses |      |
| **quantity**     | DECIMAL(12,2) | not null, default: 0       |                                             |      |
| **updated_at**   | DATETIME      | null                       |                                             |      | 


#### Indexes
| Name | Unique | Columns                  |
| ---- | ------ | ------------------------ |
|      | ✅      | product_id, warehouse_id |
### stock_movements

| Name               | Type          | Settings                   | References                                 | Note |
| ------------------ | ------------- | -------------------------- | ------------------------------------------ | ---- |
| **id**             | BIGINT        | 🔑 PK, null, autoincrement |                                            |      |
| **product_id**     | BIGINT        | not null                   | fk_stock_movements_product_id_products     |      |
| **warehouse_id**   | BIGINT        | not null                   | fk_stock_movements_warehouse_id_warehouses |      |
| **movement_type**  | VARCHAR(30)   | not null                   |                                            |      |
| **quantity**       | DECIMAL(12,2) | not null                   |                                            |      |
| **reference_type** | VARCHAR(50)   | null                       |                                            |      |
| **reference_id**   | BIGINT        | null                       |                                            |      |
| **notes**          | TEXT          | null                       |                                            |      |
| **created_by**     | BIGINT        | null                       | fk_stock_movements_created_by_users        |      |
| **created_at**     | DATETIME      | null                       |                                            |      | 


#### Indexes
| Name | Unique | Columns                      |
| ---- | ------ | ---------------------------- |
|      |        | reference_type, reference_id |
### equipment

| Name               | Type         | Settings                     | References                           | Note |
| ------------------ | ------------ | ---------------------------- | ------------------------------------ | ---- |
| **id**             | BIGINT       | 🔑 PK, null, autoincrement   |                                      |      |
| **product_id**     | BIGINT       | not null                     | fk_equipment_product_id_products     |      |
| **warehouse_id**   | BIGINT       | null                         | fk_equipment_warehouse_id_warehouses |      |
| **serial_number**  | VARCHAR(150) | null, unique                 |                                      |      |
| **mac_address**    | VARCHAR(50)  | null, unique                 |                                      |      |
| **status**         | VARCHAR(30)  | not null, default: available |                                      |      |
| **purchase_date**  | DATE         | null                         |                                      |      |
| **warranty_until** | DATE         | null                         |                                      |      |
| **created_at**     | DATETIME     | null                         |                                      |      |
| **updated_at**     | DATETIME     | null                         |                                      |      | 


### equipment_assignments

| Name                | Type     | Settings                   | References                                             | Note |
| ------------------- | -------- | -------------------------- | ------------------------------------------------------ | ---- |
| **id**              | BIGINT   | 🔑 PK, null, autoincrement |                                                        |      |
| **equipment_id**    | BIGINT   | not null                   | fk_equipment_assignments_equipment_id_equipment        |      |
| **customer_id**     | BIGINT   | null                       | fk_equipment_assignments_customer_id_customers         |      |
| **user_id**         | BIGINT   | null                       | fk_equipment_assignments_user_id_users                 |      |
| **network_site_id** | BIGINT   | null                       | fk_equipment_assignments_network_site_id_network_sites |      |
| **assigned_at**     | DATETIME | not null                   |                                                        |      |
| **returned_at**     | DATETIME | null                       |                                                        |      |
| **notes**           | TEXT     | null                       |                                                        |      |
| **created_at**      | DATETIME | null                       |                                                        |      | 


### network_sites

| Name           | Type          | Settings                   | References | Note |
| -------------- | ------------- | -------------------------- | ---------- | ---- |
| **id**         | BIGINT        | 🔑 PK, null, autoincrement |            |      |
| **site_code**  | VARCHAR(50)   | not null, unique           |            |      |
| **name**       | VARCHAR(150)  | not null                   |            |      |
| **address**    | TEXT          | null                       |            |      |
| **latitude**   | DECIMAL(10,7) | null                       |            |      |
| **longitude**  | DECIMAL(10,7) | null                       |            |      |
| **status**     | VARCHAR(20)   | not null, default: active  |            |      |
| **created_at** | DATETIME      | null                       |            |      |
| **updated_at** | DATETIME      | null                       |            |      | 


### nas_devices

| Name                 | Type         | Settings                   | References                                   | Note |
| -------------------- | ------------ | -------------------------- | -------------------------------------------- | ---- |
| **id**               | BIGINT       | 🔑 PK, null, autoincrement |                                              |      |
| **network_site_id**  | BIGINT       | null                       | fk_nas_devices_network_site_id_network_sites |      |
| **equipment_id**     | BIGINT       | null, unique               | fk_nas_devices_equipment_id_equipment        |      |
| **name**             | VARCHAR(150) | not null                   |                                              |      |
| **ip_address**       | VARCHAR(45)  | not null                   |                                              |      |
| **vendor**           | VARCHAR(100) | null                       |                                              |      |
| **secret_reference** | VARCHAR(255) | null                       |                                              |      |
| **status**           | VARCHAR(20)  | not null, default: active  |                                              |      |
| **created_at**       | DATETIME     | null                       |                                              |      |
| **updated_at**       | DATETIME     | null                       |                                              |      | 


### olt_devices

| Name                | Type         | Settings                   | References                                   | Note |
| ------------------- | ------------ | -------------------------- | -------------------------------------------- | ---- |
| **id**              | BIGINT       | 🔑 PK, null, autoincrement |                                              |      |
| **network_site_id** | BIGINT       | not null                   | fk_olt_devices_network_site_id_network_sites |      |
| **equipment_id**    | BIGINT       | null, unique               | fk_olt_devices_equipment_id_equipment        |      |
| **name**            | VARCHAR(150) | not null                   |                                              |      |
| **vendor**          | VARCHAR(100) | null                       |                                              |      |
| **model**           | VARCHAR(100) | null                       |                                              |      |
| **management_ip**   | VARCHAR(45)  | null                       |                                              |      |
| **status**          | VARCHAR(20)  | not null, default: active  |                                              |      |
| **created_at**      | DATETIME     | null                       |                                              |      |
| **updated_at**      | DATETIME     | null                       |                                              |      | 


### pon_ports

| Name              | Type        | Settings                   | References                             | Note |
| ----------------- | ----------- | -------------------------- | -------------------------------------- | ---- |
| **id**            | BIGINT      | 🔑 PK, null, autoincrement |                                        |      |
| **olt_device_id** | BIGINT      | not null                   | fk_pon_ports_olt_device_id_olt_devices |      |
| **port_number**   | VARCHAR(50) | not null                   |                                        |      |
| **technology**    | VARCHAR(30) | null                       |                                        |      |
| **status**        | VARCHAR(20) | not null, default: active  |                                        |      |
| **created_at**    | DATETIME    | null                       |                                        |      | 


#### Indexes
| Name | Unique | Columns                    |
| ---- | ------ | -------------------------- |
|      | ✅      | olt_device_id, port_number |
### distribution_points

| Name            | Type          | Settings                   | References                                           | Note |
| --------------- | ------------- | -------------------------- | ---------------------------------------------------- | ---- |
| **id**          | BIGINT        | 🔑 PK, null, autoincrement |                                                      |      |
| **code**        | VARCHAR(50)   | not null, unique           |                                                      |      |
| **name**        | VARCHAR(150)  | not null                   |                                                      |      |
| **point_type**  | VARCHAR(20)   | not null                   |                                                      |      |
| **parent_id**   | BIGINT        | null                       | fk_distribution_points_parent_id_distribution_points |      |
| **pon_port_id** | BIGINT        | null                       | fk_distribution_points_pon_port_id_pon_ports         |      |
| **address**     | TEXT          | null                       |                                                      |      |
| **latitude**    | DECIMAL(10,7) | null                       |                                                      |      |
| **longitude**   | DECIMAL(10,7) | null                       |                                                      |      |
| **total_ports** | INT           | not null, default: 8       |                                                      |      |
| **used_ports**  | INT           | not null, default: 0       |                                                      |      |
| **status**      | VARCHAR(20)   | not null, default: active  |                                                      |      |
| **created_at**  | DATETIME      | null                       |                                                      |      |
| **updated_at**  | DATETIME      | null                       |                                                      |      | 


### ont_devices

| Name                      | Type         | Settings                   | References                                               | Note |
| ------------------------- | ------------ | -------------------------- | -------------------------------------------------------- | ---- |
| **id**                    | BIGINT       | 🔑 PK, null, autoincrement |                                                          |      |
| **pon_port_id**           | BIGINT       | null                       | fk_ont_devices_pon_port_id_pon_ports                     |      |
| **distribution_point_id** | BIGINT       | null                       | fk_ont_devices_distribution_point_id_distribution_points |      |
| **equipment_id**          | BIGINT       | null, unique               | fk_ont_devices_equipment_id_equipment                    |      |
| **customer_id**           | BIGINT       | null                       | fk_ont_devices_customer_id_customers                     |      |
| **subscription_id**       | BIGINT       | null                       | fk_ont_devices_subscription_id_subscriptions             |      |
| **genieacs_device_id**    | VARCHAR(150) | null, unique               |                                                          |      |
| **serial_number**         | VARCHAR(150) | not null, unique           |                                                          |      |
| **mac_address**           | VARCHAR(50)  | null                       |                                                          |      |
| **model**                 | VARCHAR(100) | null                       |                                                          |      |
| **status**                | VARCHAR(30)  | not null, default: offline |                                                          |      |
| **last_seen_at**          | DATETIME     | null                       |                                                          |      |
| **created_at**            | DATETIME     | null                       |                                                          |      |
| **updated_at**            | DATETIME     | null                       |                                                          |      | 


### ip_pools

| Name              | Type         | Settings                   | References                            | Note |
| ----------------- | ------------ | -------------------------- | ------------------------------------- | ---- |
| **id**            | BIGINT       | 🔑 PK, null, autoincrement |                                       |      |
| **nas_device_id** | BIGINT       | null                       | fk_ip_pools_nas_device_id_nas_devices |      |
| **name**          | VARCHAR(100) | not null                   |                                       |      |
| **start_ip**      | VARCHAR(45)  | not null                   |                                       |      |
| **end_ip**        | VARCHAR(45)  | not null                   |                                       |      |
| **gateway**       | VARCHAR(45)  | null                       |                                       |      |
| **subnet_mask**   | VARCHAR(45)  | null                       |                                       |      |
| **status**        | VARCHAR(20)  | not null, default: active  |                                       |      |
| **created_at**    | DATETIME     | null                       |                                       |      |
| **updated_at**    | DATETIME     | null                       |                                       |      | 


### ip_addresses

| Name                | Type        | Settings                     | References                                    | Note |
| ------------------- | ----------- | ---------------------------- | --------------------------------------------- | ---- |
| **id**              | BIGINT      | 🔑 PK, null, autoincrement   |                                               |      |
| **ip_pool_id**      | BIGINT      | not null                     | fk_ip_addresses_ip_pool_id_ip_pools           |      |
| **subscription_id** | BIGINT      | null                         | fk_ip_addresses_subscription_id_subscriptions |      |
| **ont_device_id**   | BIGINT      | null                         | fk_ip_addresses_ont_device_id_ont_devices     |      |
| **ip_address**      | VARCHAR(45) | not null, unique             |                                               |      |
| **status**          | VARCHAR(20) | not null, default: available |                                               |      |
| **assigned_at**     | DATETIME    | null                         |                                               |      |
| **released_at**     | DATETIME    | null                         |                                               |      |
| **created_at**      | DATETIME    | null                         |                                               |      |
| **updated_at**      | DATETIME    | null                         |                                               |      | 


### radius_accounts

| Name                | Type         | Settings                   | References                                       | Note |
| ------------------- | ------------ | -------------------------- | ------------------------------------------------ | ---- |
| **id**              | BIGINT       | 🔑 PK, null, autoincrement |                                                  |      |
| **subscription_id** | BIGINT       | not null, unique           | fk_radius_accounts_subscription_id_subscriptions |      |
| **username**        | VARCHAR(150) | not null, unique           |                                                  |      |
| **password_hash**   | VARCHAR(255) | null                       |                                                  |      |
| **active_profile**  | VARCHAR(100) | null                       |                                                  |      |
| **service_type**    | VARCHAR(50)  | null                       |                                                  |      |
| **status**          | VARCHAR(20)  | not null, default: active  |                                                  |      |
| **created_at**      | DATETIME     | null                       |                                                  |      |
| **updated_at**      | DATETIME     | null                       |                                                  |      | 


### radius_sessions

| Name                   | Type         | Settings                   | References                                           | Note |
| ---------------------- | ------------ | -------------------------- | ---------------------------------------------------- | ---- |
| **id**                 | BIGINT       | 🔑 PK, null, autoincrement |                                                      |      |
| **radius_account_id**  | BIGINT       | not null                   | fk_radius_sessions_radius_account_id_radius_accounts |      |
| **nas_device_id**      | BIGINT       | not null                   | fk_radius_sessions_nas_device_id_nas_devices         |      |
| **session_id**         | VARCHAR(150) | not null                   |                                                      |      |
| **framed_ip**          | VARCHAR(45)  | null                       |                                                      |      |
| **calling_station_id** | VARCHAR(100) | null                       |                                                      |      |
| **started_at**         | DATETIME     | null                       |                                                      |      |
| **stopped_at**         | DATETIME     | null                       |                                                      |      |
| **terminate_cause**    | VARCHAR(100) | null                       |                                                      |      |
| **created_at**         | DATETIME     | null                       |                                                      |      | 


#### Indexes
| Name | Unique | Columns                   |
| ---- | ------ | ------------------------- |
|      | ✅      | nas_device_id, session_id |
### radius_accounting

| Name                  | Type        | Settings                   | References                                             | Note |
| --------------------- | ----------- | -------------------------- | ------------------------------------------------------ | ---- |
| **id**                | BIGINT      | 🔑 PK, null, autoincrement |                                                        |      |
| **radius_session_id** | BIGINT      | not null                   | fk_radius_accounting_radius_session_id_radius_sessions |      |
| **input_octets**      | BIGINT      | not null, default: 0       |                                                        |      |
| **output_octets**     | BIGINT      | not null, default: 0       |                                                        |      |
| **session_time**      | BIGINT      | not null, default: 0       |                                                        |      |
| **event_type**        | VARCHAR(50) | null                       |                                                        |      |
| **event_at**          | DATETIME    | null                       |                                                        |      |
| **raw_attributes**    | JSON        | null                       |                                                        |      |
| **created_at**        | DATETIME    | null                       |                                                        |      | 


### network_events

| Name            | Type         | Settings                   | References | Note |
| --------------- | ------------ | -------------------------- | ---------- | ---- |
| **id**          | BIGINT       | 🔑 PK, null, autoincrement |            |      |
| **device_type** | VARCHAR(50)  | not null                   |            |      |
| **device_id**   | BIGINT       | not null                   |            |      |
| **event_type**  | VARCHAR(100) | not null                   |            |      |
| **severity**    | VARCHAR(20)  | not null                   |            |      |
| **description** | TEXT         | null                       |            |      |
| **event_data**  | JSON         | null                       |            |      |
| **occurred_at** | DATETIME     | null                       |            |      |
| **created_at**  | DATETIME     | null                       |            |      | 


#### Indexes
| Name | Unique | Columns                             |
| ---- | ------ | ----------------------------------- |
|      |        | device_type, device_id, occurred_at |
### provisioning_jobs

| Name                | Type        | Settings                   | References                                         | Note |
| ------------------- | ----------- | -------------------------- | -------------------------------------------------- | ---- |
| **id**              | BIGINT      | 🔑 PK, null, autoincrement |                                                    |      |
| **subscription_id** | BIGINT      | not null                   | fk_provisioning_jobs_subscription_id_subscriptions |      |
| **ont_device_id**   | BIGINT      | null                       | fk_provisioning_jobs_ont_device_id_ont_devices     |      |
| **job_type**        | VARCHAR(50) | not null                   |                                                    |      |
| **status**          | VARCHAR(30) | not null, default: pending |                                                    |      |
| **requested_by**    | BIGINT      | null                       | fk_provisioning_jobs_requested_by_users            |      |
| **scheduled_at**    | DATETIME    | null                       |                                                    |      |
| **started_at**      | DATETIME    | null                       |                                                    |      |
| **completed_at**    | DATETIME    | null                       |                                                    |      |
| **error_message**   | TEXT        | null                       |                                                    |      |
| **created_at**      | DATETIME    | null                       |                                                    |      |
| **updated_at**      | DATETIME    | null                       |                                                    |      | 


### provisioning_logs

| Name                    | Type        | Settings                   | References                                                 | Note |
| ----------------------- | ----------- | -------------------------- | ---------------------------------------------------------- | ---- |
| **id**                  | BIGINT      | 🔑 PK, null, autoincrement |                                                            |      |
| **provisioning_job_id** | BIGINT      | not null                   | fk_provisioning_logs_provisioning_job_id_provisioning_jobs |      |
| **log_level**           | VARCHAR(20) | not null                   |                                                            |      |
| **message**             | TEXT        | not null                   |                                                            |      |
| **created_at**          | DATETIME    | null                       |                                                            |      | 


### device_configurations

| Name              | Type         | Settings                   | References                                         | Note |
| ----------------- | ------------ | -------------------------- | -------------------------------------------------- | ---- |
| **id**            | BIGINT       | 🔑 PK, null, autoincrement |                                                    |      |
| **ont_device_id** | BIGINT       | not null                   | fk_device_configurations_ont_device_id_ont_devices |      |
| **config_key**    | VARCHAR(150) | not null                   |                                                    |      |
| **config_value**  | TEXT         | null                       |                                                    |      |
| **version**       | INT          | not null, default: 1       |                                                    |      |
| **is_active**     | BOOLEAN      | not null, default: true    |                                                    |      |
| **created_at**    | DATETIME     | null                       |                                                    |      |
| **updated_at**    | DATETIME     | null                       |                                                    |      | 


#### Indexes
| Name | Unique | Columns                            |
| ---- | ------ | ---------------------------------- |
|      | ✅      | ont_device_id, config_key, version |
### device_config_logs

| Name                 | Type        | Settings                   | References                                                   | Note |
| -------------------- | ----------- | -------------------------- | ------------------------------------------------------------ | ---- |
| **id**               | BIGINT      | 🔑 PK, null, autoincrement |                                                              |      |
| **configuration_id** | BIGINT      | not null                   | fk_device_config_logs_configuration_id_device_configurations |      |
| **changed_by**       | BIGINT      | null                       | fk_device_config_logs_changed_by_users                       |      |
| **source**           | VARCHAR(30) | not null, default: manual  |                                                              |      |
| **old_value**        | TEXT        | null                       |                                                              |      |
| **new_value**        | TEXT        | null                       |                                                              |      |
| **change_reason**    | TEXT        | null                       |                                                              |      |
| **created_at**       | DATETIME    | null                       |                                                              |      | 


### integration_providers

| Name                     | Type         | Settings                   | References | Note |
| ------------------------ | ------------ | -------------------------- | ---------- | ---- |
| **id**                   | BIGINT       | 🔑 PK, null, autoincrement |            |      |
| **provider_name**        | VARCHAR(150) | not null                   |            |      |
| **provider_type**        | VARCHAR(50)  | not null                   |            |      |
| **base_url**             | VARCHAR(500) | null                       |            |      |
| **configuration**        | JSON         | null                       |            |      |
| **credential_reference** | VARCHAR(255) | null                       |            |      |
| **status**               | VARCHAR(20)  | not null, default: active  |            |      |
| **created_at**           | DATETIME     | null                       |            |      |
| **updated_at**           | DATETIME     | null                       |            |      | 


### webhook_events

| Name                  | Type         | Settings                   | References                                          | Note |
| --------------------- | ------------ | -------------------------- | --------------------------------------------------- | ---- |
| **id**                | BIGINT       | 🔑 PK, null, autoincrement |                                                     |      |
| **provider_id**       | BIGINT       | not null                   | fk_webhook_events_provider_id_integration_providers |      |
| **event_id**          | VARCHAR(150) | null                       |                                                     |      |
| **event_type**        | VARCHAR(100) | null                       |                                                     |      |
| **payload**           | JSON         | null                       |                                                     |      |
| **processing_status** | VARCHAR(30)  | not null, default: pending |                                                     |      |
| **received_at**       | DATETIME     | null                       |                                                     |      |
| **processed_at**      | DATETIME     | null                       |                                                     |      |
| **created_at**        | DATETIME     | null                       |                                                     |      | 


#### Indexes
| Name | Unique | Columns               |
| ---- | ------ | --------------------- |
|      | ✅      | provider_id, event_id |
### notifications

| Name            | Type         | Settings                   | References                             | Note |
| --------------- | ------------ | -------------------------- | -------------------------------------- | ---- |
| **id**          | BIGINT       | 🔑 PK, null, autoincrement |                                        |      |
| **user_id**     | BIGINT       | null                       | fk_notifications_user_id_users         |      |
| **customer_id** | BIGINT       | null                       | fk_notifications_customer_id_customers |      |
| **channel**     | VARCHAR(30)  | not null                   |                                        |      |
| **destination** | VARCHAR(255) | not null                   |                                        |      |
| **subject**     | VARCHAR(255) | null                       |                                        |      |
| **message**     | TEXT         | not null                   |                                        |      |
| **status**      | VARCHAR(30)  | not null, default: pending |                                        |      |
| **sent_at**     | DATETIME     | null                       |                                        |      |
| **created_at**  | DATETIME     | null                       |                                        |      |
| **updated_at**  | DATETIME     | null                       |                                        |      | 


## Relationships

- **user_roles to users**: many_to_one
- **user_roles to roles**: many_to_one
- **role_permissions to roles**: many_to_one
- **role_permissions to permissions**: many_to_one
- **user_sessions to users**: many_to_one
- **auth_tokens to users**: many_to_one
- **customers to users**: many_to_one
- **customers to partners**: many_to_one
- **customer_contacts to customers**: many_to_one
- **customer_addresses to customers**: many_to_one
- **leads to users**: many_to_one
- **leads to partners**: many_to_one
- **leads to customers**: many_to_one
- **sales_activities to leads**: many_to_one
- **sales_activities to customers**: many_to_one
- **sales_activities to users**: many_to_one
- **subscriptions to customers**: many_to_one
- **subscriptions to service_plans**: many_to_one
- **subscriptions to customer_addresses**: many_to_one
- **subscriptions to distribution_points**: many_to_one
- **subscriptions to partners**: many_to_one
- **subscription_status_histories to subscriptions**: many_to_one
- **subscription_status_histories to users**: many_to_one
- **invoices to customers**: many_to_one
- **invoices to subscriptions**: many_to_one
- **invoices to billing_cycles**: many_to_one
- **invoice_items to invoices**: many_to_one
- **payment_methods to integration_providers**: many_to_one
- **payments to invoices**: many_to_one
- **payments to payment_methods**: many_to_one
- **payments to users**: many_to_one
- **payments to users**: many_to_one
- **payment_transactions to payments**: many_to_one
- **payment_transactions to integration_providers**: many_to_one
- **tickets to customers**: many_to_one
- **tickets to subscriptions**: many_to_one
- **tickets to ticket_categories**: many_to_one
- **tickets to users**: many_to_one
- **ticket_messages to tickets**: many_to_one
- **ticket_messages to users**: many_to_one
- **ticket_assignments to tickets**: many_to_one
- **ticket_assignments to users**: many_to_one
- **ticket_assignments to users**: many_to_one
- **ticket_attachments to tickets**: many_to_one
- **ticket_attachments to ticket_messages**: many_to_one
- **work_orders to tickets**: many_to_one
- **work_orders to subscriptions**: many_to_one
- **work_orders to users**: many_to_one
- **work_orders to partners**: many_to_one
- **work_order_materials to work_orders**: many_to_one
- **work_order_materials to products**: many_to_one
- **work_order_materials to equipment**: many_to_one
- **products to product_categories**: many_to_one
- **inventory_stocks to products**: many_to_one
- **inventory_stocks to warehouses**: many_to_one
- **stock_movements to products**: many_to_one
- **stock_movements to warehouses**: many_to_one
- **stock_movements to users**: many_to_one
- **equipment to products**: many_to_one
- **equipment to warehouses**: many_to_one
- **equipment_assignments to equipment**: many_to_one
- **equipment_assignments to customers**: many_to_one
- **equipment_assignments to users**: many_to_one
- **equipment_assignments to network_sites**: many_to_one
- **nas_devices to network_sites**: many_to_one
- **nas_devices to equipment**: many_to_one
- **olt_devices to network_sites**: many_to_one
- **olt_devices to equipment**: many_to_one
- **pon_ports to olt_devices**: many_to_one
- **distribution_points to distribution_points**: many_to_one
- **distribution_points to pon_ports**: many_to_one
- **ont_devices to pon_ports**: many_to_one
- **ont_devices to distribution_points**: many_to_one
- **ont_devices to equipment**: many_to_one
- **ont_devices to customers**: many_to_one
- **ont_devices to subscriptions**: many_to_one
- **ip_pools to nas_devices**: many_to_one
- **ip_addresses to ip_pools**: many_to_one
- **ip_addresses to subscriptions**: many_to_one
- **ip_addresses to ont_devices**: many_to_one
- **radius_accounts to subscriptions**: many_to_one
- **radius_sessions to radius_accounts**: many_to_one
- **radius_sessions to nas_devices**: many_to_one
- **radius_accounting to radius_sessions**: many_to_one
- **provisioning_jobs to subscriptions**: many_to_one
- **provisioning_jobs to ont_devices**: many_to_one
- **provisioning_jobs to users**: many_to_one
- **provisioning_logs to provisioning_jobs**: many_to_one
- **device_configurations to ont_devices**: many_to_one
- **device_config_logs to device_configurations**: many_to_one
- **device_config_logs to users**: many_to_one
- **webhook_events to integration_providers**: many_to_one
- **notifications to users**: many_to_one
- **notifications to customers**: many_to_one

## Database Diagram

```mermaid
erDiagram
	user_roles }o--|| users : references
	user_roles }o--|| roles : references
	role_permissions }o--|| roles : references
	role_permissions }o--|| permissions : references
	user_sessions }o--|| users : references
	auth_tokens }o--|| users : references
	customers }o--|| users : references
	customers }o--|| partners : references
	customer_contacts }o--|| customers : references
	customer_addresses }o--|| customers : references
	leads }o--|| users : references
	leads }o--|| partners : references
	leads }o--|| customers : references
	sales_activities }o--|| leads : references
	sales_activities }o--|| customers : references
	sales_activities }o--|| users : references
	subscriptions }o--|| customers : references
	subscriptions }o--|| service_plans : references
	subscriptions }o--|| customer_addresses : references
	subscriptions }o--|| distribution_points : references
	subscriptions }o--|| partners : references
	subscription_status_histories }o--|| subscriptions : references
	subscription_status_histories }o--|| users : references
	invoices }o--|| customers : references
	invoices }o--|| subscriptions : references
	invoices }o--|| billing_cycles : references
	invoice_items }o--|| invoices : references
	payment_methods }o--|| integration_providers : references
	payments }o--|| invoices : references
	payments }o--|| payment_methods : references
	payments }o--|| users : references
	payments }o--|| users : references
	payment_transactions }o--|| payments : references
	payment_transactions }o--|| integration_providers : references
	tickets }o--|| customers : references
	tickets }o--|| subscriptions : references
	tickets }o--|| ticket_categories : references
	tickets }o--|| users : references
	ticket_messages }o--|| tickets : references
	ticket_messages }o--|| users : references
	ticket_assignments }o--|| tickets : references
	ticket_assignments }o--|| users : references
	ticket_assignments }o--|| users : references
	ticket_attachments }o--|| tickets : references
	ticket_attachments }o--|| ticket_messages : references
	work_orders }o--|| tickets : references
	work_orders }o--|| subscriptions : references
	work_orders }o--|| users : references
	work_orders }o--|| partners : references
	work_order_materials }o--|| work_orders : references
	work_order_materials }o--|| products : references
	work_order_materials }o--|| equipment : references
	products }o--|| product_categories : references
	inventory_stocks }o--|| products : references
	inventory_stocks }o--|| warehouses : references
	stock_movements }o--|| products : references
	stock_movements }o--|| warehouses : references
	stock_movements }o--|| users : references
	equipment }o--|| products : references
	equipment }o--|| warehouses : references
	equipment_assignments }o--|| equipment : references
	equipment_assignments }o--|| customers : references
	equipment_assignments }o--|| users : references
	equipment_assignments }o--|| network_sites : references
	nas_devices }o--|| network_sites : references
	nas_devices }o--|| equipment : references
	olt_devices }o--|| network_sites : references
	olt_devices }o--|| equipment : references
	pon_ports }o--|| olt_devices : references
	distribution_points }o--|| distribution_points : references
	distribution_points }o--|| pon_ports : references
	ont_devices }o--|| pon_ports : references
	ont_devices }o--|| distribution_points : references
	ont_devices }o--|| equipment : references
	ont_devices }o--|| customers : references
	ont_devices }o--|| subscriptions : references
	ip_pools }o--|| nas_devices : references
	ip_addresses }o--|| ip_pools : references
	ip_addresses }o--|| subscriptions : references
	ip_addresses }o--|| ont_devices : references
	radius_accounts }o--|| subscriptions : references
	radius_sessions }o--|| radius_accounts : references
	radius_sessions }o--|| nas_devices : references
	radius_accounting }o--|| radius_sessions : references
	provisioning_jobs }o--|| subscriptions : references
	provisioning_jobs }o--|| ont_devices : references
	provisioning_jobs }o--|| users : references
	provisioning_logs }o--|| provisioning_jobs : references
	device_configurations }o--|| ont_devices : references
	device_config_logs }o--|| device_configurations : references
	device_config_logs }o--|| users : references
	webhook_events }o--|| integration_providers : references
	notifications }o--|| users : references
	notifications }o--|| customers : references

	users {
		BIGINT id
		VARCHAR(150) name
		VARCHAR(150) email
		VARCHAR(255) password
		VARCHAR(30) phone
		VARCHAR(20) status
		DATETIME email_verified_at
		DATETIME phone_verified_at
		VARCHAR(100) remember_token
		DATETIME created_at
		DATETIME updated_at
	}

	roles {
		BIGINT id
		VARCHAR(100) name
		VARCHAR(100) slug
		TEXT description
		DATETIME created_at
		DATETIME updated_at
	}

	permissions {
		BIGINT id
		VARCHAR(100) name
		VARCHAR(150) slug
		TEXT description
		DATETIME created_at
		DATETIME updated_at
	}

	user_roles {
		BIGINT user_id
		BIGINT role_id
		DATETIME assigned_at
	}

	role_permissions {
		BIGINT role_id
		BIGINT permission_id
	}

	user_sessions {
		BIGINT id
		BIGINT user_id
		VARCHAR(255) token_hash
		VARCHAR(45) ip_address
		TEXT user_agent
		DATETIME last_activity
		DATETIME expires_at
		DATETIME created_at
	}

	auth_tokens {
		BIGINT id
		BIGINT user_id
		VARCHAR(30) token_type
		VARCHAR(255) token_hash
		DATETIME expires_at
		DATETIME used_at
		DATETIME created_at
	}

	partners {
		BIGINT id
		VARCHAR(50) partner_code
		VARCHAR(150) name
		VARCHAR(30) partner_type
		VARCHAR(30) phone
		VARCHAR(150) email
		VARCHAR(20) commission_type
		DECIMAL(15,2) commission_value
		VARCHAR(20) status
		TEXT notes
		DATETIME created_at
		DATETIME updated_at
	}

	customers {
		BIGINT id
		BIGINT user_id
		BIGINT partner_id
		VARCHAR(50) customer_code
		VARCHAR(150) name
		VARCHAR(30) customer_type
		VARCHAR(100) identity_no
		VARCHAR(50) tax_no
		VARCHAR(150) email
		VARCHAR(30) phone
		DECIMAL(15,2) credit_balance
		VARCHAR(30) status
		TEXT notes
		DATETIME created_at
		DATETIME updated_at
		DATETIME deleted_at
	}

	customer_contacts {
		BIGINT id
		BIGINT customer_id
		VARCHAR(30) contact_type
		VARCHAR(255) contact_value
		BOOLEAN is_primary
		DATETIME created_at
		DATETIME updated_at
	}

	customer_addresses {
		BIGINT id
		BIGINT customer_id
		VARCHAR(100) label
		VARCHAR(150) recipient_name
		TEXT address_line
		VARCHAR(100) village
		VARCHAR(100) district
		VARCHAR(100) city
		VARCHAR(100) province
		VARCHAR(20) postal_code
		DECIMAL(10,7) latitude
		DECIMAL(10,7) longitude
		BOOLEAN is_primary
		DATETIME created_at
		DATETIME updated_at
	}

	leads {
		BIGINT id
		VARCHAR(50) lead_code
		VARCHAR(150) name
		VARCHAR(30) phone
		VARCHAR(150) email
		VARCHAR(50) source
		VARCHAR(30) status
		BIGINT assigned_sales_id
		BIGINT partner_id
		BIGINT converted_customer_id
		TEXT notes
		DATETIME created_at
		DATETIME updated_at
	}

	sales_activities {
		BIGINT id
		BIGINT lead_id
		BIGINT customer_id
		BIGINT user_id
		VARCHAR(50) activity_type
		VARCHAR(200) subject
		TEXT notes
		DATETIME next_follow_up_at
		DATETIME created_at
	}

	service_plans {
		BIGINT id
		VARCHAR(50) plan_code
		VARCHAR(150) name
		TEXT description
		DECIMAL(10,2) speed_down_mbps
		DECIMAL(10,2) speed_up_mbps
		VARCHAR(100) radius_profile
		VARCHAR(100) isolated_radius_profile
		DECIMAL(15,2) price
		BOOLEAN tax_included
		INT billing_cycle_days
		INT grace_period_days
		VARCHAR(20) status
		DATETIME created_at
		DATETIME updated_at
	}

	subscriptions {
		BIGINT id
		VARCHAR(50) subscription_code
		BIGINT customer_id
		BIGINT service_plan_id
		BIGINT service_address_id
		BIGINT distribution_point_id
		BIGINT partner_id
		VARCHAR(30) status
		DATE start_date
		DATE end_date
		DATETIME next_billing_at
		DATETIME suspended_at
		DECIMAL(15,2) installation_fee
		TEXT notes
		DATETIME created_at
		DATETIME updated_at
	}

	subscription_status_histories {
		BIGINT id
		BIGINT subscription_id
		VARCHAR(30) old_status
		VARCHAR(30) new_status
		BIGINT changed_by
		TEXT reason
		DATETIME created_at
	}

	billing_cycles {
		BIGINT id
		VARCHAR(100) name
		DATE period_start
		DATE period_end
		INT due_day
		DATETIME created_at
		DATETIME updated_at
	}

	invoices {
		BIGINT id
		VARCHAR(100) invoice_number
		BIGINT customer_id
		BIGINT subscription_id
		BIGINT billing_cycle_id
		DATE issue_date
		DATE due_date
		DECIMAL(15,2) subtotal
		DECIMAL(15,2) tax_amount
		DECIMAL(15,2) discount_amount
		DECIMAL(15,2) credit_applied
		DECIMAL(15,2) total
		DECIMAL(15,2) paid_amount
		VARCHAR(30) status
		DATETIME created_at
		DATETIME updated_at
	}

	invoice_items {
		BIGINT id
		BIGINT invoice_id
		VARCHAR(30) item_type
		VARCHAR(50) reference_type
		BIGINT reference_id
		VARCHAR(255) description
		DECIMAL(12,2) quantity
		DECIMAL(15,2) unit_price
		DECIMAL(15,2) total
		DATETIME created_at
	}

	payment_methods {
		BIGINT id
		BIGINT provider_id
		VARCHAR(50) code
		VARCHAR(100) name
		VARCHAR(30) type
		VARCHAR(20) status
		DATETIME created_at
		DATETIME updated_at
	}

	payments {
		BIGINT id
		BIGINT invoice_id
		BIGINT payment_method_id
		BIGINT collected_by
		BIGINT verified_by
		VARCHAR(150) payment_reference
		DECIMAL(15,2) amount
		DATETIME paid_at
		DATETIME verified_at
		VARCHAR(30) status
		TEXT notes
		DATETIME created_at
		DATETIME updated_at
	}

	payment_transactions {
		BIGINT id
		BIGINT payment_id
		BIGINT provider_id
		VARCHAR(150) external_transaction_id
		VARCHAR(50) transaction_type
		JSON request_payload
		JSON response_payload
		VARCHAR(30) status
		DATETIME created_at
		DATETIME updated_at
	}

	ticket_categories {
		BIGINT id
		VARCHAR(100) name
		TEXT description
		DATETIME created_at
	}

	tickets {
		BIGINT id
		VARCHAR(100) ticket_number
		BIGINT customer_id
		BIGINT subscription_id
		BIGINT category_id
		BIGINT created_by
		VARCHAR(200) subject
		TEXT description
		VARCHAR(20) priority
		VARCHAR(30) status
		DATETIME resolved_at
		DATETIME created_at
		DATETIME updated_at
	}

	ticket_messages {
		BIGINT id
		BIGINT ticket_id
		BIGINT user_id
		VARCHAR(20) sender_type
		TEXT message
		BOOLEAN is_internal
		DATETIME created_at
	}

	ticket_assignments {
		BIGINT id
		BIGINT ticket_id
		BIGINT assigned_to
		BIGINT assigned_by
		DATETIME assigned_at
		DATETIME unassigned_at
	}

	ticket_attachments {
		BIGINT id
		BIGINT ticket_id
		BIGINT message_id
		VARCHAR(255) file_name
		VARCHAR(500) file_path
		VARCHAR(100) mime_type
		BIGINT file_size
		DATETIME created_at
	}

	work_orders {
		BIGINT id
		BIGINT ticket_id
		BIGINT subscription_id
		BIGINT assigned_to
		BIGINT partner_id
		VARCHAR(100) work_order_number
		TEXT description
		VARCHAR(30) status
		DATETIME scheduled_at
		DATETIME started_at
		DATETIME completed_at
		TEXT result_notes
		DATETIME created_at
		DATETIME updated_at
	}

	work_order_materials {
		BIGINT id
		BIGINT work_order_id
		BIGINT product_id
		BIGINT equipment_id
		DECIMAL(12,2) quantity
		TEXT notes
		DATETIME created_at
	}

	product_categories {
		BIGINT id
		VARCHAR(100) name
		TEXT description
		DATETIME created_at
		DATETIME updated_at
	}

	products {
		BIGINT id
		BIGINT category_id
		VARCHAR(100) sku
		VARCHAR(150) name
		TEXT description
		VARCHAR(30) unit
		BOOLEAN is_serialized
		DECIMAL(15,2) purchase_price
		VARCHAR(20) status
		DATETIME created_at
		DATETIME updated_at
	}

	warehouses {
		BIGINT id
		VARCHAR(150) name
		TEXT address
		VARCHAR(20) status
		DATETIME created_at
		DATETIME updated_at
	}

	inventory_stocks {
		BIGINT id
		BIGINT product_id
		BIGINT warehouse_id
		DECIMAL(12,2) quantity
		DATETIME updated_at
	}

	stock_movements {
		BIGINT id
		BIGINT product_id
		BIGINT warehouse_id
		VARCHAR(30) movement_type
		DECIMAL(12,2) quantity
		VARCHAR(50) reference_type
		BIGINT reference_id
		TEXT notes
		BIGINT created_by
		DATETIME created_at
	}

	equipment {
		BIGINT id
		BIGINT product_id
		BIGINT warehouse_id
		VARCHAR(150) serial_number
		VARCHAR(50) mac_address
		VARCHAR(30) status
		DATE purchase_date
		DATE warranty_until
		DATETIME created_at
		DATETIME updated_at
	}

	equipment_assignments {
		BIGINT id
		BIGINT equipment_id
		BIGINT customer_id
		BIGINT user_id
		BIGINT network_site_id
		DATETIME assigned_at
		DATETIME returned_at
		TEXT notes
		DATETIME created_at
	}

	network_sites {
		BIGINT id
		VARCHAR(50) site_code
		VARCHAR(150) name
		TEXT address
		DECIMAL(10,7) latitude
		DECIMAL(10,7) longitude
		VARCHAR(20) status
		DATETIME created_at
		DATETIME updated_at
	}

	nas_devices {
		BIGINT id
		BIGINT network_site_id
		BIGINT equipment_id
		VARCHAR(150) name
		VARCHAR(45) ip_address
		VARCHAR(100) vendor
		VARCHAR(255) secret_reference
		VARCHAR(20) status
		DATETIME created_at
		DATETIME updated_at
	}

	olt_devices {
		BIGINT id
		BIGINT network_site_id
		BIGINT equipment_id
		VARCHAR(150) name
		VARCHAR(100) vendor
		VARCHAR(100) model
		VARCHAR(45) management_ip
		VARCHAR(20) status
		DATETIME created_at
		DATETIME updated_at
	}

	pon_ports {
		BIGINT id
		BIGINT olt_device_id
		VARCHAR(50) port_number
		VARCHAR(30) technology
		VARCHAR(20) status
		DATETIME created_at
	}

	distribution_points {
		BIGINT id
		VARCHAR(50) code
		VARCHAR(150) name
		VARCHAR(20) point_type
		BIGINT parent_id
		BIGINT pon_port_id
		TEXT address
		DECIMAL(10,7) latitude
		DECIMAL(10,7) longitude
		INT total_ports
		INT used_ports
		VARCHAR(20) status
		DATETIME created_at
		DATETIME updated_at
	}

	ont_devices {
		BIGINT id
		BIGINT pon_port_id
		BIGINT distribution_point_id
		BIGINT equipment_id
		BIGINT customer_id
		BIGINT subscription_id
		VARCHAR(150) genieacs_device_id
		VARCHAR(150) serial_number
		VARCHAR(50) mac_address
		VARCHAR(100) model
		VARCHAR(30) status
		DATETIME last_seen_at
		DATETIME created_at
		DATETIME updated_at
	}

	ip_pools {
		BIGINT id
		BIGINT nas_device_id
		VARCHAR(100) name
		VARCHAR(45) start_ip
		VARCHAR(45) end_ip
		VARCHAR(45) gateway
		VARCHAR(45) subnet_mask
		VARCHAR(20) status
		DATETIME created_at
		DATETIME updated_at
	}

	ip_addresses {
		BIGINT id
		BIGINT ip_pool_id
		BIGINT subscription_id
		BIGINT ont_device_id
		VARCHAR(45) ip_address
		VARCHAR(20) status
		DATETIME assigned_at
		DATETIME released_at
		DATETIME created_at
		DATETIME updated_at
	}

	radius_accounts {
		BIGINT id
		BIGINT subscription_id
		VARCHAR(150) username
		VARCHAR(255) password_hash
		VARCHAR(100) active_profile
		VARCHAR(50) service_type
		VARCHAR(20) status
		DATETIME created_at
		DATETIME updated_at
	}

	radius_sessions {
		BIGINT id
		BIGINT radius_account_id
		BIGINT nas_device_id
		VARCHAR(150) session_id
		VARCHAR(45) framed_ip
		VARCHAR(100) calling_station_id
		DATETIME started_at
		DATETIME stopped_at
		VARCHAR(100) terminate_cause
		DATETIME created_at
	}

	radius_accounting {
		BIGINT id
		BIGINT radius_session_id
		BIGINT input_octets
		BIGINT output_octets
		BIGINT session_time
		VARCHAR(50) event_type
		DATETIME event_at
		JSON raw_attributes
		DATETIME created_at
	}

	network_events {
		BIGINT id
		VARCHAR(50) device_type
		BIGINT device_id
		VARCHAR(100) event_type
		VARCHAR(20) severity
		TEXT description
		JSON event_data
		DATETIME occurred_at
		DATETIME created_at
	}

	provisioning_jobs {
		BIGINT id
		BIGINT subscription_id
		BIGINT ont_device_id
		VARCHAR(50) job_type
		VARCHAR(30) status
		BIGINT requested_by
		DATETIME scheduled_at
		DATETIME started_at
		DATETIME completed_at
		TEXT error_message
		DATETIME created_at
		DATETIME updated_at
	}

	provisioning_logs {
		BIGINT id
		BIGINT provisioning_job_id
		VARCHAR(20) log_level
		TEXT message
		DATETIME created_at
	}

	device_configurations {
		BIGINT id
		BIGINT ont_device_id
		VARCHAR(150) config_key
		TEXT config_value
		INT version
		BOOLEAN is_active
		DATETIME created_at
		DATETIME updated_at
	}

	device_config_logs {
		BIGINT id
		BIGINT configuration_id
		BIGINT changed_by
		VARCHAR(30) source
		TEXT old_value
		TEXT new_value
		TEXT change_reason
		DATETIME created_at
	}

	integration_providers {
		BIGINT id
		VARCHAR(150) provider_name
		VARCHAR(50) provider_type
		VARCHAR(500) base_url
		JSON configuration
		VARCHAR(255) credential_reference
		VARCHAR(20) status
		DATETIME created_at
		DATETIME updated_at
	}

	webhook_events {
		BIGINT id
		BIGINT provider_id
		VARCHAR(150) event_id
		VARCHAR(100) event_type
		JSON payload
		VARCHAR(30) processing_status
		DATETIME received_at
		DATETIME processed_at
		DATETIME created_at
	}

	notifications {
		BIGINT id
		BIGINT user_id
		BIGINT customer_id
		VARCHAR(30) channel
		VARCHAR(255) destination
		VARCHAR(255) subject
		TEXT message
		VARCHAR(30) status
		DATETIME sent_at
		DATETIME created_at
		DATETIME updated_at
	}
```