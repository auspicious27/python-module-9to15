# Python Modules 9 to 15 - Complete Topic Wise Notes

Language style: Simple English with Hinglish explanation.

Format used for every topic:

1. Theory Explanation
2. Example Code
3. Output
4. Line-by-Line Explanation

---

# Module 9: File Handling

## Topics Covered

- File read/write operations
- File modes
- Data storage techniques
- Mini Project
- Project 5: Student Record File System

---

## 1. File Read/Write Operations

### Theory Explanation

File handling ka matlab hai Python se files ke saath kaam karna. Jab hum variable mein data store karte hain, program close hone ke baad woh data delete ho jaata hai. Lekin file mein data save karne par data permanently stored rehta hai.

Read operation ka use file se data padhne ke liye hota hai. Write operation ka use file mein data save karne ke liye hota hai.

Real-world example:

Coaching center mein teacher student ka naam register mein likhta hai. Register close karne ke baad bhi data safe rehta hai. Python mein `.txt` file digital register ki tarah kaam karti hai.

### Example Code

```python
with open("notes.txt", "w") as file:
    file.write("Python file handling is useful.")

with open("notes.txt", "r") as file:
    data = file.read()

print(data)
```

### Output

```text
Python file handling is useful.
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `with open("notes.txt", "w") as file:` | `notes.txt` file write mode mein open hoti hai. Agar file nahi hai toh create hogi. |
| 2 | `file.write("Python file handling is useful.")` | File ke andar text save hota hai. |
| 4 | `with open("notes.txt", "r") as file:` | Same file read mode mein open hoti hai. |
| 5 | `data = file.read()` | File ka content read karke `data` variable mein store hota hai. |
| 7 | `print(data)` | File se read hua text screen par print hota hai. |

---

## 2. File Modes

### Theory Explanation

File modes batate hain ki file ko kis purpose ke liye open kar rahe hain: read, write, append ya create.

| Mode | Meaning | Use |
|---|---|---|
| `r` | Read | Existing file read karna |
| `w` | Write | New data write karna, old data overwrite ho sakta hai |
| `a` | Append | Old data ke end mein new data add karna |
| `x` | Create | New file create karna, file exist hui toh error |

Beginner tip: Student records jaise data ke liye mostly `a` mode useful hota hai, kyunki old data delete nahi hota.

### Example Code

```python
with open("students.txt", "a") as file:
    file.write("Aman,Python\n")

print("Student saved.")
```

### Output

```text
Student saved.
```

File content:

```text
Aman,Python
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `with open("students.txt", "a") as file:` | File append mode mein open hoti hai. New data file ke end mein add hoga. |
| 2 | `file.write("Aman,Python\n")` | Student ka naam aur course file mein save hota hai. `\n` next line ke liye hai. |
| 4 | `print("Student saved.")` | User ko confirmation message milta hai. |

---

## 3. Data Storage Techniques

### Theory Explanation

Data storage technique ka matlab hai file mein data kis format mein save karna. Beginner projects mein plain text aur CSV-style format easy hote hain.

| Format | Example | Use |
|---|---|---|
| Plain text | `Aman is learning Python` | Simple notes |
| CSV-style | `101,Aman,Python` | Student records |
| Key-value style | `name=Aman` | Settings |

CSV-style format mein comma se values separate hoti hain. Isse baad mein `split(",")` se data alag-alag parts mein convert kar sakte hain.

### Example Code

```python
record = "101,Aman,Python"

student_id, name, course = record.split(",")

print("ID:", student_id)
print("Name:", name)
print("Course:", course)
```

### Output

```text
ID: 101
Name: Aman
Course: Python
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `record = "101,Aman,Python"` | Ek student record string format mein store hai. |
| 3 | `student_id, name, course = record.split(",")` | Comma ke basis par string 3 parts mein split hoti hai. |
| 5 | `print("ID:", student_id)` | Student ID print hoti hai. |
| 6 | `print("Name:", name)` | Student name print hota hai. |
| 7 | `print("Course:", course)` | Course print hota hai. |

---

## Mini Project - Project 5: Student Record File System

### Theory Explanation

Student Record File System ek CLI-based project hai jisme student data file mein save hota hai. CLI ka matlab command line interface, jahan user terminal mein options choose karta hai.

Features:

- Add student record
- Display all records
- Search student by ID
- Store data in file

### Project Code

```python
FILENAME = "students.txt"

