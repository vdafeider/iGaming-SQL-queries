# iGaming SQL queries

## Data
### Table users:
user_id — unique user identifier (PRIMARY KEY)
registration_date — registration date
country — user’s country
device — device type (mobile / desktop)

### Table transactions:
transaction_id — unique transaction identifier (PRIMARY KEY)
user_id — user identifier (FOREIGN KEY → users.user_id)
transaction_date — transaction date
amount — transaction amount
type — transaction type (deposit / withdrawal)

## Tasks
1. For each country, calculate:
the number of registered users
the number of users who made at least one deposit
the total deposit amount
the share of paying users among all users
Sort the result by total deposit amount in descending order. Preferably implement this in a single SQL query or using a CTE.

2. Calculate D1 retention.
A user is considered retained if they make any transaction on the day after registration.
You need to obtain:
total number of users
number of users who returned on D1
retention value (as a fraction or percentage)

3. Calculate ARPU and ARPPU.
ARPU (Average Revenue Per User) — average revenue per active user.
In this task:
ARPU = total deposit amount / number of users who had transactions
ARPPU (Average Revenue Per Paying User) — average revenue per paying user.
ARPPU = total deposit amount / number of users who made at least one deposit

4. Find the top user by country.
For each country, find the user with the maximum total deposit amount and return that amount.
If there are multiple such users, you may return any of them.
