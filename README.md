# Hotel Management System: Spring Boot REST API

A backend for a hotel booking system: users register and log in with JWT, browse rooms, check availability by date and room type, and book rooms with a confirmation code. Admins manage rooms, users and bookings.

## Features

- **Authentication** with Spring Security and JWT (`/auth/sign-in`, `/auth/login`), stateless sessions through a JWT request filter
- **Roles**: regular users and admins (`/users/add-admin`)
- **Rooms**: create, update, delete, list room types, and find rooms available now or for a date range and type
- **Bookings**: book a room, look a booking up by its confirmation code, list bookings by user or by room, cancel
- **Users**: profile lookup by id or email, update, delete
- **Validation** of requests, consistent `ApiResponse` bodies, custom errors (`ResourceNotFound`, `RecordAlreadyExist`)
- **DTO mapping** with MapStruct
- Firebase Admin SDK configured for storage

## Tech stack

Java 17 · Spring Boot 3.3 · Spring Security · JWT (jjwt) · Spring Data JPA / Hibernate · MySQL · MapStruct · Lombok · Firebase Admin · Maven

## API overview

| Area | Method and path |
|---|---|
| Auth | `POST /auth/sign-in`, `POST /auth/login` |
| Rooms | `GET /rooms`, `GET /rooms/{id}`, `GET /rooms/get-available-rooms-now`, `GET /rooms/get-available-rooms-by-date-and-type`, `GET /rooms/get-room-types`, `POST /rooms`, `PUT /rooms/{id}`, `DELETE /rooms/{id}` |
| Bookings | `POST /booking`, `GET /booking`, `GET /booking/{confirmationCode}`, `GET /booking/user/{userId}`, `GET /booking/room/{roomId}`, `DELETE /booking/{id}` |
| Users | `GET /users`, `GET /users/{id}`, `GET /users/by-email`, `PUT /users/{id}`, `DELETE /users/{id}`, `POST /users/add-admin` |

## Project structure

```
controller/   REST endpoints (Auth, Room, Booking, User)
service/      business logic behind interfaces (IRoomService, IBookingService, IUserService)
repository/   Spring Data JPA repositories
entity/       User, Room, Booking
dto/ mapper/  DTOs and MapStruct mappers
request/ response/  API request and response models
security/     SecurityConfig, JwtRequestFilter
utils/        JwtUtil and helpers
error/        custom exceptions
```

## Run locally

1. Create a MySQL database named `hotel_management`.
2. Set the database credentials (the properties file reads them from environment variables):
   ```bash
   export DB_USERNAME=root
   export DB_PASSWORD=your_password
   ```
3. If you use Firebase, point `FirebaseConfig` to your own service account file and keep that file out of Git.
4. Start the app:
   ```bash
   ./mvnw spring-boot:run
   ```

## Next improvements

- Move the JWT signing secret from `JwtUtil` to an environment variable
- Add integration tests for booking availability and double-booking
- Add OpenAPI (Swagger) documentation
