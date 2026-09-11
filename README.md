# SmartPark

# SmartPark - Intelligent Parking Management System

SmartPark is a Spring Boot RESTful API service developed for managing intelligent parking lots, vehicles, check-ins, check-outs, and real-time occupancy tracking.

---

## 🛠️ Tech Stack & Requirements
* **Java**: 17 (Compatible with Java 1.8+)
* **Framework**: Spring Boot 3.x
* **Database**: In-Memory H2 Database
* **Build Tool**: Maven

---

## 🚀 How to Build and Run the Application

### 1. Build the Project
Open a terminal in the root directory of the project and run:

```bash
./mvnw clean package

2. Run the Application
You can launch the application using Maven or by running the JAR file directly:

Using Maven Wrapper:

Bash
./mvnw spring-boot:run
Using the Compiled JAR:

Bash
java -jar target/jayvincentaveno-0.0.1-SNAPSHOT.jar
The application will start on port 8080 by default (http://localhost:8080).

🧪 How to Run Unit Tests
To execute the unit test suite (covering check-ins, check-outs, full-capacity prevention, and single-lot rules):

Bash
./mvnw test
Upon completion, Maven will display the test execution results in the console.

🗄️ In-Memory Database & Preloaded Data (H2)
The application utilizes an H2 in-memory database.

H2 Web Console URL: http://localhost:8080/h2-console

JDBC URL: jdbc:h2:mem:smartparkdb

Username: sa

Password: password

Preloaded Reference Data (data.sql)
Upon application startup, sample data is automatically seeded into the database:

Parking Lots: LOT-A (Capacity: 50), LOT-B (Capacity: 20), LOT-VIP (Capacity: 5)

Pre-parked Vehicles: ABC-123 and XYZ-789 (Parked in LOT-A)

📡 REST API Endpoints & Usage
1. Register a Parking Lot
POST /api/v1/parking/lots

Header: Content-Type: application/json

Request Body:

JSON
{
  "lotId": "LOT-C1",
  "location": "East Wing",
  "capacity": 30,
  "occupiedSpaces": 0
}
2. Register a Vehicle
POST /api/v1/parking/vehicles

Header: Content-Type: application/json

Request Body:

JSON
{
  "licensePlate": "CAR-5678",
  "type": "CAR",
  "ownerName": "Jay Vincent"
}
3. Check-In Vehicle to Parking Lot
POST /api/v1/parking/checkin?licensePlate=CAR-5678&lotId=LOT-C1

4. View Lot Occupancy & Availability
GET /api/v1/parking/lots/LOT-C1/occupancy

5. View Parked Vehicles in Lot
GET /api/v1/parking/lots/LOT-C1/vehicles

6. Check-Out Vehicle from Parking Lot
POST /api/v1/parking/checkout?licensePlate=CAR-5678
