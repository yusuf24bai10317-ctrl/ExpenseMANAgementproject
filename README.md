# Smart Expense Tracker

## Author

Yusuf Hussain
Registration Number: 24BAI10317

---

## Project Overview

The Smart Expense Tracker is a console-based Java application developed as part of the Programming in Java course.

The idea behind this project comes from a common real-life issue. As a student, it is easy to spend money on small daily activities such as food, travel, and other needs without keeping proper track. Over time, it becomes difficult to understand overall spending patterns.

This project provides a simple and effective solution by allowing users to record, store, and review their expenses in an organized way.

---

## Objectives

* Apply Java programming concepts in a real-world scenario
* Use Object-Oriented Programming principles effectively
* Build a simple and useful expense tracking system
* Store data permanently using file handling
* Improve problem-solving and coding skills

---

## Features

* Add new expenses with title, amount, and category
* View all recorded expenses
* Calculate total expenses
* Automatic data saving using file handling
* Persistent storage (data is retained after program restart)

---

## Technologies Used

* Java (Core Java)
* Object-Oriented Programming (Classes and Objects)
* File Handling (BufferedReader and BufferedWriter)
* Collections (ArrayList)

---

## Project Structure

```id="7q3ezt"
ExpenseTracker/
│── src/
│   ├── Main.java
│   ├── Expense.java
│   ├── ExpenseManager.java
│── data.txt
│── README.md
```

---

## How to Run

### Step 1: Clone the Repository

```id="w2c8p5"
git clone <your-repository-link>
```

### Step 2: Navigate to the Project Folder

```id="nbhh7z"
cd ExpenseTracker/src
```

### Step 3: Compile the Code

```id="jbn96m"
javac *.java
```

### Step 4: Run the Program

```id="7r6yxk"
java Main
```

---

## Sample Usage

When the program runs, the following menu is displayed:

```id="2rxfjj"
==== Expense Tracker ====
1. Add Expense
2. View Expenses
3. Total Expense
4. Exit
```

### Example Input:

* Title: Food
* Amount: 120
* Category: Lunch

### Example Output:

```id="0c3bfh"
Title: Food | Amount: ₹120.0 | Category: Lunch
Total Expense: ₹120.0
```

---

## Data Storage

All expense data is stored in a file named:

```id="k4p1tf"
data.txt
```

This ensures that data is preserved even after the program is closed.

---

## Challenges Faced

* Handling file input and output operations correctly
* Ensuring that data is not lost during execution
* Managing user input efficiently
* Designing a clean and structured application

---

## Learning Outcomes

* Practical understanding of Java programming
* Implementation of Object-Oriented Programming concepts
* Experience with file handling in Java
* Improved problem-solving and debugging skills

---

## Future Improvements

* Development of a graphical user interface using Swing or JavaFX
* Addition of monthly and category-based reports
* Integration of charts and analytics
* Implementation of user authentication
* Use of a database for better data management

---

## Screenshots

Add relevant screenshots here before submission.

---

## Conclusion

This project demonstrates how programming can be applied to solve everyday problems. Although simple, it provides a strong foundation for building more advanced applications in the future.

---


