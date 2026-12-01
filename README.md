# SU Marketplace and Collaborative Platform

A safe, university-community marketplace for second-hand trading at Syracuse University, with a collaborative space for students to exchange ideas and information.

Course project for **IST 659: Database Administration Concepts and Database Management**, Syracuse University — December 2023.

## What it does

Students and faculty move frequently, creating constant demand and supply for second-hand goods. Existing platforms were too broad or lacked safety measures for a university community. This platform provides a tailored alternative:

1. **Efficient second-hand trading** — streamline buying and selling among university members.
2. **Safe and reliable trading** — a trusted, university-community environment for transactions.
3. **Community engagement** — trading plus social interaction and collaboration among students.

## How it works

### Database

Relational database with five core tables:

| Table | Primary key | Notes |
| --- | --- | --- |
| `users` | `user_id` | Unique `user_suid`, `user_email` |
| `orders` | `order_id` | FK `order_user_id` |
| `reviews` | `review_id` | FKs `review_for_user_id`, `review_by_user_id` |
| `products` | `product_id` | FKs `product_category_id`, `product_user_id` |
| `categories` | `category_id` | Unique `category_name` |

Key database logic:

- **Purchase stored procedure** — checks the buyer's balance first. If the balance is insufficient, the transaction rolls back with an "Insufficient Balance" message. Otherwise the product price is deducted from the buyer, added to the seller, a "Purchase successful" message is shown, and the product is removed from `products` (sold and delisted). Any error rolls the transaction back.
- **Top 5 highest-priced items view** — shows the top 5 highest-priced items.
- **User order history view** — shows a user's buying and selling history.

### Power Apps

Working app screens include:

- Login / login fail
- Main menu
- Product list, categorical sorting, product detail
- Add product
- Contact user
- User history, user sales history
- Review user

Demo video: https://video.syr.edu/media/t/1_wehpgc8i

## Tech stack

- SQL — schema, Up/Down scripts, stored procedures, views, sample data
- Microsoft Power Apps — front-end application

## Project structure

```
.
├── README.md
├── docs/
│   └── IST_659_Final_Project_Report.docx  # original final report (to be added)
├── sql/            # Up/Down scripts, stored procedures, views (to be added)
└── powerapps/      # Power Apps export (.msapp) and screenshots (to be added)
```

> Note: The `sql/` and `powerapps/` folders are placeholders for now. The original SQL files and Power Apps export will be added when located.

## My contributions — Eric Lee

- Logical data model
- SQL Up/Down scripts
- Data generation and insertion
- Power Apps development
- Project documentation

## Team

Team **Query Crew** — IST 659 final project, Syracuse University.

- Anish Kumar
- Eric Lee
- Komal Sharma

## Original report

`docs/IST_659_Final_Project_Report.docx` — "SU Marketplace and Collaborative Platform", December 10, 2023.
