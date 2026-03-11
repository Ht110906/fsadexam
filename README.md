# FSAD Exam - Booking Management System

Spring Boot application for managing bookings with JPA.

## Database Configuration
- Database Name: `fsadexam`
- Create database: `CREATE DATABASE fsadexam;`

## API Endpoints

### Add Booking (POST)
```
POST http://localhost:8080/api/bookings
Content-Type: application/json

{
  "bookingId": 1,
  "name": "John Doe",
  "date": "2026-03-15",
  "status": "Confirmed"
}
```

### Delete Booking (DELETE)
```
DELETE http://localhost:8080/api/bookings/{bookingId}
```

## Run Application
```
mvn spring-boot:run
```
