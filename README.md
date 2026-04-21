# 🍽️ Smart Canteen Ordering System

A Java-based desktop application built with **Java Swing** that digitizes and streamlines the food ordering process in a university/school canteen environment. This is a group project developed as part of our academic coursework.

---

## 📌 Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Demo Credentials](#demo-credentials)
- [Screenshots & Workflow](#screenshots--workflow)
- [Team Members](#team-members)

---

## 📖 Project Overview

The **Smart Canteen Ordering System** replaces the traditional manual canteen process with a digital platform. Students can browse the menu, add items to a cart, and place orders using their **digital wallet** or **cash**. Canteen staff manage order statuses in real time, while admins control the menu and handle student wallet top-up requests.

---

## ✨ Features

### 👨‍🎓 Student
- View the live canteen menu with item names, prices, and availability
- Add/remove items to/from a shopping cart
- Place orders via **Wallet** or **Cash** payment
- View personal order history and current order status
- Request wallet **top-up** (pending admin approval)
- Cancel orders with smart refund logic:
  - **Pending** → Full cancel, no refund needed
  - **Preparing** (Wallet payment) → 50% refund applied
  - **Ready / Delivered** → Cannot be cancelled

### 👷 Staff
- View all incoming orders in real time
- Update order status: **Pending → Preparing → Ready → Delivered**

### 🔑 Admin
- Add new food items to the menu
- Delete existing food items
- Toggle item availability (mark as available / out of stock)
- View and manage student wallet **top-up requests** (Approve / Reject)
- Notifications sent to students upon wallet top-up approval

---

## 🏗️ System Architecture

The project follows an **OOP-based layered architecture**:

```
src/
├── Main.java               ← Entry point
├── model/                  ← Data/Domain layer
│   ├── User.java           ← Base class (inheritance)
│   ├── Student.java        ← Extends User; wallet + orders
│   ├── Staff.java          ← Extends User
│   ├── Admin.java          ← Extends User
│   ├── FoodItem.java       ← Menu item model
│   ├── Order.java          ← Order model with status tracking
│   └── TopUpRequest.java   ← Wallet top-up request model
├── system/
│   └── Canteen.java        ← Business logic layer (core system)
└── ui/                     ← Presentation layer (Java Swing)
    ├── LoginFrame.java     ← Login screen
    ├── MainFrame.java      ← Main application window
    ├── StudentPanel.java   ← Student dashboard
    ├── StaffPanel.java     ← Staff dashboard
    └── AdminPanel.java     ← Admin dashboard
```

### Key OOP Concepts Used
| Concept | Where Used |
|---|---|
| **Inheritance** | `Student`, `Staff`, `Admin` all extend `User` |
| **Encapsulation** | Private fields with getters/setters in all model classes |
| **Polymorphism** | `login()` method returns `User` and dispatches to correct panel |
| **ArrayList Collections** | Menu, orders, students, top-up requests |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Java (JDK 8+)** | Core programming language |
| **Java Swing** | GUI framework for desktop UI |
| **IntelliJ IDEA** | IDE used for development |
| **OOP Design** | Architecture pattern |

> ⚠️ **Note:** This version uses in-memory data (no database). All data resets when the application is closed.

---

## 📂 Project Structure

```
SmartCanteenSystem/
├── src/
│   ├── Main.java
│   ├── model/
│   │   ├── Admin.java
│   │   ├── FoodItem.java
│   │   ├── Order.java
│   │   ├── Staff.java
│   │   ├── Student.java
│   │   ├── TopUpRequest.java
│   │   └── User.java
│   ├── system/
│   │   └── Canteen.java
│   └── ui/
│       ├── AdminPanel.java
│       ├── LoginFrame.java
│       ├── MainFrame.java
│       ├── StaffPanel.java
│       └── StudentPanel.java
├── out/                          ← Compiled .class files
└── SmartCanteenSystem.iml        ← IntelliJ project file
```

---

## 🚀 Getting Started

### Prerequisites
- **Java JDK 8 or higher** installed
- Any Java IDE (IntelliJ IDEA recommended) **or** command line

### Run with IntelliJ IDEA
1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/smart-canteen-ordering-system.git
   ```
2. Open IntelliJ IDEA → **File > Open** → Select the `SmartCanteenSystem` folder
3. Ensure the JDK is configured under **File > Project Structure > SDK**
4. Run `Main.java` (Right-click → Run)

### Run from Command Line
```bash
# Navigate to project source folder
cd SmartCanteenSystem/src

# Compile
javac -d ../out Main.java model/*.java system/*.java ui/*.java

# Run
cd ../out
java Main
```

---

## 🔐 Demo Credentials

The system comes pre-loaded with the following test accounts:

### Students
| Username | Password | Initial Balance |
|---|---|---|
| `akmal001` | `123` | Rs. 2000.00 |
| `pasindu002` | `123` | Rs. 2000.00 |
| `chethani003` | `123` | Rs. 2000.00 |

### Staff
| Username | Password |
|---|---|
| `nimal001` | `123` |
| `vimal002` | `123` |

### Admin
| Username | Password |
|---|---|
| `admin` | `123` |

---

## 🔄 Screenshots & Workflow

```
[Login Screen]
     │
     ├── Student Login ──→ [Student Dashboard]
     │                         ├── Browse Menu
     │                         ├── Manage Cart
     │                         ├── Place Order (Wallet / Cash)
     │                         ├── View Order History
     │                         ├── Cancel Orders
     │                         └── Request Wallet Top-Up
     │
     ├── Staff Login ───→ [Staff Dashboard]
     │                         └── Update Order Status
     │                             (Pending → Preparing → Ready → Delivered)
     │
     └── Admin Login ───→ [Admin Dashboard]
                               ├── Add / Delete Food Items
                               ├── Toggle Item Availability
                               └── Approve / Reject Top-Up Requests
```

### Default Menu Items
| Item | Price |
|---|---|
| Fried Rice | Rs. 250.00 |
| Chicken Burger | Rs. 300.00 |
| Cheese Kottu | Rs. 350.00 |
| Veg Sandwich | Rs. 180.00 |
| Iced Coffee | Rs. 120.00 |
| Orange Juice | Rs. 150.00 |

---

## 👥 Team Members

| Name | Role |
|---|---|
| Akmal | [ Core business logic layer + full admin dashboard ] |
| Pasindu | [Staff order management + login/authentication system + base model design] |
| Chethani | [Cart system, order placing, cancellation, refund logic, wallet top-up request] |
| *(Add other members)* | *(Add roles)* |

> 🎓 *This project was developed as a group assignment. Each member contributed to the design, development, and testing of different modules.*

---

## 📄 License

This project is developed for academic purposes. All rights reserved by the project team.

---

> 💡 **Future Improvements:** Database integration (MySQL/SQLite), persistent login sessions, order history export, mobile-friendly interface.
