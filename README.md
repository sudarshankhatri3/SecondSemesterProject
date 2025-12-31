# 🏠 Home Rental Service System (C++)

## 📌 Project Overview
This project is a **Home Rental Service System** developed in **C++** as an academic project. It is a **console-based application** that allows **house owners** to list rental properties and **customers** to browse and book available rooms. The system uses **file handling**, **OOP concepts**, and **regular expressions** for validation to simulate a real-world rental platform.

---

## 🎯 Objectives
- To apply **Object-Oriented Programming (OOP)** concepts in C++
- To implement **file handling** for persistent data storage
- To use **regular expressions** for input validation
- To build a **menu-driven real-world application**
- To understand **role-based access (Home Owner & Customer)**

---

## 🛠️ Technologies Used
- **Programming Language:** C++
- **Compiler:** GCC / MinGW
- **Platform:** Windows
- **Libraries Used:**
  - `<fstream>` for file handling  
  - `<regex>` for validation  
  - `<windows.h>` for delay and color  
  - `<iomanip>` for formatted output  

---

## 👤 User Roles

### 1. Home Owner
- Sign up and log in
- Add rental property details
- Provide house location, rent, room type, and contact info
- Publish rental advertisements

### 2. Customer
- Sign up and log in
- View available rental listings
- Book rooms
- View booking confirmation

---

## 📂 Core Classes Used

### 1. `sign_up` Class
Handles user registration and stores:
- Full name
- Username
- Password
- Date of birth
- Email address
- Role selection (Home Owner / Customer)

Data is saved into:
- `houseowner.txt`
- `customer.txt`

---

### 2. `login` Class
- Verifies user credentials from stored files
- Identifies user role (homeowner or customer)
- Grants role-based access after successful login

---

### 3. `house_owner` Class
Manages property listings with details such as:
- House number & floor number
- Owner name
- Location & toll name
- Monthly rent
- Contact number
- Room type & furnishing status
- Advertisement post & expiry dates
- Booking status

Property data is stored in:
- `land.txt`

---

### 4. `book_room` Class
- Allows customers to book available rooms
- Updates booking status
- Prevents double booking
- Stores booking details in:
  - `bookings.txt`

---

## 📁 File Handling
The system uses text files for data persistence:

- `houseowner.txt` → Home owner signup details  
- `customer.txt` → Customer signup details  
- `land.txt` → Rental property listings  
- `bookings.txt` → Room booking records  

---

## ⚙️ Key Functionalities

### 🔐 Authentication
- User sign-up with input validation
- Secure login for both roles
- Role-based redirection

### 🏘️ Property Listing (Home Owner)
- Add rental property details
- Validate contact number, room type, and dates
- Store listings in file

### 🔍 Property Viewing (Customer)
- View all available rental listings
- See rent, location, room type, and availability

### 🏷️ Room Booking
- Book rooms using house number, floor, location, and rent
- Booking status updated automatically
- Booking confirmation displayed

---

## ✅ Input Validation (Regex-Based)
- **Password format**
- **Email address**
- **Contact number (Nepal format)**
- **Date (DD/MM/YYYY)**
- **Room type (Single / 1BHK / 2BHK, etc.)**

---

## ▶️ How to Run the Program

### Prerequisites
- C++ Compiler (GCC / MinGW)
- Windows OS (uses `windows.h`)

### Compile
```bash
g++ home_rental.cpp -o home_rental
