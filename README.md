
# Smart Vehicle Service Management System

## Project Overview

The Smart Vehicle Service Management System is a web-based application developed to simplify and manage vehicle servicing operations. It provides a centralized platform for managing customer information, vehicle details, service bookings, and maintenance records.

The application aims to reduce manual work, improve service tracking, and make vehicle service management more organized and efficient.

## Key Features

- Customer Registration and Login
- Vehicle Information Management
- Vehicle Service Booking
- Service Request Tracking
- Service Status Updates
- Customer Record Management
- Service History Management
- Admin Dashboard
- Responsive User Interface

## Technologies Used

| Technology | Purpose |
|---|---|
| Java | Backend Programming |
| Spring Boot | Backend Framework |
| Spring Data JPA | Database Operations |
| MySQL | Database Management |
| HTML5 | Frontend Structure |
| CSS3 | Frontend Styling |
| JavaScript | Client-Side Functionality |
| Bootstrap | Responsive Design |
| Maven | Project Dependency Management |

## Application Modules

### Customer Module
- Customer registration and login.
- Manage personal information.
- Add and update vehicle details.
- Submit vehicle service requests.
- View service booking status.
- Access previous service records.

### Administrator Module
- Manage customer information.
- View service requests.
- Update service booking status.
- Manage vehicle service details.
- Monitor service activities.

### Vehicle Management Module
- Store vehicle registration details.
- Maintain vehicle model and type information.
- Associate vehicles with customer accounts.
- View vehicle service history.

### Service Management Module
- Create and manage service requests.
- Maintain service descriptions and records.
- Track service progress.
- Update service completion status.

## Database

Database: MySQL

The application uses a relational database to store and manage:

- Customer Information
- Vehicle Details
- Service Bookings
- Service Records
- Administrator Information

## Installation and Setup

### Prerequisites

- Java Development Kit (JDK 17 or compatible version)
- MySQL Server
- Maven
- IntelliJ IDEA / Eclipse / VS Code

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Smart-Vehicle-Service-Management-System.git
```

### Step 2: Open the Project

Import the downloaded project into your preferred Java IDE as a Maven project.

### Step 3: Configure MySQL

Create a database:

```sql
CREATE DATABASE vehicle_service_db;
```

Configure the database connection in the application.properties file:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/vehicle_service_db
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

### Step 4: Run the Application

Execute the following command:

```bash
mvn spring-boot:run
```

### Step 5: Access the Application

Open your browser and visit:

http://localhost:8080

## Project Structure

```text
Smart-Vehicle-Service-Management-System/
|
|-- src/
|   |-- main/
|       |-- java/
|       |   |-- controller/
|       |   |-- service/
|       |   |-- repository/
|       |   |-- model/
|       |
|       |-- resources/
|           |-- static/
|           |-- templates/
|           |-- application.properties
|
|-- pom.xml
|-- README.md
```

Note: Adjust the package and folder names according to the actual project structure.

## Future Enhancements

- Online Payment Integration
- Automated Service Appointment Reminders
- Email and SMS Notifications
- Service Cost Estimation
- Advanced Service Analytics
- Vehicle Maintenance Reminders

## Developer

Madesh S.

B.E. Computer Science and Engineering (2026 Graduate)

Interested in Java Full Stack Development, Spring Boot, Backend Development, and Database Management.

## License

This project is developed for educational and portfolio purposes.
