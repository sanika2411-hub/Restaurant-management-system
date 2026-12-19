# Project Name 
# Restaurant-management-system
## Introduction
The Restaurant management system is a software application designed to manage restaurant activities easily and efficiently.
### Stakeholders
1. Restaurant Owner
2. Restaurant Admin
3. Customer
4. Restaurant Manager
5. Kitchen Staff
6. Delivery Staff
## User Stories
| ID | User Story |
|--|--|
| US-01 | As a Customer, I want to search annd filter food items, so that i can easily find food i need. |
| US-02 | As a Customer i want to add and remove food item from my shopping cart. |
| US-03 | As a Customer I want to make secure online payments. |
| US-04 | As a Restaurant Admin, I want to add edit and delete food items so that i can manage the food menu.
| US-05 | As a Customer I want to give food ratings. |
| US-06 | As a Customer I Want to request Order cancellation and refunds. |
|--|--|
## Acceptance Criteria (Given-When-Then)
### US-01:Search and Filter Food Items
**Given:**A Customer is on the restaurant homepage.
**When:**The Customer enters a food item name in the search box.
**Then:**The system displays matching food items.

### US-02:Shopping Cart Management 
**Given:**A Customer is viewing an available food item.
**When:**The Customer clicks the add to cart button.
**Then:**The food items is added to cart and cart count is updated.

### US-03:Online Paymnet
**Given:**A Customer has added food items to cart.
**When:**The Customer selects a payment method and completes the payment.
**Then:**The system confirms order.

### US-04:Order Tracking
**Given:**A Customer has successfully placed an order.
**When:**The Customer opens the my orders page.
**Then:**The system displays the current order status and expected delivery time.

### US-05:Manage food menu
**Given:**A Restaurant admin s logged into admin dashboard
**When:**The Customer enters a food item name in the search box.
**Then:**The system displays matching food items.

### US-06:Low-Stock alerts 
**Given:**A food ingredient has a minimum stock limit of 5 units.
**When:**The ingredient stock becomes less than 5 units
**Then:**The system sends low-stock notification to restaurant admin.

### Definition of Ready(DoR)
-Description is clear.
-Acceptance criteria are defined.
-Story is estimated.
-Dependence are identified.

### Definition of Done(DoD)
-Coding is completed
-code is reviewed.
-Unit testing is completed.
-quality esting is passed