def add_student():
    student_id = input("Enter student ID: ").strip()
    name = input("Enter student name: ").strip()
    course = input("Enter course name: ").strip()

    if student_id == "" or name == "" or course == "":
        print("All fields are required.")
        return

    with open(FILENAME, "a") as file:
        file.write(f"{student_id},{name},{course}\n")

    print("Student added successfully.")

def display_students():
    try:
        with open(FILENAME, "r") as file:
            records = file.readlines()

        if len(records) == 0:
            print("No records found.")
            return

        for record in records:
            student_id, name, course = record.strip().split(",")
            print(f"ID: {student_id} | Name: {name} | Course: {course}")

    except FileNotFoundError:
        print("No records file found.")

def search_student():
    search_id = input("Enter student ID to search: ").strip()
    found = False

    try:
        with open(FILENAME, "r") as file:
            for record in file:
                student_id, name, course = record.strip().split(",")

                if student_id == search_id:
                    print(f"Found: {name} is enrolled in {course}")
                    found = True
                    break

        if found == False:
            print("Student not found.")

    except FileNotFoundError:
        print("No records file found.")

while True:
    print("\n===== Student Record File System =====")
    print("1. Add Student")
    print("2. Display Students")
    print("3. Search Student")
    print("4. Exit")

    choice = input("Enter choice: ").strip()

    if choice == "1":
        add_student()
    elif choice == "2":
        display_students()
    elif choice == "3":
        search_student()
    elif choice == "4":
        print("Thank you.")
        break
    else:
        print("Invalid choice.")
```

### How to Save and Run

Save file as:

```text
student_record_file_system.py
```

Run:

```bash
python student_record_file_system.py
```

### Sample Output

```text
===== Student Record File System =====
1. Add Student
2. Display Students
3. Search Student
4. Exit
Enter choice: 1
Enter student ID: 101
Enter student name: Aman
Enter course name: Python
Student added successfully.
```

### Line-by-Line Explanation

| Code | Explanation |
|---|---|
| `FILENAME = "students.txt"` | Data file ka naam constant mein store hai. |
| `def add_student():` | Student add karne ka function. |
| `input(...).strip()` | User input leta hai aur extra spaces remove karta hai. |
| `if student_id == "" or name == "" or course == "":` | Empty field check karta hai. |
| `return` | Empty data hone par function stop ho jaata hai. |
| `with open(FILENAME, "a") as file:` | File append mode mein open hoti hai. |
| `file.write(...)` | Student record file mein save hota hai. |
| `def display_students():` | Records display karne ka function. |
| `try:` | File missing error handle karne ke liye risky code start. |
| `records = file.readlines()` | File ki saari lines list mein read hoti hain. |
| `record.strip().split(",")` | Record ko ID, name, course mein split karta hai. |
| `except FileNotFoundError:` | File missing hone par program crash nahi hota. |
| `def search_student():` | ID se student search karne ka function. |
| `found = False` | Starting mein assume karte hain student nahi mila. |
| `if student_id == search_id:` | Current record ka ID search ID se compare hota hai. |
| `break` | Student milne ke baad loop stop hota hai. |
| `while True:` | Menu baar-baar show karne ke liye loop. |
| `choice == "1"` | Add student option select hota hai. |
| `break` | Exit option par program stop hota hai. |

---

# Module 10: Exception Handling

## Topics Covered

- `try`, `except`, `finally`
- Error handling techniques

---

## 1. try, except, finally

### Theory Explanation

Exception handling ka use program ko crash hone se bachane ke liye hota hai. Agar code mein error aa sakta hai, toh us code ko `try` block mein likhte hain. Error aane par `except` block run hota hai. `finally` block error aaye ya na aaye, hamesha run hota hai.

Real-world example: ATM mein wrong input dene par machine crash nahi hoti. Woh message show karti hai. Python mein `except` bhi wahi kaam karta hai.

### Example Code

```python
try:
    num1 = int(input("Enter first number: "))
    num2 = int(input("Enter second number: "))
    result = num1 / num2
    print("Result:", result)

except ValueError:
    print("Please enter numbers only.")

except ZeroDivisionError:
    print("Cannot divide by zero.")

