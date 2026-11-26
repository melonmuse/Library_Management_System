# University Library Management System

**A console library system in Java for borrowing, reservations with automatic waitlist handoff, study room booking, and transaction logging to files.**



https://github.com/user-attachments/assets/5aeb6f39-122c-4521-a107-a95f9105d219



## Overview
University libraries need to know which books are available, who has borrowed them, who is waiting for them, and which study rooms are free. This system handles all of it from one menu. It enforces borrowing rules, hands a returned book to the next student on the waitlist automatically, and records every action in a timestamped log file.

## Highlights
- **Search** by title, author, or category, or show only books that are available, through a search interface.
- **Borrow and return** with live copy counts and a limit of 5 borrowed books per student.
- **Reservation waitlist:** when a reserved book is returned, it goes straight to the next student in line (maximum of 3 reservations each).
- **Study room booking** that prevents double bookings.
- **Data validation** through custom exceptions (no negative copy counts or invalid publication years).
- **File persistence:** books and students are saved to and loaded from text files, and every action is written to `transactions.txt` with a timestamp.

## Skills Demonstrated
- OOP design: an abstract `User` with `Student` and `Librarian` subclasses
- Programming to an interface (`IBookSearch` → `BookSearchEngine`)
- Custom exceptions for business rules (`BookUnavailableException`, `ReservationLimitException`, `InvalidBookDataException`)
- File I/O for saving and loading data and for audit logging
- Organising code into packages (`Classes`, `Interfaces`, `Exceptions`)

## Tech Stack
Java · file-based storage

## Getting Started
**Prerequisites:** a Java Development Kit (JDK)

```bash
git clone https://github.com/melonmuse/Library_Management_System.git
cd Library_Management_System
javac -cp . Main.java Classes/*.java Interfaces/*.java Exceptions/*.java
java Main
```
The program starts with sample books, students, a librarian, and study rooms. Choose an option from the menu: list or search books, check out, return, reserve, view a student's profile, book or free a room, add a book, or save and load data.

## Testing
- [ ] Borrow the only copy of "Introduction to Algorithms", then try to borrow it with another student. The second attempt should be refused.
- [ ] Reserve that book with the second student, then return it with the first. It should move automatically to the second student.
- [ ] Try a 4th reservation or a 6th borrowed book. Each should be refused.
- [ ] Add a book with negative copies or an invalid year. It should be rejected.
- [ ] Check that `transactions.txt` contains timestamped `BORROW`, `RETURN`, and `RESERVE` entries.

## Author
**Abeer Abu Shiekah**
