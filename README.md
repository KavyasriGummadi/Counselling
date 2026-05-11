# Counselling Management System

A Java web application built using JSP, Servlets, JDBC, HTML, CSS, Bootstrap, and MySQL.  
This project helps manage college counselling information, including admin login, college records, and student-related counselling actions.

## Features
- Admin login authentication
- Add college details
- View college information
- Update college selection/count data
- MySQL database integration
- JSP-based frontend with Servlets as backend controllers

## Technologies Used
- Java
- JSP and Servlets
- JDBC
- MySQL
- HTML
- CSS
- Bootstrap
- NetBeans

## Project Structure
- `src/java/counselling/` - Servlet source files
- `web/` - JSP pages, CSS, JavaScript, and images
- `nbproject/` - NetBeans project files
- `counselling.sql` - Database script

## Main Modules
- `Admin.java` - Handles admin login
- `College.java` - Inserts college details into database
- `CollegeDetails.java` - Updates selected college count/details
- `Login.java` / `Regservlet.java` - Other user flow modules in the project

## Database
Import the `counselling.sql` file into MySQL before running the project.

Example database connection used in the project:
- Database: `counselling`
- Username: `root`
- Password: `password`

Update these values in the source code based on your local MySQL setup.

## How to Run
1. Clone or download the project.
2. Open it in NetBeans or another Java IDE.
3. Configure MySQL and import `counselling.sql`.
4. Add required library files such as MySQL Connector and CommonDB jar.
5. Deploy the project on Apache Tomcat or GlassFish.
6. Run the project and open the JSP pages in browser.

## Notes
- The project currently contains build files and NetBeans-specific files.
- Database credentials are hardcoded in some servlet files and may need to be updated.
- For production use, input validation and security improvements should be added.

## Author
Kavyasri Gummadi