finally:
    print("Program completed.")
```

### Output Example

```text
Enter first number: 10
Enter second number: 0
Cannot divide by zero.
Program completed.
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `try:` | Risky code start hota hai. |
| 2 | `num1 = int(input(...))` | First input integer mein convert hota hai. |
| 3 | `num2 = int(input(...))` | Second input integer mein convert hota hai. |
| 4 | `result = num1 / num2` | Division hoti hai. Zero division error aa sakta hai. |
| 5 | `print("Result:", result)` | Agar error nahi aaya toh result print hota hai. |
| 7 | `except ValueError:` | Text input jaise error ko handle karta hai. |
| 8 | `print("Please enter numbers only.")` | User-friendly message print hota hai. |
| 10 | `except ZeroDivisionError:` | Zero se divide karne ka error handle hota hai. |
| 11 | `print("Cannot divide by zero.")` | Clear error message. |
| 13 | `finally:` | Yeh block hamesha run hota hai. |
| 14 | `print("Program completed.")` | Final message print hota hai. |

---

## 2. Error Handling Techniques

### Theory Explanation

Error handling techniques ka matlab hai errors ko smart way mein manage karna. Good program user ko technical error nahi dikhata, balki simple message deta hai.

Techniques:

- Specific errors handle karo.
- User input validate karo.
- File missing case handle karo.
- General exception last mein use karo.
- Clear error messages do.

### Example Code

```python
try:
    age = int(input("Enter age: "))

    if age < 0:
        print("Age cannot be negative.")
    else:
        print("Age:", age)

except ValueError:
    print("Invalid age. Please enter a number.")
```

### Output Example

```text
Enter age: abc
Invalid age. Please enter a number.
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `try:` | Risky input conversion start hota hai. |
| 2 | `age = int(input("Enter age: "))` | Input ko integer mein convert kiya jaata hai. |
| 4 | `if age < 0:` | Negative age invalid hai. |
| 5 | `print("Age cannot be negative.")` | Negative age ke liye message. |
| 6 | `else:` | Valid age ke case mein else chalega. |
| 7 | `print("Age:", age)` | Age print hoti hai. |
| 9 | `except ValueError:` | Agar input number nahi hai toh error handle hota hai. |
| 10 | `print("Invalid age...")` | Simple error message print hota hai. |

---

# Module 11: Modules & Libraries

## Topics Covered

- Built-in modules
- Creating custom modules

---

## 1. Built-in Modules

### Theory Explanation

Built-in modules Python ke ready-made tools hote hain. Inhe install karne ki zaroorat nahi hoti. Sirf `import` karke use kar sakte hain.

Examples:

| Module | Use |
|---|---|
| `random` | Random numbers |
| `datetime` | Date and time |
| `math` | Math functions |
| `os` | System/file operations |

### Example Code

```python
import random
import datetime

otp = random.randint(100000, 999999)
today = datetime.date.today()

print("OTP:", otp)
print("Date:", today)
```

### Output Example

```text
OTP: 482913
Date: 2026-06-15
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `import random` | Random module import hota hai. |
| 2 | `import datetime` | Date/time module import hota hai. |
| 4 | `otp = random.randint(100000, 999999)` | 6-digit random number generate hota hai. |
| 5 | `today = datetime.date.today()` | Current date milti hai. |
| 7 | `print("OTP:", otp)` | OTP print hota hai. |
| 8 | `print("Date:", today)` | Date print hoti hai. |

---

## 2. Creating Custom Modules

### Theory Explanation

Custom module ka matlab apni Python file ko module ki tarah use karna. Large projects mein code ko separate files mein divide karna clean practice hai.

### Example Code

File 1: `calculator.py`

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b
```

File 2: `main.py`

```python
import calculator

