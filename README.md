# SLCB Library Catalog

**Name:** Rodel Palicpic  
**Section:** BSIT 3-B  
**School:** St. Louis College of Bulanao

## Project Description
This project is a simple library catalog. It uses JSON to store book information, PHP to display books, and MySQL to save book records.

## Project Files
- `fixed.json` – Valid JSON example.
- `books.json` – List of eight library books.
- `catalog.php` – Displays books in an HTML table.
- `books-api.php` – Returns JSON data with filters.
- `books-db.php` – Gets book records from MySQL.
- `books.sql` – Database table and sample records.

## Part 1: JSON Errors and Fixes
Use the eight errors from the original Appendix A activity sheet and write the exact line numbers and corrections here. The included `fixed.json` is a valid sample; replace it with the corrected Appendix A data if required by the instructor.

## Screenshots
Save actual screenshots in the `screenshots` folder. Add them here after taking them.

### JSON Files
![fixed JSON validation](screenshots/fixed-json.png)
![books JSON validation](screenshots/books-json.png)

### PHP Catalog
![Catalog working](screenshots/catalog-working.png)
![Catalog error](screenshots/catalog-error.png)

### API Tests in Postman
![All books](screenshots/postman-api-all-books.png)
![Poetry filter](screenshots/postman-api-poetry.png)
![Available filter](screenshots/postman-api-available.png)
![Combined filters](screenshots/postman-api-combined.png)

### Database Tests in Postman
![Database success](screenshots/postman-database-success.png)
![Database error](screenshots/postman-database-error.png)

## Reflection Questions
**1. Why does `books-api.php` send a Content-Type header, but `catalog.php` does not?**

The API returns JSON data, so the header tells programs that the response is JSON. The catalog displays an HTML page in the browser.

**2. Why do we need to convert values such as strings to numbers, booleans, arrays, and objects?**

Database values may be returned as strings. Converting them makes the JSON use the correct data types.

**3. What happens if we forget `array_values()` after filtering?**

The filtered array may keep its old numeric keys. PHP can encode it as a JSON object instead of an array, which may confuse programs expecting a list.

## Setup
1. Copy this folder into XAMPP `htdocs`.
2. Start Apache and MySQL.
3. Import `books.sql` using phpMyAdmin.
4. Open `http://localhost/ipt2-library-palicpic/catalog.php`.
