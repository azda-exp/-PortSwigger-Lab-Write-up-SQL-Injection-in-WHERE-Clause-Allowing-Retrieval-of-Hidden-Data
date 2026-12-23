# -PortSwigger-Lab-Write-up-SQL-Injection-in-WHERE-Clause-Allowing-Retrieval-of-Hidden-Data
![PortSwigger](https://img.shields.io/badge/PortSwigger-Web%20Security%20Academy-orange?style=flat-square)
![Vulnerability](https://img.shields.io/badge/Vulnerability-SQL%20Injection-red?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Solved-success?style=flat-square)

---

## Overview

This repository documents the solution and technical breakdown for the PortSwigger Web Security Academy lab: **"SQL injection vulnerability in WHERE clause allowing retrieval of hidden data"**.

The application represents an e-commerce catalog where a product category filter is vulnerable to SQL injection. Under normal operation, only released products (`released = 1`) are visible to users. The objective of this lab is to bypass the category and release constraints to retrieve all hidden (unreleased) products from the database.

---

## Vulnerability Analysis

When a user selects a category (such as `Gifts`), the front-end sends an HTTP GET request to the `/filter` endpoint:
```http
GET /filter?category=Gifts HTTP/1.1
Host: <target-id>.web-security-academy.net

On the backend, user input is directly concatenated into a dynamic SQL query without parameterization:

        

sql

SELECT * FROM products WHERE category = 'Gifts' AND released = 1

Flaws:

    Dynamic String Concatenation: Untrusted user input from category is placed straight into the SQL statement without input sanitization or prepared statements.
    Hardcoded Visibility Constraint: The condition AND released = 1 enforces business logic that can be bypassed if the query structure is broken.

Exploitation
Applied Payload

Append the injection string directly to the category query parameter in the URL:

        

text

https://<target-id>.web-security-academy.net/filter?category=Gifts'+OR+1=1--

Payload Breakdown
Component 	Function
Gifts 	The original intended input string.
' 	Closes the open single quote in the application’s SQL statement early.
+ 	URL-encoded representation of a space character (%20), required to separate SQL tokens.
OR 	Logical operator that introduces an alternate evaluation condition.
1=1 	A tautology (always evaluates to TRUE), making the entire WHERE clause evaluate to true for every single row.
-- 	SQL line-comment indicator; comments out the rest of the backend query line.
Resulting Backend Query

        

sql

SELECT * FROM products WHERE category = 'Gifts' OR 1=1 --' AND released = 1

Because -- comments out everything following 1=1, the trailing ' AND released = 1 condition is completely ignored by the database engine. Since 1=1 is unconditionally true, every record in the products table—both released and unreleased—is returned in the HTTP response.
Result

    All hidden/unreleased products are rendered on the store page.
    The lab state updates to Solved.

Remediation

To remediate this vulnerability, dynamic SQL concatenation must be replaced with Parameterized Queries (Prepared Statements). When using prepared statements, the database engine treats user input strictly as literal data rather than executable SQL syntax.
Secure Implementation Example (PHP PDO)

        

php

$stmt = $pdo->prepare('SELECT * FROM products WHERE category = :category AND released = 1');
$stmt->execute(['category' => $_GET['category']]);
$products = $stmt->fetchAll();

Disclaimer

This write-up is intended solely for educational purposes and authorized security research within the PortSwigger Web Security Academy environment. Testing or attacking systems without explicit prior permission is strictly unauthorized and illegal.