print(calculator.add(10, 5))
print(calculator.subtract(10, 5))
```

### Output

```text
15
5
```

### Line-by-Line Explanation

| Code | Explanation |
|---|---|
| `def add(a, b):` | Add function define hota hai. |
| `return a + b` | Addition result return hota hai. |
| `def subtract(a, b):` | Subtract function define hota hai. |
| `return a - b` | Subtraction result return hota hai. |
| `import calculator` | `calculator.py` file module ke form mein import hoti hai. |
| `calculator.add(10, 5)` | Imported module ka add function call hota hai. |
| `calculator.subtract(10, 5)` | Imported module ka subtract function call hota hai. |

---

# Module 12: Object-Oriented Programming

## Topics Covered

- Classes & Objects
- Constructors
- Inheritance
- Encapsulation
- Mini Project
- Project 6: Bank Account System

---

## 1. Classes & Objects

### Theory Explanation

Class blueprint hoti hai, object us blueprint se bana actual item hota hai. Jaise admission form ka format class hai, aur Aman ka filled form object hai.

### Example Code

```python
class Student:
    def show_message(self):
        print("I am a student.")

student1 = Student()
student1.show_message()
```

### Output

```text
I am a student.
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `class Student:` | Student class create hoti hai. |
| 2 | `def show_message(self):` | Class ke andar method define hota hai. |
| 3 | `print("I am a student.")` | Method call hone par message print hota hai. |
| 5 | `student1 = Student()` | Student class ka object create hota hai. |
| 6 | `student1.show_message()` | Object ka method call hota hai. |

---

## 2. Constructors

### Theory Explanation

Constructor ek special method hota hai jo object create hote hi automatically run hota hai. Python mein constructor ka naam `__init__` hota hai.

### Example Code

```python
class Student:
    def __init__(self, name, course):
        self.name = name
        self.course = course

    def show_details(self):
        print(f"Name: {self.name}")
        print(f"Course: {self.course}")

student1 = Student("Aman", "Python")
student1.show_details()
```

### Output

```text
Name: Aman
Course: Python
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `class Student:` | Student class define hoti hai. |
| 2 | `def __init__(self, name, course):` | Constructor name aur course receive karta hai. |
| 3 | `self.name = name` | Object ke andar name save hota hai. |
| 4 | `self.course = course` | Object ke andar course save hota hai. |
| 6 | `def show_details(self):` | Details show karne ka method. |
| 7 | `print(f"Name: {self.name}")` | Saved name print hota hai. |
| 8 | `print(f"Course: {self.course}")` | Saved course print hota hai. |
| 10 | `student1 = Student("Aman", "Python")` | Object create hota hai aur constructor run hota hai. |
| 11 | `student1.show_details()` | Method call hota hai. |

---

## 3. Inheritance

### Theory Explanation

Inheritance ka matlab ek class doosri class ke features use kar sakti hai. Parent class common features deti hai, child class apne extra features add karti hai.

### Example Code

```python
class Person:
    def show_person(self):
        print("I am a person.")

class Student(Person):
    def show_student(self):
        print("I am a student.")

s1 = Student()
s1.show_person()
s1.show_student()
```

### Output

```text
I am a person.
I am a student.
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `class Person:` | Parent class create hoti hai. |
| 2 | `def show_person(self):` | Parent class ka method. |
| 5 | `class Student(Person):` | Student class Person se inherit kar rahi hai. |
| 6 | `def show_student(self):` | Student class ka own method. |
| 9 | `s1 = Student()` | Student object create hota hai. |
| 10 | `s1.show_person()` | Parent class ka method call hota hai. |
| 11 | `s1.show_student()` | Child class ka method call hota hai. |

---

## 4. Encapsulation

### Theory Explanation

Encapsulation ka matlab data ko controlled access dena. Python mein double underscore `__` private-like variable ke liye use hota hai.

### Example Code

```python
class Account:
    def __init__(self, balance):
        self.__balance = balance

    def show_balance(self):
        print("Balance:", self.__balance)

account1 = Account(5000)
account1.show_balance()
```

### Output

