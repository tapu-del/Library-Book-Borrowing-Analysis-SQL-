# Library-Book-Borrowing-Analysis-SQL-## Tools
PostgreSQL, pgAdmin, AI-assisted query writing

## What this project does
Analyzes library book borrowing — borrow counts by status, category breakdown, average borrow days, borrow speed flag, and top borrowed books.

## The 5 Queries
1. Total borrows by return_status
2. Total borrows by category
3. Average borrow_days by category (Returned only)
4. Fast / Normal / Slow flag (CASE WHEN)
5. Top 3 books borrowed (RANK window function)

## Insights
- Returned, Not Returned, and Late statuses tracked
- Fiction, Science, History, Business categories compared
- Borrow speed flagged as Fast (<=3 days), Normal (<=5 days), Slow (>5 days)
- Top 3 books ranked by borrow count
