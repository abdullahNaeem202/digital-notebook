---
title: Django
---
# What is Django?

Django is a Python web development framework that makes it very easy to create and maintain websites (web applications) using Python. Many famous companies such as YouTube, Instagram, Spotify, and Dropbox use Django in their tech stack. 

## "Batteries Included" Framework

Django is called a "batteries included" framework as it includes many features that come with it. In this way, our code remains reproducible and clean and we dont have to write anything from scratch. 

## Advantages 

- **Rapid Development**: With Django, you can create fully complex and detailed web applications in a short period of time. 

- **Database Flexibility**: Django allows easy switching to other databases (`PostgreSQL`,  `SQLAlchemy`).

- **Downloadable Packages**: Django has many packages you can download for additional functionality. 

## Core Features 

Django comes with many built-in features: 

- An admin interface for managing data (simplifies admin tasks related to web management)

- A **database management system (`SQLite 3`)** that supports database operations 

- An **ORM (Object Relation Mapper)** for data abstraction from databases

- Authentication functionality for identifying users on our webpage (plus many more). 

## Notes

**Prerequisite Knowledge**: Refer to [[Web Development Basics (Frontend & Backend)]] for a quick overview and review of how web applications are made and how the `frontend` and `backend` of a web application communicate before looking into these notes. 

- **[[MVT (Model-View-Template Architecture)]]**: The main functionality that supports the logic of the web application. 

- **[[Setup and Installation]]**: How to Install Django and set up an Django project step-by-step. Also contains detailed notes about each file that is generated when you create a new Django project. Refer to the directory `LearningDjangoPart1`.

- **[[Creating an Example Django Application]]**: In-depth and specific guided example on creating a basic Django Application (Agency Tours Management System). Here, you will gain a better understanding of **Views**, **Models**, and **Tests**. Refer to the directory `LearningDjangoPart2`.

- **[[Database Setup]]**: How to setup a database for a Django application and learn more about `models.py`. This note continues with the Agency Tours Management System application. Refer to the directory `LearningDjangoPart3`. 

- **[[Adding Database Records]]**: How to add records (rows) in a database in Django. This note continues with the Agency Tours Management System application. Also learn about **Django's shell command line interface** and **`iPython`**. Refer to the directory `LearningDjangoPart4`. 

- **[[Displaying Database Records On The Browser]]**: Once database tables and records have been finalized to the DBMS, how do we display them on the clients browser with `HTTP`. This note continues with the Agency Tours Management System application. Also learn about **Django Templates and DTL**. Refer to the directory `LearningDjangoPart5`.

- **[[Django Admin]]**: Discover the **Django Admin Dashboard** and create a **Superuser**. This is a more efficient way to add/edit data in our database so we dont have to open the Django shell each time. This note continues with the Agency Tours Management System application. 

- **[[Serve and Render Static Assets]]**: How to serve and render static assets (styling, images, and Javascript files) in Django. These assets provide a crucial way of delivering a seamless user experience. This note does not follow the Agency Tours Management System application. Refer to the directory `LearningDjangoPart6`.

- [[Django Forms]]: How to create, manage, and integrate fillable forms into your Django application. Forms are an essential tool for any interactive web application. Many of the libraries to create, handle, and process forms provided by Django will be discussed here. Also learn about the anatomy of an `HttpRequest` message here.  Refer to the directory `LearningDjangoPart7`.

- [[Django Authentication]]: How to use the Django Authentication system in depth. Learn how to take advantage of the many tools and methods involved in authentication using Django. Also learn about `MIDDLEWARE` and `sessions`. How to setup registration for new users to create accounts, how to implement user login functionality, create a secure logout system, how to protect specific pages so that only authenticated users can access them. Refer to the directory `LearningDjangoPart8`. 