```text
Balance: 5000
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `class Account:` | Account class create hoti hai. |
| 2 | `def __init__(self, balance):` | Constructor balance receive karta hai. |
| 3 | `self.__balance = balance` | Balance private-like variable mein save hota hai. |
| 5 | `def show_balance(self):` | Balance show karne ka method. |
| 6 | `print("Balance:", self.__balance)` | Controlled way mein balance print hota hai. |
| 8 | `account1 = Account(5000)` | Account object create hota hai. |
| 9 | `account1.show_balance()` | Balance show method call hota hai. |

---

## Mini Project - Project 6: Bank Account System

### Theory Explanation

Bank Account System OOP ka practical project hai. Isme class account ka blueprint hoti hai aur object specific user ka account hota hai.

Features:

- Account creation
- Deposit
- Withdrawal
- Balance check
- Encapsulation for balance

### Project Code

```python
class BankAccount:
    def __init__(self, account_holder, balance):
        self.account_holder = account_holder
        self.__balance = balance

    def deposit(self, amount):
        if amount <= 0:
            print("Deposit amount must be positive.")
            return

        self.__balance += amount
        print("Amount deposited successfully.")

    def withdraw(self, amount):
        if amount <= 0:
            print("Withdrawal amount must be positive.")
            return

        if amount <= self.__balance:
            self.__balance -= amount
            print("Withdrawal successful.")
        else:
            print("Insufficient balance.")

    def check_balance(self):
        print(f"{self.account_holder}, your balance is {self.__balance}")

account = BankAccount("Aman", 5000)
account.deposit(2000)
account.withdraw(1000)
account.check_balance()
```

### Output

```text
Amount deposited successfully.
Withdrawal successful.
Aman, your balance is 6000
```

### Line-by-Line Explanation

| Code | Explanation |
|---|---|
| `class BankAccount:` | Bank account ka blueprint. |
| `__init__(...)` | Account holder aur opening balance set karta hai. |
| `self.account_holder = account_holder` | Holder name save hota hai. |
| `self.__balance = balance` | Balance private-like variable mein save hota hai. |
| `deposit(self, amount)` | Deposit method amount receive karta hai. |
| `if amount <= 0:` | Invalid deposit amount check. |
| `self.__balance += amount` | Balance increase hota hai. |
| `withdraw(self, amount)` | Withdrawal method amount receive karta hai. |
| `if amount <= self.__balance:` | Sufficient balance check hota hai. |
| `self.__balance -= amount` | Balance decrease hota hai. |
| `check_balance(self)` | Current balance show karta hai. |
| `account = BankAccount("Aman", 5000)` | Account object create hota hai. |

---

# Module 13: Python Automation Basics

## Topics Covered

- OS module
- File automation
- Running system commands
- Mini Project
- Project 7: Bulk File Organizer

---

## 1. OS Module

### Theory Explanation

`os` module Python ko operating system ke saath kaam karne deta hai. Isse current folder check, folder create, files list aur path check kar sakte hain.

### Example Code

```python
import os

print("Current folder:", os.getcwd())
print("Files:", os.listdir())
```

### Output Example

```text
Current folder: C:\Users\Aman\Python
Files: ['app.py', 'notes.txt']
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `import os` | OS module import hota hai. |
| 3 | `print("Current folder:", os.getcwd())` | Current folder path print hota hai. |
| 4 | `print("Files:", os.listdir())` | Current folder ke files/folders list hote hain. |

---

## 2. File Automation

### Theory Explanation

File automation ka matlab file/folder related repetitive tasks ko Python se automate karna. Example: folders create karna, files move karna, files rename karna.

### Example Code

```python
import os

folder = "Reports"

if not os.path.exists(folder):
    os.mkdir(folder)
    print("Folder created.")
else:
    print("Folder already exists.")
```

### Output

```text
Folder created.
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `import os` | OS module import hota hai. |
| 3 | `folder = "Reports"` | Folder name variable mein store hota hai. |
| 5 | `if not os.path.exists(folder):` | Check hota hai folder exist nahi karta. |
| 6 | `os.mkdir(folder)` | New folder create hota hai. |
| 7 | `print("Folder created.")` | Success message. |
| 8 | `else:` | Agar folder already hai toh else chalega. |
| 9 | `print("Folder already exists.")` | Duplicate folder create nahi hota. |

---

## 3. Running System Commands

### Theory Explanation

Python se system commands run karne ke liye `subprocess` module use hota hai. Isse Python external commands execute kar sakta hai.

### Example Code

```python
import subprocess

result = subprocess.run(["echo", "Hello from Python"], capture_output=True, text=True)
print(result.stdout)
```

### Output

```text
Hello from Python
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `import subprocess` | System commands run karne ke liye module import hota hai. |
| 3 | `result = subprocess.run(...)` | Command execute hoti hai. |
| 3 | `["echo", "Hello from Python"]` | Command aur uska text argument list form mein diya gaya. |
| 3 | `capture_output=True` | Command output capture hota hai. |
| 3 | `text=True` | Output string format mein milta hai. |
| 4 | `print(result.stdout)` | Command ka output print hota hai. |

