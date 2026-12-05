# LLD Notes

## Functional requirements
1. Search/list movies.
2. List theatres and shows for a movie and date.
3. Display available seats for a selected show.
4. Book one or more seats.
5. Confirm or cancel a booking.
6. Calculate ticket price from seat category.

## Core relationships

```text
Movie 1 -------- * Show
Theatre 1 ------ * Screen
Screen 1 ------- * Seat
Screen 1 ------- * Show
Show 1 --------- * Booking
Booking * ------ * Seat (through selected seat IDs)
```

## Booking flow

```text
Customer
   |
   v
Select Movie -> Select Theatre/Show -> View Available Seats
                                           |
                                           v
                                      Select Seats
                                           |
                                           v
                                  BookingService
                                           |
                                           v
                             Atomically reserve seats
                                  /             \
                              Failed           Success
                                |                 |
                           Show error       Create Booking
                                                  |
                                                  v
                                           Confirm Booking
                                                  |
                                                  v
                                           Booking Receipt
```

## Important interview discussion
- **Concurrency:** synchronize reservation at show level in this demo. In a real application, use a short-lived seat hold (for example, 5 minutes), a database transaction, and a uniqueness constraint on `(show_id, seat_id)`.
- **Payments:** add `Payment`, `PaymentGateway`, and payment states such as `INITIATED`, `SUCCESS`, and `FAILED`. Confirm the booking only after successful payment; release held seats on failure/timeout.
- **Persistence:** repositories such as `MovieRepository`, `ShowRepository`, and `BookingRepository` can hide database access.
- **Extensibility:** use a pricing strategy for coupons, weekends, and dynamic pricing; use a notification interface for email/SMS.
- **Cancellation policy:** production cancellation should validate the policy and may calculate a refund rather than always releasing seats.
