# Movie Booking System — Low-Level Design (LLD)

A runnable Java console project demonstrating the core design of a movie-ticket booking system.

## Requirements covered
- Browse movies, theatres, screens, and shows
- View available seats for a show
- Select seats and create a booking
- Prevent double-booking with synchronized seat reservation
- Confirm a booking and calculate the total price
- Cancel a confirmed booking and release its seats

## Design overview

### Main classes
- `Movie`: movie details
- `Theatre`: theatre and its screens
- `Screen`: seats available in a screen
- `Seat`: physical seat identity and category
- `Show`: a movie scheduled on a screen at a time, with show-specific seat availability
- `Booking`: selected seats, amount, and booking status
- `BookingService`: coordinates seat reservation, confirmation, and cancellation
- `MovieBookingDemo`: sample runnable flow

### Important design decision
A `Seat` describes a physical seat. Availability is **show-specific**, so the `Show` keeps its own seat-status map. The same seat can be booked for the 6 PM show and remain available for the 9 PM show.

`Show.reserveSeats()` is synchronized so two threads cannot reserve the same seat simultaneously in this in-memory example. A production system should enforce the same guarantee with a database transaction/unique constraint and expiring seat locks.

## Run

Requires JDK 17 or later.

From this folder:

```bash
javac -d out src/main/java/com/moviebooking/*.java
java -cp out com.moviebooking.MovieBookingDemo
```

## Suggested GitHub repository description
Object-oriented Low-Level Design of a Movie Booking System using Java, including show-wise seat availability, synchronized seat reservation, booking confirmation, cancellation, and pricing.