---

## Mini Project - Project 7: Bulk File Organizer

### Theory Explanation

Bulk File Organizer ek automation project hai jo files ko extension ke basis par folders mein arrange karta hai. Example: `.jpg` images folder mein, `.pdf` documents folder mein.

### Project Code

```python
import os
import shutil

source_folder = input("Enter folder path: ").strip()

file_types = {
    "Images": [".jpg", ".jpeg", ".png"],
    "Documents": [".pdf", ".txt", ".docx"],
    "PythonFiles": [".py"]
}

if not os.path.exists(source_folder):
    print("Folder does not exist.")
else:
    for filename in os.listdir(source_folder):
        file_path = os.path.join(source_folder, filename)

        if os.path.isfile(file_path):
            moved = False

            for folder_name, extensions in file_types.items():
                if any(filename.lower().endswith(ext) for ext in extensions):
                    target_folder = os.path.join(source_folder, folder_name)
                    os.makedirs(target_folder, exist_ok=True)
                    shutil.move(file_path, os.path.join(target_folder, filename))
                    moved = True
                    break

            if moved == False:
                target_folder = os.path.join(source_folder, "Others")
                os.makedirs(target_folder, exist_ok=True)
                shutil.move(file_path, os.path.join(target_folder, filename))

    print("Files organized successfully.")
```

### Output

```text
Enter folder path: C:\Users\Aman\Downloads\TestFiles
Files organized successfully.
```

### Line-by-Line Explanation

| Code | Explanation |
|---|---|
| `import os` | Folder/file check ke liye. |
| `import shutil` | Files move karne ke liye. |
| `source_folder = input(...).strip()` | User se folder path input hota hai. |
| `file_types = {...}` | Extension categories define hoti hain. |
| `if not os.path.exists(source_folder):` | Folder exist karta hai ya nahi check hota hai. |
| `os.listdir(source_folder)` | Folder ke files list hote hain. |
| `os.path.join(...)` | Safe file path create hota hai. |
| `os.path.isfile(file_path)` | Sirf files process hoti hain, folders skip. |
| `moved = False` | Track karta hai file move hui ya nahi. |
| `file_types.items()` | Har category par loop. |
| `endswith(ext)` | File extension match hoti hai. |
| `os.makedirs(..., exist_ok=True)` | Target folder create hota hai. |
| `shutil.move(...)` | File target folder mein move hoti hai. |

---

# Module 14: Communication using Python

## Topics Covered

- Sending Email using SMTP
- Sending SMS using APIs
- Sending WhatsApp messages (basic automation)
- Handling credentials securely
- Mini Project
- Project 8: Automated Notification Sender

---

## 1. Sending Email using SMTP

### Theory Explanation

SMTP ka full form Simple Mail Transfer Protocol hai. Python ka `smtplib` module SMTP server se connect karke email send karta hai.

### Example Code

```python
import smtplib
import os

sender_email = os.getenv("SENDER_EMAIL")
sender_password = os.getenv("SENDER_PASSWORD")
receiver_email = input("Enter receiver email: ").strip()
message = input("Enter message: ")

with smtplib.SMTP("smtp.gmail.com", 587) as server:
    server.starttls()
    server.login(sender_email, sender_password)
    server.sendmail(sender_email, receiver_email, message)

print("Email sent successfully.")
```

### Output

```text
Email sent successfully.
```

### Line-by-Line Explanation

| Code | Explanation |
|---|---|
| `import smtplib` | Email send karne ke liye module. |
| `import os` | Credentials environment variables se read karne ke liye. |
| `os.getenv("SENDER_EMAIL")` | Sender email safely read hota hai. |
| `os.getenv("SENDER_PASSWORD")` | Password/app password safely read hota hai. |
| `receiver_email = input(...).strip()` | Receiver email input hota hai. |
| `message = input(...)` | Email message input hota hai. |
| `smtplib.SMTP("smtp.gmail.com", 587)` | Gmail SMTP server se connection hota hai. |
| `server.starttls()` | Connection secure hota hai. |
| `server.login(...)` | Sender login hota hai. |
| `server.sendmail(...)` | Email send hoti hai. |

