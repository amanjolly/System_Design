# System_Design

The repository contains frequently asked system design LLD and HLD

## 🔰 Beginner-Level Problems (Focus: OOP Basics, Encapsulation, SRP)

- Design a Vending Machine: This is a classic LLD problem.

  - Think about how to represent the items in the machine
  - Manage the inventory
  - Handle user input for selecting an item
  - Process payments
    Tip: Consider classes like VendingMachine, Item, and maybe Coin. You'll have to deal with states like "ready," "dispensing," and "out of stock."

- Design a Book Management System (Library System)

  - Track which books are available
  - Who has borrowed any book
  - When is the return due.
    Tip: You'll also need to manage relationships, such as a member borrowing a book.
    - Entities: Book, Member, Librarian
    - Operations: Borrow, Return, Add Book, Search Book

- Design a Parking Lot System

  - Manage different types of parking spots (e.g., small, large, handicapped).
  - Consider parking floors.
  - Handle vehicles entering and exiting
  - Calculate parking fees

## 🚀 Intermediate-Level Problems (Focus: Design Patterns, SOLID, Extensibility)

- Design a Logging Framework

  - Levels: INFO, DEBUG, ERROR
  - Support for different appenders: Console, File
  - Thread-safe logging

- Design a Splitwise-like Expense Sharing System

  - Entities: User, Group, Expense
  - Splitting logic: Equal, Exact, Percent
  - Balance sheet for each user

- Design an Online Movie Ticket Booking System
  - Entities: Theater, Screen, Movie, Show, Seat
  - Seat selection, booking, payment placeholder

## 🧠 Advanced-Level Problems (Focus: Concurrency, Scalability, High Cohesion)

- Design a Rate Limiter

  - Token Bucket / Leaky Bucket / Sliding Window algorithm
  - Per-user or per-API limits

- Design a Ride-Sharing System (like Uber)

  - Drivers, Riders, Matching algorithm
  - Trip creation and fare calculation

- Design an Online Food Ordering System (like Swiggy/Zomato)

  - Menu, Cart, Restaurant, Order, Delivery
  - Real-time order tracking (can be mocked)

- Design a Notification System

  - Email, SMS, Push notifications
  - Retry mechanism, scheduling, rate limiting

- Design a Chess Game

  - Turn-based rules, game engine
  - Piece behavior encapsulation
  - Check, checkmate detection

🛠 Tips to Practice

- Start with pen and paper: Focus on class diagrams and relationships before writing code.
- Use a consistent structure:
  - Identify core entities & responsibilities.
  - Follow SRP & OCP (Single Responsibility, Open/Closed).
  - Use Interfaces & Abstract Classes where extensibility is needed.
  - Try explaining your design out loud—simulates an interview setting.
