# ROYALLUX Premium E-Commerce

ROYALLUX is a fresher-level Java 17 e-commerce website built with Spring Boot 3.5.15, Spring MVC, Spring Data JPA, Hibernate, MySQL, Thymeleaf, Bootstrap 5, CSS and JavaScript.

## Features

- Home, About, Contact
- Product listing, details, search, category filter and price filter
- Login, signup, profile update and logout
- Cart, wishlist, checkout, coupon code, order confirmation and order history
- Best seller, new arrival, royal badge, rating UI and recently viewed products
- Dark and light mode toggle
- Responsive shoe swipe section on the home page
- Admin login and dashboard
- Admin add/edit/delete products with image upload
- Admin manage categories, users, orders and sales summary
- 100 sample ROYALLUX mens products with local shoe, watch, clothing and fashion images

## Demo Login

User:
- Email: `user@royallux.com`
- Password: `user123`

Admin:
- Email: `admin@royallux.com`
- Password: `admin123`

Coupons:
- `ROYAL10` gives 10 percent discount
- `LUXE20` gives 20 percent discount

## MySQL Setup

1. Install MySQL and start the MySQL server.
2. Open `src/main/resources/application.properties`.
3. Change these values if needed, or set `DB_USERNAME` and `DB_PASSWORD` environment variables:

```properties
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD:}
```

The MySQL database name is `ecommerce`. It is created automatically because the JDBC URL contains:

```properties
createDatabaseIfNotExist=true
```

For a password-protected local MySQL root user on Windows PowerShell, run this before starting the app:

```powershell
$env:DB_PASSWORD="your_mysql_password"
```

Hibernate creates and updates the tables from the JPA entities:

```properties
spring.jpa.hibernate.ddl-auto=update
```

## Run Steps

1. Open terminal in the project folder:

```bash
cd ecommerce
```

2. Build the project:

```bash
mvnw.cmd clean package
```

3. Run the project:

```bash
mvnw.cmd spring-boot:run
```

If you only want to preview the website on localhost and do not know your MySQL password, run the local demo profile:

```bash
mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=local
```

4. Open the website:

```text
http://localhost:8080
```

5. Open admin panel:

```text
http://localhost:8080/admin/login
```

## Project Structure

```text
src/main/java/ecom/ecommerce
  config
  controller
  dto
  entity
  repository
  service

src/main/resources
  templates
  templates/admin
  templates/products
  static/css
  static/js
  static/images/generated
  static/images/real
```

## Notes

This project keeps authentication simple with session-based login so it is easy for freshers to understand. In a real production project, use Spring Security and encrypted passwords.