---

## 2. Sending SMS using APIs

### Theory Explanation

SMS send karne ke liye Twilio jaise API service ka use hota hai. API Python code ko external service se connect karne deti hai.

Install:

```bash
pip install twilio
```

### Example Code

```python
from twilio.rest import Client
import os

account_sid = os.getenv("TWILIO_ACCOUNT_SID")
auth_token = os.getenv("TWILIO_AUTH_TOKEN")
twilio_number = os.getenv("TWILIO_PHONE_NUMBER")

client = Client(account_sid, auth_token)

message = client.messages.create(
    body="Hello from Python",
    from_=twilio_number,
    to="+919999999999"
)

print("SMS sent:", message.sid)
```

### Output

```text
SMS sent: SMxxxxxxxxxxxxxxxx
```

### Line-by-Line Explanation

| Code | Explanation |
|---|---|
| `from twilio.rest import Client` | Twilio client import hota hai. |
| `import os` | Credentials read karne ke liye. |
| `os.getenv(...)` | Twilio secrets environment variables se read hote hain. |
| `client = Client(...)` | Twilio API client create hota hai. |
| `client.messages.create(...)` | SMS send request create hoti hai. |
| `body` | SMS ka text. |
| `from_` | Twilio sender number. |
| `to` | Receiver number. |
| `message.sid` | SMS tracking ID. |

---

## 3. Sending WhatsApp Messages (Basic Automation)

### Theory Explanation

WhatsApp basic automation ke liye `pywhatkit` library use kar sakte hain. Yeh WhatsApp Web open karke message send karne mein help karta hai.

Install:

```bash
pip install pywhatkit
```

### Example Code

```python
import pywhatkit

phone_number = "+919999999999"
message = "Hello, this is a Python WhatsApp message."

pywhatkit.sendwhatmsg_instantly(phone_number, message)
```

### Output

```text
WhatsApp Web opens and message sending process starts.
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `import pywhatkit` | WhatsApp automation library import hoti hai. |
| 3 | `phone_number = "+919999999999"` | Receiver number country code ke saath. |
| 4 | `message = "Hello..."` | Message text store hota hai. |
| 6 | `pywhatkit.sendwhatmsg_instantly(...)` | WhatsApp Web ke through message send process start hota hai. |

---

## 4. Handling Credentials Securely

### Theory Explanation

Credentials secret information hoti hai, jaise password, API key, auth token. Inhe code mein direct likhna unsafe hai. Environment variables use karna better hai.

### Example Code

```python
import os

email = os.getenv("SENDER_EMAIL")
password = os.getenv("SENDER_PASSWORD")

if email is None or password is None:
    print("Credentials missing.")
else:
    print("Credentials loaded safely.")
```

### Output

```text
Credentials loaded safely.
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `import os` | Environment variables read karne ke liye. |
| 3 | `email = os.getenv("SENDER_EMAIL")` | Email secret read hota hai. |
| 4 | `password = os.getenv("SENDER_PASSWORD")` | Password secret read hota hai. |
| 6 | `if email is None or password is None:` | Credentials missing check hota hai. |
| 7 | `print("Credentials missing.")` | Missing message print hota hai. |
| 8 | `else:` | Agar credentials available hain. |
| 9 | `print("Credentials loaded safely.")` | Success message print hota hai. |

---

## Mini Project - Project 8: Automated Notification Sender

### Theory Explanation

Automated Notification Sender ek menu-based project hai jisme user email, SMS ya WhatsApp notification send kar sakta hai.

### Project Code

```python
def show_menu():
    print("\n===== Automated Notification Sender =====")
    print("1. Send Email")
    print("2. Send SMS")
    print("3. Send WhatsApp Message")
    print("4. Exit")

while True:
    show_menu()
    choice = input("Enter choice: ").strip()

    if choice == "1":
        print("Email sending function will run here.")
    elif choice == "2":
        print("SMS sending function will run here.")
    elif choice == "3":
        print("WhatsApp sending function will run here.")
    elif choice == "4":
        print("Exiting notification sender.")
        break
    else:
        print("Invalid choice.")
```

### Output

```text
===== Automated Notification Sender =====
1. Send Email
2. Send SMS
3. Send WhatsApp Message
4. Exit
Enter choice: 4
Exiting notification sender.
```

