# Everytime Fitness – Gym Management System

A console-based gym management system written in **C++**, built as a TAR UMT Diploma in Computer Science assignment.

It handles the day-to-day running of a gym: member accounts, class bookings, payments, locker rentals and attendance tracking.

## Features

**1. Member Management & Login**
- Register, view, update and delete member accounts (CRUD)
- Login / logout with session tracking
- Input validation for member ID (`ETFxxxx`), password length, name and phone number (`01x-xxxxxxx`)
- Membership plans: 6-month (RM 1,140) or 1-year (RM 2,040)

**2. Class & Trainer Booking**
- View the class schedule with live available slots
- Book and cancel classes, with capacity limits and duplicate-booking checks
- View your own bookings
- Only members with an *Active* membership can book

**3. Billing, Payment & Lockers**
- Membership payment with a 20% student discount (student ID validation) and 6% SST
- Change calculation and a printed receipt
- Locker rental with availability tracking

**4. Attendance & Reports**
- Member check-in / check-out and live gym occupancy
- Class popularity report
- Weekly attendance matrix (2D array) with daily totals and the busiest day

**5. Extra Features**
- BMI calculator
- Personal record (PR) tracker for bench press, deadlift and squat

## Concepts Used
- `struct` to model members, classes, bookings, lockers, payments and attendance
- `std::vector` for dynamic records and 2D arrays for the attendance grid
- Modular design with separate functions per feature
- Linear search, input validation and error handling (`cin.fail()`, `cin.clear()`)
- Formatted output with `<iomanip>`

## How to Run

**Visual Studio:** open `Assignment2026.sln` and press **Ctrl + F5**.

**g++:**
```bash
g++ -std=c++17 Assignment2026/test.cpp -o gym
./gym
```

### Demo accounts
| Member ID | Password    | Status  |
|-----------|-------------|---------|
| ETF1111   | password123 | Active  |
| ETF2222   | 12345678    | Expired |
| ETF3333   | gym123456   | Active  |

## Limitations / Future Improvements
- Data is stored in memory only, so it resets when the program closes. Next step: save to a file or a database (e.g. MySQL).
- Passwords are stored in plain text. A real system would hash them.
- Console interface only. A GUI or web version could be built on top of the same logic.
