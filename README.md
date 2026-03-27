
Online Food Ordering Web Application

This is a full-stack Online Food Ordering Web Application where users can browse restaurants, add food items to cart, and place orders. The application includes secure JWT authentication and role-based authorization for Admin and Customer. Built using React for frontend and Spring Boot for backend.

1. Tools

Frontend: React, HTML, CSS, JavaScript
Backend: Spring Boot, Java, Spring Data JPA, Hibernate
Database: MySQL
Authentication: JWT
Tools: Postman, Git, Maven

2. Features 

- User Signup & Login (JWT Authentication)
- Role-based Authorization (Admin & Customer)
- Browse Restaurants and Food Items
- Add to Cart
- Place Order
- Order History
- Admin can manage restaurants and food items

3. Modules

- User Module
- Restaurant Module
- Food Item Module
- Cart Module
- Order Module
- Bill Module
- Admin Module

4. API Endpoints 

Method	API	Description
POST	/auth/signup	Register
POST	/auth/login	    Login
GET	    /restaurants	View restaurants
POST	/cart/add	    Add to cart
POST	/orders	        Place order
GET	    /orders/{userId}	Order history

5. Database Schema 

Users
Restaurants
Food_Items
Cart
Orders
Order_Details
Bills

6. How to Run Project

1. Clone repository
2. Setup MySQL database
3. Update application.properties
4. Run Spring Boot
5. Run React frontend

7. Project Architecture 

React (Frontend)
      ↓
 REST API (HTTP)
      ↓
Spring Boot (Backend)
      ↓
Service Layer
      ↓
Repository Layer
      ↓
MySQL Database