### Line-by-Line Explanation

| Code | Explanation |
|---|---|
| `def show_menu():` | Menu display function. |
| `print(...)` | Options screen par show hote hain. |
| `while True:` | Menu repeat hota hai jab tak user exit na kare. |
| `choice = input(...).strip()` | User choice input hoti hai. |
| `if choice == "1":` | Email option selected. |
| `elif choice == "2":` | SMS option selected. |
| `elif choice == "3":` | WhatsApp option selected. |
| `elif choice == "4":` | Exit option selected. |
| `break` | Loop stop hota hai. |
| `else:` | Invalid input handle hota hai. |

---

# Module 15: Capstone Project - Student Management System (CLI-Based)

## Topics Covered

- Add new student records
- Delete student records
- Display all students
- Apply OOP concepts (class-based design)
- Update student details
- Search student by ID/Name
- Store data using file handling

---

## Capstone Project - Student Management System

### Theory Explanation

Student Management System ek CLI-based capstone project hai jo Module 9 se 14 tak ke concepts combine karta hai. Is project mein OOP class design use hota hai, file handling se data save hota hai, aur menu system se user operations select karta hai.

Features:

- Add student
- Display students
- Search by ID/name
- Delete student
- Update student
- Store data in file

### Project Code

```python
class Student:
    def __init__(self, student_id, name, course):
        self.student_id = student_id
        self.name = name
        self.course = course

    def to_line(self):
        return f"{self.student_id},{self.name},{self.course}\n"

class StudentManager:
    def __init__(self, filename):
        self.filename = filename

    def add_student(self):
        student_id = input("Enter ID: ").strip()
        name = input("Enter name: ").strip()
        course = input("Enter course: ").strip()

        student = Student(student_id, name, course)

        with open(self.filename, "a") as file:
            file.write(student.to_line())

        print("Student added.")

    def display_students(self):
        try:
            with open(self.filename, "r") as file:
                records = file.readlines()

            for record in records:
                student_id, name, course = record.strip().split(",")
                print(f"ID: {student_id} | Name: {name} | Course: {course}")

        except FileNotFoundError:
            print("No data file found.")

manager = StudentManager("students_data.txt")
manager.add_student()
manager.display_students()
```

### Output Example

```text
Enter ID: 101
Enter name: Aman
Enter course: Python
Student added.
ID: 101 | Name: Aman | Course: Python
```

### Line-by-Line Explanation

| Code | Explanation |
|---|---|
| `class Student:` | Student data ka blueprint. |
| `__init__(...)` | Student ID, name, course set karta hai. |
| `self.student_id = student_id` | Student ID object mein save hoti hai. |
| `self.name = name` | Name object mein save hota hai. |
| `self.course = course` | Course object mein save hota hai. |
| `to_line(self)` | Object ko file line format mein convert karta hai. |
| `class StudentManager:` | Student operations manage karne ki class. |
| `self.filename = filename` | Data file ka naam save hota hai. |
| `add_student(self)` | New student add karta hai. |
| `input(...).strip()` | User input clean karta hai. |
| `student = Student(...)` | Student object create hota hai. |
| `open(self.filename, "a")` | File append mode mein open hoti hai. |
| `file.write(student.to_line())` | Student file mein save hota hai. |
| `display_students(self)` | All students display karta hai. |
| `records = file.readlines()` | File ki lines read hoti hain. |
| `record.strip().split(",")` | File line ko separate values mein convert karta hai. |
| `except FileNotFoundError:` | File missing error handle hota hai. |
| `manager = StudentManager(...)` | Manager object create hota hai. |
| `manager.add_student()` | Add function call hota hai. |
| `manager.display_students()` | Display function call hota hai. |

---

## Final Summary

| Module | Main Learning |
|---|---|
| Module 9 | File read/write, modes, data storage, student record project |
| Module 10 | `try`, `except`, `finally`, error handling |
| Module 11 | Built-in and custom modules |
| Module 12 | OOP, class, object, constructor, inheritance, encapsulation |
| Module 13 | OS module, automation, system commands, file organizer |
| Module 14 | Email, SMS, WhatsApp, secure credentials, notification sender |
| Module 15 | CLI Student Management System with OOP and file handling |

Happy Coding.
