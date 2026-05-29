ESGUERRA, MICHAEL P.

ELEC 1

API CALL – POSTMAN

SHORT DESCRIPTION

This project is a Laravel-based REST API designed for testing with Postman. It provides full CRUD functionality with support for GET, POST, PUT, PATCH, and DELETE HTTP methods to handle student information management.

SETUP DESCRIPTION

To get started, initialize a new Laravel project:

laravel new "projectname"

Create the required model, migration, and controller files using Artisan commands. Set up your database credentials in the .env configuration file and execute migrations to build the database tables.

Next, define your API endpoints in api.php and write the corresponding CRUD operations in the controller.

Launch Postman and set up a new workspace with a collection for your API endpoints.

Within the collection, add the following requests:

GET – Fetches and displays all student records in JSON format.

POST – Creates a new student entry with details such as name, course, and email.

PUT – Completely updates a student's information identified by student ID.

PATCH – Modifies specific fields or partial information for a student record.

DELETE – Deletes a single student by ID or removes all student records.

URL HTTP: http://127.0.0.1:8000/api/students

GDRIVE LINK FOR VIDEO: 
