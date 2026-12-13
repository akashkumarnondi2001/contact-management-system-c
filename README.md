# 📇 Contact Management System (C)

A menu-driven console **Contact Management System** built in **C** utilizing structured records (`struct`), binary file persistence (`contact.dll`), alphabetical grouping, and masked login authentication.

---

### ✨ Key Features

* **Password-Protected Login:** Masked password input (`*`) with a 3-attempt lockout limit for basic access control.
* **Add Contacts:** Store a contact's full name, phone number, physical address, and email address.
* **Alphabetical Listing (`A–Z`):** View all saved contacts grouped and sorted alphabetically with entry counts per letter.
* **Case-Insensitive Prefix Search:** Search for contacts by typing the starting characters of a name with paginated results.
* **Edit & Delete Records:** Update existing contact details or remove entries cleanly using temporary file swapping.
* **Persistent Binary Storage:** Automatically saves and loads contact records from a local binary file (`contact.dll`).
* **Live System Timestamp:** Displays the current system date and time on the main menu.

---

### 🔐 Default Login Credentials

Use the following credentials to access the main menu:
* **Username:** `Akash Kumar Nondi`
* **Password:** `1234`

---

### 🛠️ Tech Stack & Compatibility

* **Language:** C (`<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<time.h>`, `<conio.h>`, `<dos.h>`, `<process.h>`)
* **Core Concepts:** `struct` Records, Binary File I/O (`fread`, `fwrite`, `remove`, `rename`), String Manipulation, Pagination
* **Platform:** Designed for Windows console environments using **MinGW / GCC** (VS Code, Code::Blocks, Dev-C++) or **Turbo C++**

---

### 🚀 How to Compile & Run (Windows)

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd contact-management-system-c
   ```
2. **Compile the code (using GCC/MinGW):**
   ```bash
   gcc main.c -o contact_manager.exe
   ```
3. **Run the executable:**
   ```bash
   contact_manager.exe
   ```
