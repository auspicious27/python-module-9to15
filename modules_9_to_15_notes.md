# Python Modules 9 to 15 - Complete Hinglish Notes

File Handling, Exception Handling, Modules, OOP, Automation, Communication and CLI Capstone Project

Language style: Simple English with clear Hinglish explanation.

Goal: Is document ko padhkar learner concept samajh sake, code run kar sake, output samajh sake, aur har project ko explain bhi kar sake.

---

# Index - Kya Kya Seekhoge

| Module | Topic | Main Learning |
|---|---|---|
| Module 9 | File Handling | Files read/write/append, file modes, data storage, Student Record File System |
| Module 10 | Exception Handling | `try`, `except`, `finally`, error handling techniques |
| Module 11 | Modules and Libraries | Built-in modules, custom modules |
| Module 12 | Object-Oriented Programming | Classes, objects, constructors, inheritance, encapsulation, Bank Account System |
| Module 13 | Python Automation Basics | OS module, file automation, system commands, Bulk File Organizer |
| Module 14 | Communication using Python | Email, SMS APIs, WhatsApp messages, secure credentials, Notification Sender |
| Module 15 | Capstone Project | Student Management System using OOP and file handling |

---

# How to Read This Document

Har topic ko is format mein explain kiya gaya hai:

| Section | Meaning |
|---|---|
| 1. Theory Explanation | Topic kya hai, kyu use hota hai, real-world use kya hai |
| 2. Example Code | Topic ka practical runnable code |
| 3. Output | Code run karne par kya result aayega |
| 4. Line-by-Line Explanation | Code ki har line ka simple Hinglish explanation |
| 5. Common Mistakes | Beginners generally kahan galti karte hain |

Important teaching rule:

```text
Pehle theory samjhao -> phir code dikhao -> phir har line ka matlab explain karo.
```

Is document mein har topic ko isi flow mein samjhane ka target hai. Agar aap class mein padha rahe ho, toh pehle concept ka reason batao, phir code run karao, phir line-by-line explain karo.

---

# Practical Implementation Guide - Start Kaise Karna Hai

Is section ko dhyan se follow karo. Yeh beginner ke liye complete roadmap hai: folder kaise banana hai, file kaise save karni hai, command kaise run karni hai, output kahan aayega, aur project test kaise karna hai.

---

## 1. Required Setup

Sabse pehle system mein Python installed hona chahiye.

Check command:

```bash
python --version
```

Agar Windows mein `python` command work nahi karta, toh try karo:

```bash
py --version
```

Expected output:

```text
Python 3.12.0
```

Explanation:

| Command | Meaning |
|---|---|
| `python --version` | System mein installed Python version check karta hai |
| `py --version` | Windows Python launcher se version check karta hai |
| `Python 3.12.0` | Example output hai, aapke system mein version alag ho sakta hai |

Important:

Python 3.x version hona chahiye. Python 2 use mat karo.

---

## 2. Project Folder Kaise Banana Hai

Beginner ke liye best practice hai ki har module/project ka separate folder banao.

Example folder structure:

```text
Python_Modules_9_to_15/
    module_9_file_handling/
    module_10_exception_handling/
    module_11_modules_libraries/
    module_12_oop/
    module_13_automation/
    module_14_communication/
    module_15_capstone/
```

Windows par folder banana:

```bash
mkdir Python_Modules_9_to_15
cd Python_Modules_9_to_15
```

Line-by-line explanation:

| Command | Explanation |
|---|---|
| `mkdir Python_Modules_9_to_15` | New folder create karta hai jahan saara code rakhenge |
| `cd Python_Modules_9_to_15` | Us folder ke andar enter karta hai |

Hinglish:

`mkdir` ka matlab make directory. `cd` ka matlab change directory. Matlab pehle folder banao, phir uske andar jao.

---

## 3. Code File Kaise Save Karni Hai

Python file ka extension hamesha `.py` hota hai.

Example:

```text
student_record_system.py
```

Rules:

| Rule | Correct | Wrong |
|---|---|---|
| File extension `.py` rakho | `app.py` | `app.txt` |
| Spaces avoid karo | `student_app.py` | `student app.py` |
| Meaningful name rakho | `bank_account.py` | `abc.py` |

VS Code mein save karne ka simple flow:

1. VS Code open karo.
2. `File > Open Folder` select karo.
3. Apna project folder open karo.
4. New file create karo.
5. File ka naam `.py` extension ke saath save karo.
6. Code paste/write karo.
7. `Ctrl + S` press karke save karo.

---

## 4. Python File Run Kaise Karni Hai

Terminal/Command Prompt mein file ke folder ke andar jao, phir run command use karo.

Example:

```bash
python student_record_system.py
```

Windows alternative:

```bash
py student_record_system.py
```

Line-by-line meaning:

| Part | Explanation |
|---|---|
| `python` | Python interpreter ko start karta hai |
| `student_record_system.py` | Yeh woh file hai jisko run karna hai |
| `py` | Windows Python launcher, agar `python` command work na kare |

Important:

Agar terminal bolta hai `No such file or directory`, iska matlab aap wrong folder mein ho ya file ka naam galat type hua hai.

---

## 5. Har Project Mein Kya Save Karna Hai

| Project | Folder Name | Python File Name | Data File Automatically Banegi? |
|---|---|---|---|
| Project 5 Student Record File System | `module_9_file_handling` | `student_record_system.py` | Yes, `students.txt` |
| Project 6 Bank Account System | `module_12_oop` | `bank_account_system.py` | No |
| Project 7 Bulk File Organizer | `module_13_automation` | `bulk_file_organizer.py` | No, files move hongi |
| Project 8 Notification Sender | `module_14_communication` | `notification_sender.py` | No |
| Module 15 Capstone | `module_15_capstone` | `student_management_system.py` | Yes, `students_data.txt` |

Data file ka meaning:

| File | Use |
|---|---|
| `students.txt` | Project 5 ke student records save karegi |
| `students_data.txt` | Capstone project ke full student records save karegi |

Important:

Data files manually create karna zaroori nahi. Code jab run hoga aur data save karega, tab file automatically create ho jaayegi.

---

## 6. Implementation Flow - Code Kaise Sochna Hai

Har project ko banate time yeh 5-step flow follow karo:

| Step | Question | Example |
|---|---|---|
| 1 | Input kya hai? | Student ID, name, course |
| 2 | Validation kya hai? | Empty field allowed nahi |
| 3 | Processing kya hai? | Data file mein save karna |
| 4 | Output kya hai? | Success/error message |
| 5 | Data save hoga? | `.txt` file mein record store hoga |

Example: Student add karna

```text
Input: ID, name, course
Validation: Koi field empty nahi honi chahiye
Process: File append mode mein open karo
Output: Student added successfully
Storage: students.txt
```

---

## 7. Common Run Errors and Fix

| Error | Reason | Fix |
|---|---|---|
| `python is not recognized` | Python PATH mein nahi hai | Python reinstall karo aur Add to PATH select karo |
| `No such file or directory` | Wrong folder ya wrong file name | `cd` se correct folder mein jao |
| `FileNotFoundError` | File read kar rahe ho but file exist nahi karti | Pehle file create/write karo ya exception handle karo |
| `ModuleNotFoundError` | Library installed nahi hai | `pip install library_name` |
| `ValueError` | Wrong input type | Input validation ya try-except use karo |

---

## 8. External Libraries Kab Install Karni Hain

Most modules built-in hain. Kuch communication libraries install karni padti hain.

| Library | Install Command | Use |
|---|---|---|
| `twilio` | `pip install twilio` | SMS send karne ke liye |
| `pywhatkit` | `pip install pywhatkit` | WhatsApp basic automation ke liye |

Install command:

```bash
pip install twilio pywhatkit
```

Line-by-line explanation:

| Part | Meaning |
|---|---|
| `pip` | Python package installer |
| `install` | New package install karne ka command |
| `twilio` | SMS API library |
| `pywhatkit` | WhatsApp automation/helper library |

---

## 9. Credentials Kaise Set Karne Hain

Communication projects mein credentials code ke andar direct nahi likhne.

Bad:

```python
password = "my_real_password"
```

Good:

```python
import os
password = os.getenv("SENDER_PASSWORD")
```

Windows Command Prompt mein environment variable set karna:

```bash
set SENDER_EMAIL=your_email@gmail.com
set SENDER_PASSWORD=your_app_password
set TWILIO_ACCOUNT_SID=your_sid
set TWILIO_AUTH_TOKEN=your_token
set TWILIO_PHONE_NUMBER=your_twilio_number
```

PowerShell mein:

```powershell
$env:SENDER_EMAIL="your_email@gmail.com"
$env:SENDER_PASSWORD="your_app_password"
$env:TWILIO_ACCOUNT_SID="your_sid"
$env:TWILIO_AUTH_TOKEN="your_token"
$env:TWILIO_PHONE_NUMBER="your_twilio_number"
```

Important:

Yeh values terminal session ke liye set hoti hain. Terminal close karne ke baad dobara set karni pad sakti hain.

---

## 10. Project Testing Kaise Karna Hai

Project run karne ke baad sirf happy path test mat karo. Galat input bhi test karo.

Example tests:

| Project | Test |
|---|---|
| Student Record | Empty name enter karo |
| Student Record | Same ID add karke behavior check karo |
| Exception Handling | Number ki jagah `abc` enter karo |
| Bank Account | Balance se zyada withdraw karo |
| File Organizer | Wrong folder path enter karo |
| Notification Sender | Missing credentials ke saath run karo |
| Capstone | Search/delete/update invalid ID ke saath test karo |

Why:

Real users hamesha perfect input nahi dete. Good program galat input ko handle karta hai.

---

# Topic-Wise Required Format - Theory, Example Code, Line Explanation

Is section ka purpose hai ki har important topic ek fixed teaching format mein mile. Aap class mein exactly isi pattern se padha sakte ho:

```text
1. Theory Explanation
2. Example Code
3. Output
4. Line-by-Line Explanation
```

---

## Topic 1 - File Write Operation

### Theory Explanation

File write operation ka use tab hota hai jab hume Python se kisi file mein data save karna ho. Agar program close ho jaaye, normal variable ka data delete ho jaata hai. Lekin file mein written data permanently save rehta hai.

Real-world use:

| Example | Explanation |
|---|---|
| Student register | Student names file mein save karna |
| Billing app | Bills history save karna |
| Notes app | User notes save karna |

Technical point:

`w` mode file ko write mode mein open karta hai. Agar file exist nahi karti toh create hoti hai. Agar file exist karti hai toh old data overwrite ho sakta hai.

### Example Code

```python
with open("demo.txt", "w") as file:
    file.write("Hello Python")

print("Data saved.")
```

### Output

```text
Data saved.
```

File content:

```text
Hello Python
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `with open("demo.txt", "w") as file:` | `demo.txt` file write mode mein open hoti hai. `with` file ko automatically close karega. |
| 2 | `file.write("Hello Python")` | File ke andar `Hello Python` text write hota hai. |
| 4 | `print("Data saved.")` | User ko success message show hota hai. |

---

## Topic 2 - File Read Operation

### Theory Explanation

File read operation ka use saved data ko wapas program mein laane ke liye hota hai. Jaise register padhkar student names dekhte hain, waise Python file read karke data screen par show kar sakta hai.

Technical point:

`r` mode file ko read mode mein open karta hai. File exist honi chahiye, warna `FileNotFoundError` aa sakta hai.

### Example Code

```python
with open("demo.txt", "r") as file:
    data = file.read()

print(data)
```

### Output

```text
Hello Python
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `with open("demo.txt", "r") as file:` | Existing file read mode mein open hoti hai. |
| 2 | `data = file.read()` | File ka pura content read karke `data` variable mein store hota hai. |
| 4 | `print(data)` | File se read kiya hua content screen par print hota hai. |

---

## Topic 3 - try except finally

### Theory Explanation

`try-except-finally` ka use error handling ke liye hota hai. Agar code mein error aane ka chance hai, toh us code ko `try` block mein rakhte hain. Error aaye toh `except` block handle karta hai. `finally` block hamesha run hota hai.

Real-world analogy:

ATM mein user wrong input de sakta hai. ATM crash nahi karta, balki message show karta hai. Python mein `except` wahi message system hai.

### Example Code

```python
try:
    number = int(input("Enter number: "))
    print("Number is:", number)

except ValueError:
    print("Please enter a valid number.")

finally:
    print("Input process completed.")
```

### Output Example

```text
Enter number: abc
Please enter a valid number.
Input process completed.
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `try:` | Risky code start hota hai. |
| 2 | `number = int(input("Enter number: "))` | User input ko integer mein convert karne ki koshish hoti hai. |
| 3 | `print("Number is:", number)` | Agar input valid hai toh number print hota hai. |
| 5 | `except ValueError:` | Agar user number ki jagah text enter kare, toh yeh block run hota hai. |
| 6 | `print("Please enter a valid number.")` | User-friendly error message show hota hai. |
| 8 | `finally:` | Yeh block error aaye ya na aaye, hamesha chalega. |
| 9 | `print("Input process completed.")` | Final message print hota hai. |

---

## Topic 4 - Built-in Modules

### Theory Explanation

Built-in modules Python ke ready-made tools hote hain. Inhe install karne ki zaroorat nahi hoti. Bas `import` karke use kar sakte hain.

Real-world analogy:

Module ek toolbox jaisa hai. Agar hume random number chahiye, toh `random` toolbox use karte hain. Agar date/time chahiye, toh `datetime` toolbox use karte hain.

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
| 1 | `import random` | Random number generate karne ke liye module import hota hai. |
| 2 | `import datetime` | Date/time ke liye module import hota hai. |
| 4 | `otp = random.randint(100000, 999999)` | 6 digit random OTP generate hota hai. |
| 5 | `today = datetime.date.today()` | Current date get hoti hai. |
| 7 | `print("OTP:", otp)` | OTP print hota hai. |
| 8 | `print("Date:", today)` | Date print hoti hai. |

---

## Topic 5 - Custom Modules

### Theory Explanation

Custom module ka matlab apni Python file ko module ki tarah use karna. Agar ek file mein functions likhe hain, toh doosri file mein import karke use kar sakte hain.

Real-world use:

Large project mein saara code ek file mein rakhna messy ho jaata hai. Custom modules code ko organize karte hain.

### Example Code

File 1: `math_tools.py`

```python
def add(a, b):
    return a + b
```

File 2: `main.py`

```python
import math_tools

result = math_tools.add(10, 5)
print("Result:", result)
```

### Output

```text
Result: 15
```

### Line-by-Line Explanation

| Code | Explanation |
|---|---|
| `def add(a, b):` | `math_tools.py` file mein add function define hota hai. |
| `return a + b` | Function addition result return karta hai. |
| `import math_tools` | `main.py` mein custom module import hota hai. |
| `result = math_tools.add(10, 5)` | Imported module ka add function call hota hai. |
| `print("Result:", result)` | Final result print hota hai. |

---

## Topic 6 - Classes and Objects

### Theory Explanation

Class ek blueprint hoti hai aur object us blueprint se bana actual item hota hai. Jaise student admission form ka format class hai, aur Aman ka filled form object hai.

Technical point:

Class data aur functions ko ek saath group karti hai. Class ke andar variable ko attribute bolte hain, aur function ko method bolte hain.

### Example Code

```python
class Student:
    def __init__(self, name):
        self.name = name

    def show_name(self):
        print("Student name:", self.name)

student1 = Student("Aman")
student1.show_name()
```

### Output

```text
Student name: Aman
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `class Student:` | Student blueprint create hota hai. |
| 2 | `def __init__(self, name):` | Constructor define hota hai, object create hote hi run hota hai. |
| 3 | `self.name = name` | Current object ke andar name save hota hai. |
| 5 | `def show_name(self):` | Student ka name show karne ka method. |
| 6 | `print("Student name:", self.name)` | Object ke andar saved name print hota hai. |
| 8 | `student1 = Student("Aman")` | Student class ka object create hota hai. |
| 9 | `student1.show_name()` | Object ka method call hota hai. |

---

## Topic 7 - Inheritance

### Theory Explanation

Inheritance ka matlab ek class doosri class ke features use kar sakti hai. Parent class common features rakhti hai, child class specific features add karti hai.

Real-world example:

Person parent class ho sakti hai. Student aur Teacher child classes ho sakti hain. Dono ke paas name hota hai, lekin student ke paas course aur teacher ke paas subject ho sakta hai.

### Example Code

```python
class Person:
    def show_type(self):
        print("I am a person.")

class Student(Person):
    def show_role(self):
        print("I am a student.")

s1 = Student()
s1.show_type()
s1.show_role()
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
| 2 | `def show_type(self):` | Parent class ka method define hota hai. |
| 5 | `class Student(Person):` | Student class Person class se inherit kar rahi hai. |
| 6 | `def show_role(self):` | Student class ka own method define hota hai. |
| 9 | `s1 = Student()` | Student object create hota hai. |
| 10 | `s1.show_type()` | Parent class ka method child object se call hota hai. |
| 11 | `s1.show_role()` | Child class ka method call hota hai. |

---

## Topic 8 - OS Module and File Automation

### Theory Explanation

OS module Python ko operating system ke saath interact karne deta hai. Isse folder create karna, files list karna, path check karna, file rename karna jaise kaam kar sakte hain.

Real-world use:

Downloads folder clean karna, reports folder create karna, files rename karna, backup banana.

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
| 3 | `folder = "Reports"` | Folder name variable mein store hai. |
| 5 | `if not os.path.exists(folder):` | Check hota hai folder already exist nahi karta. |
| 6 | `os.mkdir(folder)` | New folder create hota hai. |
| 7 | `print("Folder created.")` | Success message show hota hai. |
| 8 | `else:` | Agar folder already exist karta hai toh else chalega. |
| 9 | `print("Folder already exists.")` | Duplicate folder create nahi hota. |

---

## Topic 9 - Sending Email using SMTP

### Theory Explanation

SMTP email send karne ka protocol hai. Python ka `smtplib` module SMTP server se connect hota hai aur email send karta hai.

Real-world use:

Class reminder, report email, payment confirmation, attendance alert.

Technical flow:

```text
Python code -> SMTP server -> Receiver inbox
```

### Example Code

```python
import smtplib

sender = "your_email@gmail.com"
receiver = "receiver@gmail.com"
message = "Hello from Python"

with smtplib.SMTP("smtp.gmail.com", 587) as server:
    server.starttls()
    server.login(sender, "app_password")
    server.sendmail(sender, receiver, message)

print("Email sent.")
```

### Output

```text
Email sent.
```

### Line-by-Line Explanation

| Line | Code | Explanation |
|---|---|---|
| 1 | `import smtplib` | Email send karne ke liye SMTP module import hota hai. |
| 3 | `sender = "your_email@gmail.com"` | Sender email store hota hai. Real project mein environment variable use karna better hai. |
| 4 | `receiver = "receiver@gmail.com"` | Receiver email store hota hai. |
| 5 | `message = "Hello from Python"` | Email body/message store hota hai. |
| 7 | `with smtplib.SMTP("smtp.gmail.com", 587) as server:` | Gmail SMTP server se connection create hota hai. |
| 8 | `server.starttls()` | Connection secure hota hai. |
| 9 | `server.login(sender, "app_password")` | Sender account login hota hai. |
| 10 | `server.sendmail(sender, receiver, message)` | Email send hoti hai. |
| 12 | `print("Email sent.")` | Success message print hota hai. |

Security note:

Password code mein direct mat likho. `os.getenv()` use karo.

---

## Topic 10 - Handling Credentials Securely

### Theory Explanation

Credentials secret information hoti hai, jaise password, API key, auth token. Inhe code mein direct likhna risky hai, especially agar code GitHub par push hota hai.

Good practice:

Use environment variables.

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
| 1 | `import os` | Environment variables read karne ke liye OS module import hota hai. |
| 3 | `email = os.getenv("SENDER_EMAIL")` | Sender email environment variable se read hota hai. |
| 4 | `password = os.getenv("SENDER_PASSWORD")` | Password environment variable se read hota hai. |
| 6 | `if email is None or password is None:` | Check hota hai credentials set hain ya missing. |
| 7 | `print("Credentials missing.")` | Missing credentials ke liye message. |
| 8 | `else:` | Agar credentials available hain toh else chalega. |
| 9 | `print("Credentials loaded safely.")` | Safe loading confirmation print hota hai. |

---

# Module 9 - File Handling

## Learning Goal

Is module ke baad learner samjhega:

- Python se file kaise create karte hain.
- File mein data kaise write karte hain.
- File se data kaise read karte hain.
- Existing file mein new data kaise append karte hain.
- File modes ka meaning kya hota hai.
- Data ko simple text, CSV-style aur JSON-style format mein kaise store karte hain.
- Student Record File System project kaise banta hai.

---

## 1. File Handling Kya Hoti Hai?

Simple English:

File handling means working with files using Python. We can create files, write data, read data, update data and store records permanently.

Hinglish:

File handling ka matlab hai Python code se files ke saath kaam karna. Normal variable mein data program close hote hi chala jaata hai, lekin file mein save data program close hone ke baad bhi available rehta hai.

Real-world examples:

| Situation | File Handling Use |
|---|---|
| Student app | Student records save karna |
| Billing app | Bill history save karna |
| Login app | Usernames save karna |
| Notes app | User notes save karna |
| Automation | Report files create karna |

---

## 2. File Open Syntax

```python
file = open("filename.txt", "mode")
```

Syntax breakdown:

| Part | Meaning |
|---|---|
| `open()` | Python ka built-in function jo file open karta hai |
| `"filename.txt"` | File ka naam |
| `"mode"` | File kis purpose ke liye open ho rahi hai |
| `file` | File object, jiske through read/write karte hain |

Important:

File open karne ke baad close karna zaroori hota hai:

```python
file.close()
```

Better method:

```python
with open("filename.txt", "mode") as file:
    # file operation
```

`with open()` use karne se file automatically close ho jaati hai.

---

## 3. File Modes

| Mode | Full Form | Meaning |
|---|---|---|
| `r` | Read | File read karne ke liye. File exist honi chahiye. |
| `w` | Write | File mein data write karne ke liye. Old data overwrite ho sakta hai. |
| `a` | Append | Existing file ke end mein new data add karne ke liye. |
| `x` | Create | New file create karne ke liye. File already exist hui toh error. |
| `r+` | Read and Write | Existing file read aur write dono ke liye. |
| `w+` | Write and Read | File overwrite karke read/write ke liye. |
| `a+` | Append and Read | End mein data add karne aur read karne ke liye. |

Beginner rule:

| Need | Use |
|---|---|
| Data read karna hai | `r` |
| New file ya overwrite karna hai | `w` |
| Existing data ke end mein add karna hai | `a` |

---

## 4. Writing Data to a File

Code:

```python
with open("notes.txt", "w") as file:
    file.write("Python file handling is easy.")

print("Data written successfully.")
```

Output:

```text
Data written successfully.
```

File content:

```text
Python file handling is easy.
```

Line-by-line explanation:

| Line | Code | Explanation |
|---|---|---|
| 1 | `with open("notes.txt", "w") as file:` | `notes.txt` file write mode mein open ho rahi hai. Agar file exist nahi karti toh create hogi. Agar exist karti hai toh old data replace ho jayega. |
| 2 | `file.write("Python file handling is easy.")` | File ke andar text write ho raha hai. |
| 4 | `print("Data written successfully.")` | User ko confirmation message diya ja raha hai. |

Common mistake:

`w` mode old data delete kar sakta hai. Agar old data preserve karna hai toh `a` mode use karo.

---

## 5. Reading Data from a File

Code:

```python
with open("notes.txt", "r") as file:
    data = file.read()

print(data)
```

Output:

```text
Python file handling is easy.
```

Line-by-line explanation:

| Line | Code | Explanation |
|---|---|---|
| 1 | `with open("notes.txt", "r") as file:` | File read mode mein open hoti hai. File exist honi chahiye. |
| 2 | `data = file.read()` | File ka pura content read karke `data` variable mein store hota hai. |
| 4 | `print(data)` | File ka content screen par print hota hai. |

Common mistake:

Agar file exist nahi karti aur aap `r` mode use karte ho, toh `FileNotFoundError` aayega.

---

## 6. Appending Data to a File

Code:

```python
with open("notes.txt", "a") as file:
    file.write("\nNew line added.")

print("New data appended.")
```

Output:

```text
New data appended.
```

File content:

```text
Python file handling is easy.
New line added.
```

Line-by-line explanation:

| Line | Code | Explanation |
|---|---|---|
| 1 | `with open("notes.txt", "a") as file:` | File append mode mein open hoti hai. New data file ke end mein add hota hai. |
| 2 | `file.write("\nNew line added.")` | `\n` new line banata hai. Uske baad text add hota hai. |
| 4 | `print("New data appended.")` | Success message print hota hai. |

---

## 7. Data Storage Techniques

Python projects mein data multiple formats mein store kar sakte hain.

| Technique | Example | Use Case |
|---|---|---|
| Plain text | `Aman is learning Python` | Simple notes |
| CSV-style | `101,Aman,Python` | Student records |
| JSON | `{"id": 101, "name": "Aman"}` | Structured data |

CSV-style data beginner projects ke liye easy hota hai.

Example:

```text
101,Aman,Python
102,Sara,Flask
103,Ravi,Automation
```

Is format mein:

| Part | Meaning |
|---|---|
| `101` | Student ID |
| `Aman` | Student name |
| `Python` | Course |

---

## Mini Project - Project 5: Student Record File System

## Project Goal

Ek CLI-based Student Record File System banana hai jisme user:

- Student add kar sake.
- All students display kar sake.
- Student ID se search kar sake.
- Data file mein permanently save ho.

CLI ka matlab command line interface. User terminal mein option choose karega.

---

## Project Code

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

    print("Student record added successfully.")

def display_students():
    try:
        with open(FILENAME, "r") as file:
            records = file.readlines()

        if len(records) == 0:
            print("No student records found.")
            return

        print("\nStudent Records:")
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
                    print(f"Student found: {name} is enrolled in {course}")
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

    choice = input("Enter your choice: ").strip()

    if choice == "1":
        add_student()
    elif choice == "2":
        display_students()
    elif choice == "3":
        search_student()
    elif choice == "4":
        print("Thank you for using Student Record File System.")
        break
    else:
        print("Invalid choice. Please enter 1 to 4.")
```

---

## How to Run

Save file:

```text
student_record_system.py
```

Run:

```bash
python student_record_system.py
```

Sample output:

```text
===== Student Record File System =====
1. Add Student
2. Display Students
3. Search Student
4. Exit
Enter your choice: 1
Enter student ID: 101
Enter student name: Aman
Enter course name: Python
Student record added successfully.
```

After running:

Program same folder mein `students.txt` file create karega.

Example `students.txt` content:

```text
101,Aman,Python
102,Sara,Flask
```

Project implementation flow:

| Step | What You Do | What Program Does |
|---|---|---|
| 1 | File `student_record_system.py` save karo | Python code ready hota hai |
| 2 | Program run karo | Menu terminal mein show hota hai |
| 3 | Choice `1` select karo | `add_student()` function call hota hai |
| 4 | ID, name, course enter karo | Data validate hota hai |
| 5 | Data valid hai | Record `students.txt` mein append hota hai |
| 6 | Choice `2` select karo | File read hoti hai aur records display hote hain |
| 7 | Choice `3` select karo | ID ke basis par record search hota hai |
| 8 | Choice `4` select karo | Program exit hota hai |

What to explain while teaching:

- `students.txt` database ki tarah kaam kar raha hai.
- Har student ek line mein store hota hai.
- Comma `,` fields ko separate karta hai.
- `append` mode old records ko delete nahi karta.
- `try-except` file missing error handle karta hai.

---

## Project Line-by-Line Explanation

| Code | Detailed Explanation |
|---|---|
| `FILENAME = "students.txt"` | File name constant mein store kiya. Agar future mein file ka naam change karna ho toh ek hi jagah change karna padega. |
| `def add_student():` | Student add karne ke liye function banaya. |
| `student_id = input(...).strip()` | User se student ID li. `strip()` extra spaces remove karta hai. |
| `name = input(...).strip()` | User se name liya aur spaces clean kiye. |
| `course = input(...).strip()` | User se course name liya. |
| `if student_id == "" or name == "" or course == "":` | Check karta hai ki koi field empty toh nahi. |
| `print("All fields are required.")` | Empty input ke case mein message show hota hai. |
| `return` | Function yahin stop ho jaata hai. Empty data file mein save nahi hota. |
| `with open(FILENAME, "a") as file:` | File append mode mein open hoti hai, taaki new student old records ke end mein add ho. |
| `file.write(f"{student_id},{name},{course}\n")` | Student record CSV-style line ke form mein save hota hai. |
| `def display_students():` | Saare records display karne ke liye function. |
| `try:` | File read karte waqt error aa sakta hai, isliye risky code try block mein hai. |
| `records = file.readlines()` | File ki saari lines list ke form mein read hoti hain. |
| `if len(records) == 0:` | Check karta hai file empty hai ya nahi. |
| `for record in records:` | Har record par loop chalega. |
| `record.strip().split(",")` | Newline remove hota hai, phir comma ke basis par values separate hoti hain. |
| `except FileNotFoundError:` | Agar file exist nahi karti toh program crash nahi karega. |
| `def search_student():` | Student search karne ke liye function. |
| `found = False` | Starting mein assume kiya student nahi mila. |
| `if student_id == search_id:` | Current record ka ID user ke search ID se compare hota hai. |
| `found = True` | Match milne par flag true hota hai. |
| `break` | Match mil gaya, ab loop continue karne ki zaroorat nahi. |
| `while True:` | Menu baar-baar show karne ke liye infinite loop. |
| `choice = input(...).strip()` | User se menu choice li. |
| `if choice == "1":` | Add student option selected. |
| `elif choice == "4":` | Exit option selected. |
| `break` | Loop stop hota hai aur program end hota hai. |

---

# Module 10 - Exception Handling

## Learning Goal

Is module ke baad learner samjhega:

- Error aur exception mein basic difference.
- `try`, `except`, `finally` ka use.
- Program crash hone se kaise bachaya jaata hai.
- User-friendly error messages kaise dete hain.
- File handling ke saath exception handling ka use.

---

## 1. Exception Handling Kya Hai?

Simple English:

Exception handling means handling runtime errors in a controlled way so that the program does not crash suddenly.

Hinglish:

Program chal raha hota hai aur beech mein error aa jaata hai. Agar error handle nahi kiya, toh program crash ho jaata hai. Exception handling se hum error ko catch karke user ko proper message dikha sakte hain.

Real-world examples:

| Situation | Possible Error |
|---|---|
| User number ki jagah text enter kare | `ValueError` |
| File exist nahi karti | `FileNotFoundError` |
| Zero se divide kare | `ZeroDivisionError` |
| API down ho | Request error |

---

## 2. try, except, finally Syntax

```python
try:
    risky_code
except ErrorType:
    error_message
finally:
    cleanup_code
```

Syntax breakdown:

| Part | Meaning |
|---|---|
| `try` | Jahan error aa sakta hai woh code |
| `except` | Error handle karne ka block |
| `finally` | Error aaye ya na aaye, yeh block hamesha run hota hai |

---

## 3. Example - Divide Two Numbers

Code:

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
    print("Program finished.")
```

Output example 1:

```text
Enter first number: 10
Enter second number: 2
Result: 5.0
Program finished.
```

Output example 2:

```text
Enter first number: 10
Enter second number: 0
Cannot divide by zero.
Program finished.
```

Line-by-line explanation:

| Code | Explanation |
|---|---|
| `try:` | Risky code start. User wrong input de sakta hai ya zero divide ho sakta hai. |
| `num1 = int(input(...))` | User input text hota hai. `int()` usko number mein convert karta hai. |
| `num2 = int(input(...))` | Second number input hota hai. |
| `result = num1 / num2` | Division perform hoti hai. Agar `num2` zero hai toh error aayega. |
| `print("Result:", result)` | Result print hota hai agar koi error nahi aaya. |
| `except ValueError:` | Agar user text enter kare jaise `abc`, toh yeh block chalega. |
| `except ZeroDivisionError:` | Agar user second number zero de, toh yeh block chalega. |
| `finally:` | Yeh block hamesha chalega. |
| `print("Program finished.")` | Final message show hota hai. |

---

## 4. Error Handling Techniques

| Technique | Use |
|---|---|
| Specific except | Exact error handle karo |
| General except | Unknown errors handle karo |
| Input validation | Error aane se pehle check karo |
| User-friendly messages | Technical error ko simple message mein show karo |
| Logging | Error ko file mein save karo |

Better pattern:

```python
try:
    age = int(input("Enter age: "))

    if age < 0:
        print("Age cannot be negative.")
    else:
        print("Age:", age)

except ValueError:
    print("Invalid input. Please enter a valid number.")
```

Line-by-line explanation:

| Code | Explanation |
|---|---|
| `age = int(input(...))` | User input number mein convert hota hai. |
| `if age < 0:` | Negative age logically invalid hai, isliye validation. |
| `except ValueError:` | Agar input number nahi hai toh yeh block run hota hai. |

---

# Module 11 - Modules and Libraries

## Learning Goal

Is module ke baad learner samjhega:

- Module kya hota hai.
- Library kya hoti hai.
- Built-in modules kaise use karte hain.
- Custom module kaise create karte hain.
- Code ko multiple files mein organize kaise karte hain.

---

## 1. Module Kya Hota Hai?

Simple English:

A module is a Python file that contains reusable code like functions, variables or classes.

Hinglish:

Module basically ek `.py` file hoti hai jisme functions/classes likhe hote hain. Hum us file ko doosri Python file mein import karke use kar sakte hain.

Example:

```text
math.py, random.py, datetime.py
```

---

## 2. Built-in Modules

Python ke saath kuch modules already installed aate hain.

| Module | Use |
|---|---|
| `math` | Mathematical functions |
| `random` | Random numbers |
| `datetime` | Date and time |
| `os` | Operating system tasks |
| `sys` | Python system related info |

Example:

```python
import math
import random
import datetime

print(math.sqrt(25))
print(random.randint(1, 10))
print(datetime.datetime.now())
```

Line-by-line explanation:

| Code | Explanation |
|---|---|
| `import math` | Math module import hota hai. |
| `import random` | Random module import hota hai. |
| `import datetime` | Date/time module import hota hai. |
| `math.sqrt(25)` | 25 ka square root calculate hota hai. |
| `random.randint(1, 10)` | 1 se 10 ke beech random number generate hota hai. |
| `datetime.datetime.now()` | Current date and time return hota hai. |

---

## 3. Creating Custom Modules

Step 1: Create file `calculator.py`

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b
```

Step 2: Create file `main.py`

```python
import calculator

print(calculator.add(10, 5))
print(calculator.subtract(10, 5))
```

Output:

```text
15
5
```

Line-by-line explanation:

| Code | Explanation |
|---|---|
| `def add(a, b):` | Custom module ke andar add function define hua. |
| `return a + b` | Addition result return hota hai. |
| `import calculator` | `calculator.py` file module ke form mein import hoti hai. |
| `calculator.add(10, 5)` | Imported module ke add function ko call kiya gaya. |

Important:

`calculator.py` aur `main.py` same folder mein hone chahiye.

---

# Module 12 - Object-Oriented Programming

## Learning Goal

Is module ke baad learner samjhega:

- Class kya hoti hai.
- Object kya hota hai.
- Constructor ka use.
- Inheritance ka concept.
- Encapsulation ka concept.
- Bank Account System project.

---

## 1. OOP Kya Hai?

Simple English:

Object-Oriented Programming is a way of writing code using classes and objects.

Hinglish:

OOP mein hum real-world cheezon ko class aur object ke form mein represent karte hain.

Example:

| Real World | OOP |
|---|---|
| Student form design | Class |
| Aman ka student record | Object |
| Name, age, course | Attributes |
| Display details | Method |

---

## 2. Classes and Objects

Code:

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

Output:

```text
Name: Aman
Course: Python
```

Line-by-line explanation:

| Code | Explanation |
|---|---|
| `class Student:` | Student naam ki class create hoti hai. Class blueprint hoti hai. |
| `def __init__(self, name, course):` | Constructor. Object create hote hi automatically run hota hai. |
| `self.name = name` | Object ke andar name save hota hai. |
| `self.course = course` | Object ke andar course save hota hai. |
| `def show_details(self):` | Method define hota hai. Method class ke andar function hota hai. |
| `student1 = Student("Aman", "Python")` | Student class ka object create hota hai. |
| `student1.show_details()` | Object ka method call hota hai. |

---

## 3. Inheritance

Inheritance ka matlab ek class doosri class ke features inherit kar sakti hai.

Code:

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

Output:

```text
I am a person.
I am a student.
```

Explanation:

| Code | Explanation |
|---|---|
| `class Person:` | Parent class define hui. |
| `class Student(Person):` | Student class Person class se inherit kar rahi hai. |
| `s1.show_person()` | Parent class ka method child object se call ho raha hai. |
| `s1.show_student()` | Child class ka own method call ho raha hai. |

---

## 4. Encapsulation

Encapsulation ka matlab data ko controlled access dena. Python mein private-like variable ke liye double underscore use kar sakte hain.

Code:

```python
class Account:
    def __init__(self, balance):
        self.__balance = balance

    def show_balance(self):
        print("Balance:", self.__balance)

account = Account(5000)
account.show_balance()
```

Line-by-line explanation:

| Code | Explanation |
|---|---|
| `self.__balance = balance` | Double underscore variable ko class ke bahar direct access se protect karta hai. |
| `show_balance()` | Balance ko controlled way mein show karta hai. |

---

## Mini Project - Project 6: Bank Account System

## Project Code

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

## How to Save and Run Project 6

File save karo:

```text
bank_account_system.py
```

Run command:

```bash
python bank_account_system.py
```

Windows alternative:

```bash
py bank_account_system.py
```

Implementation flow:

| Step | What Happens |
|---|---|
| 1 | `BankAccount` class define hoti hai |
| 2 | `account = BankAccount("Aman", 5000)` se account object create hota hai |
| 3 | `deposit(2000)` se balance increase hota hai |
| 4 | `withdraw(1000)` se balance decrease hota hai |
| 5 | `check_balance()` final balance show karta hai |

Output:

```text
Amount deposited successfully.
Withdrawal successful.
Aman, your balance is 6000
```

Line-by-line explanation:

| Code | Explanation |
|---|---|
| `class BankAccount:` | Bank account ka blueprint create hua. |
| `__init__` | Constructor account holder aur balance set karta hai. |
| `self.account_holder = account_holder` | Account holder ka naam object ke andar save hota hai. |
| `self.__balance = balance` | Balance private-like variable ke form mein save hota hai. |
| `deposit(self, amount)` | Deposit method amount receive karta hai. |
| `if amount <= 0:` | Negative ya zero deposit allowed nahi. |
| `self.__balance += amount` | Balance mein amount add hota hai. |
| `withdraw(self, amount)` | Withdrawal method amount receive karta hai. |
| `if amount <= self.__balance:` | Check karta hai sufficient balance hai ya nahi. |
| `self.__balance -= amount` | Amount balance se minus hota hai. |
| `check_balance(self)` | Current balance show karta hai. |

---

# Module 13 - Python Automation Basics

## Learning Goal

Is module ke baad learner samjhega:

- OS module ka use.
- File/folder automation.
- System commands run karna.
- Bulk File Organizer project.

---

## 1. OS Module

`os` module operating system ke saath interact karne ke liye use hota hai.

Common functions:

| Function | Use |
|---|---|
| `os.getcwd()` | Current folder path |
| `os.listdir()` | Folder ke files list karna |
| `os.mkdir()` | Folder create karna |
| `os.path.exists()` | File/folder exist karta hai ya nahi |
| `os.rename()` | File rename/move karna |

Example:

```python
import os

print("Current folder:", os.getcwd())
print("Files:", os.listdir())
```

Explanation:

| Code | Explanation |
|---|---|
| `import os` | OS module import hota hai. |
| `os.getcwd()` | Current working directory return karta hai. |
| `os.listdir()` | Current folder ke files/folders list karta hai. |

---

## 2. File Automation

Example - Folder create karna:

```python
import os

folder_name = "Reports"

if os.path.exists(folder_name):
    print("Folder already exists.")
else:
    os.mkdir(folder_name)
    print("Folder created.")
```

Line-by-line explanation:

| Code | Explanation |
|---|---|
| `folder_name = "Reports"` | Folder ka naam variable mein store hai. |
| `os.path.exists(folder_name)` | Check karta hai folder already hai ya nahi. |
| `os.mkdir(folder_name)` | Folder create karta hai. |

---

## 3. Running System Commands

Python se system commands run karne ke liye `subprocess` module use karna better hai.

Code:

```python
import subprocess

result = subprocess.run(["echo", "Hello from Python"], capture_output=True, text=True)
print(result.stdout)
```

Explanation:

| Code | Explanation |
|---|---|
| `import subprocess` | System commands run karne ke liye module import hota hai. |
| `subprocess.run(...)` | Command run karta hai. |
| `capture_output=True` | Command ka output capture karta hai. |
| `text=True` | Output ko string format mein return karta hai. |

---

## Mini Project - Project 7: Bulk File Organizer

## Project Goal

Ek folder ke andar files ko extension ke basis par separate folders mein organize karna.

Example:

```text
photo.jpg -> Images
notes.txt -> TextFiles
report.pdf -> PDFs
```

Project code:

```python
import os
import shutil

source_folder = input("Enter folder path: ").strip()

file_types = {
    "Images": [".jpg", ".jpeg", ".png", ".gif"],
    "Documents": [".pdf", ".docx", ".txt"],
    "PythonFiles": [".py"],
    "Others": []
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

## How to Save and Run Project 7

File save karo:

```text
bulk_file_organizer.py
```

Run:

```bash
python bulk_file_organizer.py
```

Windows alternative:

```bash
py bulk_file_organizer.py
```

Before running:

1. Ek test folder banao, jaise `TestFiles`.
2. Us folder ke andar kuch files rakho:

```text
photo.jpg
notes.txt
report.pdf
script.py
unknown.xyz
```

3. Program run karo.
4. Jab folder path puche, test folder ka path paste karo.

Example input:

```text
Enter folder path: C:\Users\YourName\Desktop\TestFiles
```

Expected result:

```text
TestFiles/
    Images/
        photo.jpg
    Documents/
        notes.txt
        report.pdf
    PythonFiles/
        script.py
    Others/
        unknown.xyz
```

Implementation flow:

| Step | What Happens |
|---|---|
| 1 | User se source folder path liya jaata hai |
| 2 | Program check karta hai folder exist karta hai ya nahi |
| 3 | Folder ke har file par loop chalta hai |
| 4 | File extension check hoti hai |
| 5 | Matching category folder create hota hai |
| 6 | File us category folder mein move hoti hai |

Line-by-line explanation:

| Code | Explanation |
|---|---|
| `import os` | Folder/files check karne ke liye OS module. |
| `import shutil` | Files move/copy karne ke liye shutil module. |
| `source_folder = input(...).strip()` | User se folder path liya. |
| `file_types = {...}` | Extension ke basis par category mapping banayi. |
| `if not os.path.exists(source_folder):` | Folder path valid hai ya nahi check hota hai. |
| `os.listdir(source_folder)` | Folder ke andar ke files list hote hain. |
| `os.path.join(...)` | Safe path create karta hai. |
| `os.path.isfile(file_path)` | Sirf files process hon, folders skip hon. |
| `moved = False` | Track karta hai file move hui ya nahi. |
| `file_types.items()` | Har category aur extensions par loop. |
| `filename.lower().endswith(ext)` | File extension match check hota hai. |
| `os.makedirs(..., exist_ok=True)` | Target folder create hota hai. Already exist ho toh error nahi. |
| `shutil.move(...)` | File target folder mein move hoti hai. |
| `break` | File move ho gayi, ab baaki categories check nahi karni. |
| `if moved == False:` | Agar extension kisi category se match nahi hua toh Others folder mein move. |

---

# Module 14 - Communication using Python

## Learning Goal

Is module ke baad learner samjhega:

- Python se email kaise bhejte hain.
- SMS API ka basic use.
- WhatsApp basic automation ka concept.
- Credentials secure kaise rakhte hain.
- Automated Notification Sender project.

---

## 1. Sending Email using SMTP

SMTP ka full form hai Simple Mail Transfer Protocol. Email send karne ke liye use hota hai.

Code:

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

Line-by-line explanation:

| Code | Explanation |
|---|---|
| `import smtplib` | Email send karne ke liye SMTP library. |
| `import os` | Environment variables read karne ke liye. |
| `os.getenv("SENDER_EMAIL")` | Email environment variable se read hota hai. |
| `os.getenv("SENDER_PASSWORD")` | Password/app password secure tarike se read hota hai. |
| `smtplib.SMTP("smtp.gmail.com", 587)` | Gmail SMTP server se connection. |
| `server.starttls()` | Connection secure hota hai. |
| `server.login(...)` | Sender email login hota hai. |
| `server.sendmail(...)` | Email send hoti hai. |

Important:

Gmail ke liye normal password ke bajay App Password use karna hota hai.

---

## 2. Sending SMS using APIs

SMS ke liye Twilio jaisi API use hoti hai.

Install:

```bash
pip install twilio
```

Code:

```python
from twilio.rest import Client
import os

account_sid = os.getenv("TWILIO_ACCOUNT_SID")
auth_token = os.getenv("TWILIO_AUTH_TOKEN")

client = Client(account_sid, auth_token)

message = client.messages.create(
    body="Hello from Python",
    from_="+1234567890",
    to="+919999999999"
)

print("SMS sent:", message.sid)
```

Explanation:

| Code | Explanation |
|---|---|
| `from twilio.rest import Client` | Twilio client class import hoti hai. |
| `os.getenv(...)` | Credentials environment se read hote hain. |
| `Client(account_sid, auth_token)` | Twilio API connection create hota hai. |
| `client.messages.create(...)` | SMS send request create hoti hai. |
| `body` | SMS ka text. |
| `from_` | Twilio sender number. |
| `to` | Receiver number. |
| `message.sid` | SMS tracking ID. |

---

## 3. Sending WhatsApp Messages

Basic WhatsApp automation ke liye `pywhatkit` use kar sakte hain.

Install:

```bash
pip install pywhatkit
```

Code:

```python
import pywhatkit

phone_number = "+919999999999"
message = "Hello, this is a Python WhatsApp message."

pywhatkit.sendwhatmsg_instantly(phone_number, message)
```

Explanation:

| Code | Explanation |
|---|---|
| `import pywhatkit` | WhatsApp automation library import hoti hai. |
| `phone_number` | Receiver WhatsApp number country code ke saath. |
| `message` | Message text. |
| `sendwhatmsg_instantly(...)` | WhatsApp Web open karke message send karne ki koshish karta hai. |

Important:

- WhatsApp Web login required hota hai.
- Internet required hai.
- Spam messages send nahi karne chahiye.

---

## 4. Handling Credentials Securely

Credentials ka matlab secret information:

- Email password
- API key
- Auth token
- Account SID

Bad practice:

```python
password = "my_real_password"
```

Good practice:

```python
import os

password = os.getenv("APP_PASSWORD")
```

Why secure?

| Reason | Explanation |
|---|---|
| GitHub safety | Secret public nahi hota |
| Reusable code | Same code different machines par run ho sakta hai |
| Easy update | Secret change karne ke liye code edit nahi karna |

---

## Mini Project - Project 8: Automated Notification Sender

## Project Goal

Ek menu-based notification sender banana jo user ko choose karne de:

- Email send karna.
- SMS send karna.
- WhatsApp message send karna.

Project code:

```python
import os
import smtplib
import pywhatkit
from twilio.rest import Client

def send_email():
    sender_email = os.getenv("SENDER_EMAIL")
    sender_password = os.getenv("SENDER_PASSWORD")
    receiver_email = input("Receiver email: ").strip()
    message = input("Message: ")

    with smtplib.SMTP("smtp.gmail.com", 587) as server:
        server.starttls()
        server.login(sender_email, sender_password)
        server.sendmail(sender_email, receiver_email, message)

    print("Email sent successfully.")

def send_sms():
    account_sid = os.getenv("TWILIO_ACCOUNT_SID")
    auth_token = os.getenv("TWILIO_AUTH_TOKEN")
    twilio_number = os.getenv("TWILIO_PHONE_NUMBER")
    receiver_number = input("Receiver phone number: ").strip()
    message_text = input("SMS message: ")

    client = Client(account_sid, auth_token)
    message = client.messages.create(
        body=message_text,
        from_=twilio_number,
        to=receiver_number
    )

    print("SMS sent:", message.sid)

def send_whatsapp():
    phone_number = input("WhatsApp number with country code: ").strip()
    message = input("WhatsApp message: ")
    pywhatkit.sendwhatmsg_instantly(phone_number, message)
    print("WhatsApp message process started.")

while True:
    print("\n===== Automated Notification Sender =====")
    print("1. Send Email")
    print("2. Send SMS")
    print("3. Send WhatsApp Message")
    print("4. Exit")

    choice = input("Enter choice: ").strip()

    if choice == "1":
        send_email()
    elif choice == "2":
        send_sms()
    elif choice == "3":
        send_whatsapp()
    elif choice == "4":
        print("Exiting notification sender.")
        break
    else:
        print("Invalid choice.")
```

## How to Save and Run Project 8

File save karo:

```text
notification_sender.py
```

Required installs:

```bash
pip install twilio pywhatkit
```

Run:

```bash
python notification_sender.py
```

Windows alternative:

```bash
py notification_sender.py
```

Before running email/SMS:

Environment variables set karo:

```bash
set SENDER_EMAIL=your_email@gmail.com
set SENDER_PASSWORD=your_app_password
set TWILIO_ACCOUNT_SID=your_twilio_sid
set TWILIO_AUTH_TOKEN=your_twilio_token
set TWILIO_PHONE_NUMBER=your_twilio_phone
```

WhatsApp ke liye:

- Browser installed hona chahiye.
- WhatsApp Web login hona chahiye.
- Phone number country code ke saath dena hai, jaise `+919999999999`.

Sample output:

```text
===== Automated Notification Sender =====
1. Send Email
2. Send SMS
3. Send WhatsApp Message
4. Exit
Enter choice: 4
Exiting notification sender.
```

Implementation flow:

| Step | What Happens |
|---|---|
| 1 | Program menu show karta hai |
| 2 | User email/SMS/WhatsApp option choose karta hai |
| 3 | Selected function call hota hai |
| 4 | Credentials environment variables se read hote hain |
| 5 | Message send karne ka process start hota hai |
| 6 | Success message print hota hai |

Line-by-line explanation:

| Code | Explanation |
|---|---|
| `import os` | Environment variables read karne ke liye. |
| `import smtplib` | Email send karne ke liye. |
| `import pywhatkit` | WhatsApp automation ke liye. |
| `from twilio.rest import Client` | Twilio SMS API ke liye. |
| `def send_email():` | Email send karne ka separate function. |
| `os.getenv(...)` | Credentials code mein hard-code nahi kiye. |
| `with smtplib.SMTP(...) as server:` | SMTP server se secure connection. |
| `def send_sms():` | SMS send karne ka function. |
| `Client(account_sid, auth_token)` | Twilio client create hota hai. |
| `client.messages.create(...)` | SMS send hota hai. |
| `def send_whatsapp():` | WhatsApp send process ka function. |
| `while True:` | Menu baar-baar show hota hai. |
| `choice == "1"` | Email option selected. |
| `break` | Exit option selected hone par loop stop. |

---

# Module 15 - Capstone Project: Student Management System CLI-Based

## Project Goal

Is capstone project mein previous modules combine honge:

- OOP
- File handling
- Exception handling
- Search/update/delete logic
- CLI menu
- Data storage

Features:

- Add new student records.
- Delete student records.
- Display all students.
- Update student details.
- Search student by ID or name.
- Store data using file handling.
- Apply class-based design.

---

## Project Design

| Class | Responsibility |
|---|---|
| `Student` | Single student ka data hold karega |
| `StudentManager` | Add, delete, update, search, display aur file operations handle karega |

Data file:

```text
students_data.txt
```

Data format:

```text
101,Aman,Python,9876543210
```

Meaning:

| Field | Meaning |
|---|---|
| `101` | Student ID |
| `Aman` | Name |
| `Python` | Course |
| `9876543210` | Phone |

---

## Capstone Project Code

```python
class Student:
    def __init__(self, student_id, name, course, phone):
        self.student_id = student_id
        self.name = name
        self.course = course
        self.phone = phone

    def to_line(self):
        return f"{self.student_id},{self.name},{self.course},{self.phone}\n"

class StudentManager:
    def __init__(self, filename):
        self.filename = filename

    def add_student(self):
        student_id = input("Enter student ID: ").strip()
        name = input("Enter student name: ").strip()
        course = input("Enter course: ").strip()
        phone = input("Enter phone number: ").strip()

        if student_id == "" or name == "" or course == "" or phone == "":
            print("All fields are required.")
            return

        student = Student(student_id, name, course, phone)

        with open(self.filename, "a") as file:
            file.write(student.to_line())

        print("Student added successfully.")

    def display_students(self):
        try:
            with open(self.filename, "r") as file:
                records = file.readlines()

            if len(records) == 0:
                print("No students found.")
                return

            print("\nAll Students:")
            for record in records:
                student_id, name, course, phone = record.strip().split(",")
                print(f"ID: {student_id} | Name: {name} | Course: {course} | Phone: {phone}")

        except FileNotFoundError:
            print("No data file found.")

    def search_student(self):
        keyword = input("Enter student ID or name to search: ").strip().lower()
        found = False

        try:
            with open(self.filename, "r") as file:
                for record in file:
                    student_id, name, course, phone = record.strip().split(",")

                    if keyword == student_id.lower() or keyword in name.lower():
                        print(f"Found: ID: {student_id} | Name: {name} | Course: {course} | Phone: {phone}")
                        found = True

            if found == False:
                print("Student not found.")

        except FileNotFoundError:
            print("No data file found.")

    def delete_student(self):
        delete_id = input("Enter student ID to delete: ").strip()
        updated_records = []
        deleted = False

        try:
            with open(self.filename, "r") as file:
                records = file.readlines()

            for record in records:
                student_id, name, course, phone = record.strip().split(",")

                if student_id == delete_id:
                    deleted = True
                else:
                    updated_records.append(record)

            with open(self.filename, "w") as file:
                file.writelines(updated_records)

            if deleted:
                print("Student deleted successfully.")
            else:
                print("Student ID not found.")

        except FileNotFoundError:
            print("No data file found.")

    def update_student(self):
        update_id = input("Enter student ID to update: ").strip()
        updated_records = []
        updated = False

        try:
            with open(self.filename, "r") as file:
                records = file.readlines()

            for record in records:
                student_id, name, course, phone = record.strip().split(",")

                if student_id == update_id:
                    new_name = input("Enter new name: ").strip()
                    new_course = input("Enter new course: ").strip()
                    new_phone = input("Enter new phone: ").strip()

                    updated_student = Student(student_id, new_name, new_course, new_phone)
                    updated_records.append(updated_student.to_line())
                    updated = True
                else:
                    updated_records.append(record)

            with open(self.filename, "w") as file:
                file.writelines(updated_records)

            if updated:
                print("Student updated successfully.")
            else:
                print("Student ID not found.")

        except FileNotFoundError:
            print("No data file found.")

def main():
    manager = StudentManager("students_data.txt")

    while True:
        print("\n===== Student Management System =====")
        print("1. Add Student")
        print("2. Display Students")
        print("3. Search Student")
        print("4. Delete Student")
        print("5. Update Student")
        print("6. Exit")

        choice = input("Enter choice: ").strip()

        if choice == "1":
            manager.add_student()
        elif choice == "2":
            manager.display_students()
        elif choice == "3":
            manager.search_student()
        elif choice == "4":
            manager.delete_student()
        elif choice == "5":
            manager.update_student()
        elif choice == "6":
            print("Thank you for using Student Management System.")
            break
        else:
            print("Invalid choice. Please enter 1 to 6.")

main()
```

---

## How to Run

Save:

```text
student_management_system.py
```

Run:

```bash
python student_management_system.py
```

Sample output:

```text
===== Student Management System =====
1. Add Student
2. Display Students
3. Search Student
4. Delete Student
5. Update Student
6. Exit
Enter choice: 1
Enter student ID: 101
Enter student name: Aman
Enter course: Python
Enter phone number: 9876543210
Student added successfully.
```

After running:

Program same folder mein `students_data.txt` file create karega.

Example file data:

```text
101,Aman,Python,9876543210
102,Sara,Flask,9876500000
```

Full implementation flow:

| Step | User Action | Program Action |
|---|---|---|
| 1 | `student_management_system.py` file save karo | Code ready hota hai |
| 2 | Program run karo | `main()` function start hota hai |
| 3 | Choice `1` select karo | `manager.add_student()` call hota hai |
| 4 | Student details enter karo | `Student` object create hota hai |
| 5 | Record save hota hai | `students_data.txt` mein line append hoti hai |
| 6 | Choice `2` select karo | File read hoti hai aur all students show hote hain |
| 7 | Choice `3` select karo | ID/name ke basis par search hota hai |
| 8 | Choice `4` select karo | Matching ID wala record remove hota hai |
| 9 | Choice `5` select karo | Matching ID ka data update hota hai |
| 10 | Choice `6` select karo | Loop break hota hai aur program close hota hai |

How OOP is used:

| OOP Part | Project Use |
|---|---|
| Class | `Student` and `StudentManager` |
| Object | `student = Student(...)`, `manager = StudentManager(...)` |
| Constructor | `__init__()` initial values set karta hai |
| Method | `add_student`, `delete_student`, `update_student` |
| Encapsulation idea | Student data class ke andar grouped hai |

How file handling is used:

| Operation | Code Idea |
|---|---|
| Add | File append mode `"a"` |
| Display | File read mode `"r"` |
| Delete | Read all records, remove one, write updated list |
| Update | Read all records, replace matching one, write updated list |
| Search | File lines par loop and compare |

---

## Capstone Detailed Explanation

| Code | Explanation |
|---|---|
| `class Student:` | Single student ke data ka blueprint. |
| `__init__(self, student_id, name, course, phone)` | Constructor student ke initial values set karta hai. |
| `self.student_id = student_id` | Student ID object ke andar save hota hai. |
| `self.name = name` | Name object ke andar save hota hai. |
| `self.course = course` | Course object ke andar save hota hai. |
| `self.phone = phone` | Phone object ke andar save hota hai. |
| `to_line(self)` | Object ke data ko file line format mein convert karta hai. |
| `class StudentManager:` | Student records manage karne ke liye class. |
| `self.filename = filename` | Data file ka naam object mein save hota hai. |
| `add_student(self)` | New student add karne ka method. |
| `input(...).strip()` | User input leta hai aur extra spaces remove karta hai. |
| `if student_id == "" ...` | Empty field validation. |
| `student = Student(...)` | Student class ka object create hota hai. |
| `with open(self.filename, "a")` | Data file append mode mein open hoti hai. |
| `file.write(student.to_line())` | Student object ka data file mein save hota hai. |
| `display_students(self)` | Saare records show karne ka method. |
| `records = file.readlines()` | File ki saari lines list mein read hoti hain. |
| `record.strip().split(",")` | Record line ko separate fields mein convert karta hai. |
| `search_student(self)` | ID ya name se student search karta hai. |
| `keyword = input(...).lower()` | Search ko case-insensitive banata hai. |
| `keyword == student_id.lower()` | Exact ID match check. |
| `keyword in name.lower()` | Name ke andar keyword search. |
| `delete_student(self)` | Student ID ke basis par record delete karta hai. |
| `updated_records = []` | Jo records delete nahi honge unko is list mein store karenge. |
| `deleted = False` | Track karta hai delete hua ya nahi. |
| `if student_id == delete_id:` | Delete ID match check. |
| `else: updated_records.append(record)` | Jo record delete nahi hona usko keep karte hain. |
| `open(self.filename, "w")` | File overwrite mode mein open hoti hai. |
| `file.writelines(updated_records)` | Updated records wapas file mein save hote hain. |
| `update_student(self)` | Existing student details update karta hai. |
| `updated_student = Student(...)` | Updated data ke saath new Student object create hota hai. |
| `main()` | Program ka starting point. |
| `manager = StudentManager("students_data.txt")` | Manager object data file ke saath create hota hai. |
| `while True:` | Menu baar-baar run hota hai. |
| `choice == "1"` | Add student method call hota hai. |
| `choice == "6"` | Program exit hota hai. |

---

## Extra Individual Topic Examples - More Practice and Detail

Is section mein har module ke important topics ke 1-2 extra practical examples diye gaye hain. Yeh examples learners ko topic ko real use ke saath samajhne mein help karenge.

---

## Module 9 Extra Examples - File Handling

### Example 1 - Multiple Lines Read Karna

Use case:

Teacher ne file mein students ke naam save kiye hain. Hume saare names line by line read karke print karne hain.

Code:

```python
with open("students_names.txt", "w") as file:
    file.write("Aman\n")
    file.write("Sara\n")
    file.write("Ravi\n")

with open("students_names.txt", "r") as file:
    names = file.readlines()

for name in names:
    print("Student:", name.strip())
```

Output:

```text
Student: Aman
Student: Sara
Student: Ravi
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `with open("students_names.txt", "w") as file:` | File write mode mein open hoti hai. Agar file nahi hai toh create hogi. Agar file already hai toh old data replace ho jayega. |
| 2 | `file.write("Aman\n")` | File mein Aman likha ja raha hai. `\n` next line create karta hai. |
| 3 | `file.write("Sara\n")` | Sara next line mein write hota hai. |
| 4 | `file.write("Ravi\n")` | Ravi third line mein write hota hai. |
| 6 | `with open("students_names.txt", "r") as file:` | Same file read mode mein open hoti hai. |
| 7 | `names = file.readlines()` | `readlines()` file ki saari lines ko list ke form mein return karta hai. |
| 9 | `for name in names:` | List ke har name par loop chalega. |
| 10 | `print("Student:", name.strip())` | `strip()` line ke end ka `\n` remove karta hai, phir clean name print hota hai. |

Important:

`read()` pura file content ek string mein deta hai, lekin `readlines()` lines ki list deta hai.

---

### Example 2 - Simple Marks Data Store Karna

Use case:

Student ka name aur marks file mein save karna hai.

Code:

```python
name = input("Enter student name: ").strip()
marks = input("Enter marks: ").strip()

with open("marks.txt", "a") as file:
    file.write(f"{name},{marks}\n")

print("Marks saved successfully.")
```

Sample output:

```text
Enter student name: Aman
Enter marks: 85
Marks saved successfully.
```

File content:

```text
Aman,85
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `name = input("Enter student name: ").strip()` | User se name liya jaata hai. `strip()` extra spaces remove karta hai. |
| 2 | `marks = input("Enter marks: ").strip()` | User se marks input hota hai. Input string hota hai, file storage ke liye string acceptable hai. |
| 4 | `with open("marks.txt", "a") as file:` | File append mode mein open hoti hai, taaki old marks delete na hon. |
| 5 | `file.write(f"{name},{marks}\n")` | Name aur marks comma-separated format mein save hote hain. |
| 7 | `print("Marks saved successfully.")` | User ko success confirmation milta hai. |

Why useful:

Yahi logic attendance system, marks system aur student records mein use hota hai.

---

## Module 10 Extra Examples - Exception Handling

### Example 1 - Safe Age Input

Use case:

User se age leni hai. Agar user text enter kare, toh program crash nahi hona chahiye.

Code:

```python
try:
    age = int(input("Enter your age: "))

    if age < 0:
        print("Age cannot be negative.")
    else:
        print("Your age is:", age)

except ValueError:
    print("Invalid input. Please enter age in numbers only.")
```

Output example:

```text
Enter your age: abc
Invalid input. Please enter age in numbers only.
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `try:` | Jis code mein error aa sakta hai usko try block mein rakhte hain. |
| 2 | `age = int(input("Enter your age: "))` | User input ko integer mein convert karne ki koshish hoti hai. Agar user `abc` likhega toh `ValueError` aayega. |
| 4 | `if age < 0:` | Age negative nahi honi chahiye, isliye logical validation. |
| 5 | `print("Age cannot be negative.")` | Negative age ke liye user-friendly message. |
| 6 | `else:` | Agar age valid positive number hai toh else block chalega. |
| 7 | `print("Your age is:", age)` | Valid age print hoti hai. |
| 9 | `except ValueError:` | Agar input number mein convert nahi ho paaya, toh yeh block error handle karega. |
| 10 | `print("Invalid input...")` | Technical error ke bajay simple message show hota hai. |

---

### Example 2 - Safe File Reading

Use case:

File read karni hai, lekin file missing bhi ho sakti hai.

Code:

```python
try:
    with open("report.txt", "r") as file:
        content = file.read()
        print(content)

except FileNotFoundError:
    print("report.txt file does not exist.")

finally:
    print("File read operation completed.")
```

Output if file missing:

```text
report.txt file does not exist.
File read operation completed.
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `try:` | File read risky hai, kyunki file missing ho sakti hai. |
| 2 | `with open("report.txt", "r") as file:` | File read mode mein open karne ki koshish hoti hai. |
| 3 | `content = file.read()` | File ka content read hota hai. |
| 4 | `print(content)` | Content screen par print hota hai. |
| 6 | `except FileNotFoundError:` | Agar file exist nahi karti toh yeh block run hota hai. |
| 7 | `print("report.txt file does not exist.")` | User ko simple message milta hai. |
| 9 | `finally:` | Yeh block error aaye ya na aaye, hamesha run hota hai. |
| 10 | `print("File read operation completed.")` | Final status message show hota hai. |

---

## Module 11 Extra Examples - Modules and Libraries

### Example 1 - Random OTP Generator

Use case:

Login system mein OTP generate karna.

Code:

```python
import random

otp = random.randint(100000, 999999)
print("Your OTP is:", otp)
```

Output:

```text
Your OTP is: 483921
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `import random` | Random module import hota hai. Yeh Python ka built-in module hai. |
| 3 | `otp = random.randint(100000, 999999)` | 100000 se 999999 ke beech ek random integer generate hota hai. Yeh 6 digit OTP jaisa hota hai. |
| 4 | `print("Your OTP is:", otp)` | Generated OTP screen par print hota hai. |

Note:

Real app mein OTP ko user ko SMS/email se send karte hain aur expiry time bhi set karte hain.

---

### Example 2 - Custom Module for Greetings

Step 1: Create `greetings.py`

```python
def say_hello(name):
    return f"Hello {name}, welcome to Python!"

def say_bye(name):
    return f"Bye {name}, keep practicing!"
```

Step 2: Create `main.py`

```python
import greetings

message1 = greetings.say_hello("Aman")
message2 = greetings.say_bye("Aman")

print(message1)
print(message2)
```

Output:

```text
Hello Aman, welcome to Python!
Bye Aman, keep practicing!
```

Line-by-line explanation:

| Code | Detailed Explanation |
|---|---|
| `def say_hello(name):` | Custom greeting function define hota hai. Yeh name receive karega. |
| `return f"Hello {name}..."` | Greeting message return hota hai. |
| `def say_bye(name):` | Bye message ke liye second function. |
| `import greetings` | `greetings.py` file ko module ke form mein import kiya. |
| `greetings.say_hello("Aman")` | Imported module ka function call hota hai. |
| `print(message1)` | Returned message print hota hai. |

Why useful:

Custom modules se code organized hota hai. Large project mein har feature ki separate file bana sakte hain.

---

## Module 12 Extra Examples - OOP

### Example 1 - Product Class

Use case:

E-commerce app mein product ka name, price aur stock manage karna.

Code:

```python
class Product:
    def __init__(self, name, price, stock):
        self.name = name
        self.price = price
        self.stock = stock

    def show_product(self):
        print(f"Product: {self.name}")
        print(f"Price: {self.price}")
        print(f"Stock: {self.stock}")

product1 = Product("Laptop", 55000, 10)
product1.show_product()
```

Output:

```text
Product: Laptop
Price: 55000
Stock: 10
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `class Product:` | Product ka blueprint create hota hai. |
| 2 | `def __init__(self, name, price, stock):` | Constructor object create hote hi name, price aur stock set karega. |
| 3 | `self.name = name` | Product name object ke andar save hota hai. |
| 4 | `self.price = price` | Product price save hota hai. |
| 5 | `self.stock = stock` | Product stock quantity save hoti hai. |
| 7 | `def show_product(self):` | Product details show karne ke liye method. |
| 8 | `print(f"Product: {self.name}")` | Product name print hota hai. |
| 9 | `print(f"Price: {self.price}")` | Product price print hota hai. |
| 10 | `print(f"Stock: {self.stock}")` | Product stock print hota hai. |
| 12 | `product1 = Product("Laptop", 55000, 10)` | Product class ka object create hota hai. |
| 13 | `product1.show_product()` | Object ka method call hota hai. |

---

### Example 2 - Inheritance with Teacher and Person

Use case:

School system mein teacher bhi ek person hai. Person ke common details teacher inherit kar sakta hai.

Code:

```python
class Person:
    def __init__(self, name):
        self.name = name

    def show_name(self):
        print("Name:", self.name)

class Teacher(Person):
    def __init__(self, name, subject):
        super().__init__(name)
        self.subject = subject

    def show_subject(self):
        print("Subject:", self.subject)

teacher1 = Teacher("Mr. Khan", "Python")
teacher1.show_name()
teacher1.show_subject()
```

Output:

```text
Name: Mr. Khan
Subject: Python
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `class Person:` | Parent class create hoti hai. |
| 2 | `def __init__(self, name):` | Person constructor name set karega. |
| 3 | `self.name = name` | Name object ke andar save hota hai. |
| 5 | `def show_name(self):` | Name display karne ka method. |
| 8 | `class Teacher(Person):` | Teacher class Person se inherit kar rahi hai. |
| 9 | `def __init__(self, name, subject):` | Teacher constructor name aur subject receive karta hai. |
| 10 | `super().__init__(name)` | Parent class ka constructor call hota hai, taaki name set ho sake. |
| 11 | `self.subject = subject` | Teacher ka subject save hota hai. |
| 13 | `def show_subject(self):` | Subject show karne ka method. |
| 16 | `teacher1 = Teacher("Mr. Khan", "Python")` | Teacher object create hota hai. |
| 17 | `teacher1.show_name()` | Parent class ka method child object se call hota hai. |
| 18 | `teacher1.show_subject()` | Teacher class ka own method call hota hai. |

---

## Module 13 Extra Examples - Automation

### Example 1 - Create Multiple Folders Automatically

Use case:

Training class ke liye Week1, Week2, Week3 folders automatically create karne hain.

Code:

```python
import os

folders = ["Week1", "Week2", "Week3"]

for folder in folders:
    if not os.path.exists(folder):
        os.mkdir(folder)
        print(folder, "created.")
    else:
        print(folder, "already exists.")
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `import os` | OS module import hota hai. |
| 3 | `folders = ["Week1", "Week2", "Week3"]` | Folder names list mein store hain. |
| 5 | `for folder in folders:` | Har folder name par loop chalega. |
| 6 | `if not os.path.exists(folder):` | Check karta hai folder already exist nahi karta. |
| 7 | `os.mkdir(folder)` | Folder create hota hai. |
| 8 | `print(folder, "created.")` | Success message print hota hai. |
| 9 | `else:` | Agar folder already hai toh else chalega. |
| 10 | `print(folder, "already exists.")` | Duplicate folder create nahi hota, message show hota hai. |

---

### Example 2 - Rename Multiple Text Files

Use case:

Reports ko standard naming format dena hai, jaise `report_1.txt`, `report_2.txt`.

Code:

```python
import os

folder = "Reports"
counter = 1

for filename in os.listdir(folder):
    if filename.endswith(".txt"):
        old_path = os.path.join(folder, filename)
        new_name = f"report_{counter}.txt"
        new_path = os.path.join(folder, new_name)
        os.rename(old_path, new_path)
        counter += 1

print("Text files renamed successfully.")
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `import os` | File/folder operations ke liye OS module import hota hai. |
| 3 | `folder = "Reports"` | Jis folder ke files rename karne hain uska naam variable mein store hai. |
| 4 | `counter = 1` | File numbering 1 se start hogi. |
| 6 | `for filename in os.listdir(folder):` | Reports folder ke har item par loop chalega. |
| 7 | `if filename.endswith(".txt"):` | Sirf `.txt` files select hongi. |
| 8 | `old_path = os.path.join(folder, filename)` | Old file ka complete path create hota hai. |
| 9 | `new_name = f"report_{counter}.txt"` | New file name generate hota hai. |
| 10 | `new_path = os.path.join(folder, new_name)` | New file ka complete path create hota hai. |
| 11 | `os.rename(old_path, new_path)` | File rename hoti hai. |
| 12 | `counter += 1` | Counter next file ke liye increase hota hai. |
| 14 | `print("Text files renamed successfully.")` | Final success message. |

---

## Module 14 Extra Examples - Communication

### Example 1 - Check Credentials Before Sending Email

Use case:

Email send karne se pehle check karna hai ki environment variables set hain ya nahi.

Code:

```python
import os

sender_email = os.getenv("SENDER_EMAIL")
sender_password = os.getenv("SENDER_PASSWORD")

if sender_email is None or sender_password is None:
    print("Email credentials are missing.")
else:
    print("Credentials found. Email can be sent.")
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `import os` | Environment variables read karne ke liye OS module. |
| 3 | `sender_email = os.getenv("SENDER_EMAIL")` | Sender email environment se read hota hai. Agar variable missing hai toh `None` milega. |
| 4 | `sender_password = os.getenv("SENDER_PASSWORD")` | Password/app password environment se read hota hai. |
| 6 | `if sender_email is None or sender_password is None:` | Check karta hai ki dono credentials available hain ya nahi. |
| 7 | `print("Email credentials are missing.")` | Agar credentials missing hain toh warning message show hota hai. |
| 8 | `else:` | Agar dono credentials available hain toh else block chalega. |
| 9 | `print("Credentials found. Email can be sent.")` | Ready message show hota hai. |

---

### Example 2 - Message Template for Notifications

Use case:

Same notification format multiple students ko send karna.

Code:

```python
student_name = "Aman"
course = "Python"
class_time = "7 PM"

message = f"Hello {student_name}, your {course} class starts at {class_time}."

print(message)
```

Output:

```text
Hello Aman, your Python class starts at 7 PM.
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `student_name = "Aman"` | Student name variable mein store hai. |
| 2 | `course = "Python"` | Course name variable mein store hai. |
| 3 | `class_time = "7 PM"` | Class timing variable mein store hai. |
| 5 | `message = f"Hello {student_name}, your {course} class starts at {class_time}."` | f-string se dynamic message create hota hai. Variables ki values sentence mein insert hoti hain. |
| 7 | `print(message)` | Final message print hota hai. |

Why useful:

Email, SMS aur WhatsApp mein same message template use karke notification send kar sakte hain.

---

## Module 15 Extra Examples - Capstone Helpers

### Example 1 - Convert File Line to Student Object

Use case:

File mein data line format mein hota hai, lekin program mein usko object ke form mein use karna easy hota hai.

Code:

```python
class Student:
    def __init__(self, student_id, name, course):
        self.student_id = student_id
        self.name = name
        self.course = course

line = "101,Aman,Python"
student_id, name, course = line.split(",")

student = Student(student_id, name, course)
print(student.name)
```

Output:

```text
Aman
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `class Student:` | Student object ka blueprint. |
| 2 | `def __init__(self, student_id, name, course):` | Constructor student ID, name aur course receive karta hai. |
| 3 | `self.student_id = student_id` | Student ID object mein save hota hai. |
| 4 | `self.name = name` | Name object mein save hota hai. |
| 5 | `self.course = course` | Course object mein save hota hai. |
| 7 | `line = "101,Aman,Python"` | File se aane wali ek sample line. |
| 8 | `student_id, name, course = line.split(",")` | Comma ke basis par line teen parts mein split hoti hai. |
| 10 | `student = Student(student_id, name, course)` | Split values se Student object create hota hai. |
| 11 | `print(student.name)` | Object ke andar stored name print hota hai. |

---

### Example 2 - Validate Student ID Before Saving

Use case:

Student ID empty ya duplicate nahi hona chahiye.

Code:

```python
existing_ids = ["101", "102", "103"]

student_id = input("Enter student ID: ").strip()

if student_id == "":
    print("Student ID cannot be empty.")
elif student_id in existing_ids:
    print("Student ID already exists.")
else:
    print("Student ID is valid.")
```

Line-by-line explanation:

| Line | Code | Detailed Explanation |
|---|---|---|
| 1 | `existing_ids = ["101", "102", "103"]` | Already saved student IDs list mein store hain. |
| 3 | `student_id = input("Enter student ID: ").strip()` | User se ID li aur extra spaces remove kiye. |
| 5 | `if student_id == "":` | Empty input check hota hai. |
| 6 | `print("Student ID cannot be empty.")` | Empty ID ke liye error message. |
| 7 | `elif student_id in existing_ids:` | Check karta hai ki ID pehle se list mein hai ya nahi. |
| 8 | `print("Student ID already exists.")` | Duplicate ID ke liye message. |
| 9 | `else:` | Agar ID empty nahi aur duplicate nahi, toh valid hai. |
| 10 | `print("Student ID is valid.")` | Valid ID message show hota hai. |

Why useful:

Capstone project mein duplicate records avoid karne ke liye validation important hai.

---

## Story-Based Technical Explanation - Learners Ko Easy Samjhane Ke Liye

Is section ka use aap class mein explanation ke time kar sakte ho. Har module ko pehle ek real-world story se connect karo, phir technical working explain karo, phir code se relate karo. Isse learners ko concept yaad bhi rahega aur code ka reason bhi samajh aayega.

Teaching formula:

```text
Story -> Real-world problem -> Python concept -> Code flow -> Output
```

Matlab pehle learner ko problem feel karao, phir batao Python us problem ko kaise solve karta hai.

---

## Module 9 Story - File Handling as a Register

Story:

Imagine karo ek coaching center hai. Teacher ke paas ek physical register hai jisme woh students ke naam, course aur phone number likhta hai. Agar register nahi hoga, toh class khatam hone ke baad student details yaad rakhna mushkil ho jayega.

Python mein file bhi register jaisi hoti hai. Jab program close ho jaata hai, normal variables ka data delete ho jaata hai. Lekin file mein saved data future mein bhi available rahta hai.

Real-world use cases:

| Real World | Python File Handling |
|---|---|
| Student attendance register | `attendance.txt` |
| Fees record notebook | `fees.txt` |
| Billing history | `bills.txt` |
| Application logs | `logs.txt` |
| Student database beginner version | `students.txt` |

Technical explanation:

File handling mein 3 main operations hote hain:

| Operation | Technical Meaning |
|---|---|
| Open | Python file ko access karta hai |
| Read/Write/Append | File ke content ke saath operation hota hai |
| Close | File resource release hota hai |

Simple technical flow:

```text
open file -> perform operation -> close file
```

Better Python flow:

```text
with open(...) -> operation -> auto close
```

Example code:

```python
with open("class_register.txt", "a") as file:
    file.write("Aman - Python\n")

print("Student saved in register.")
```

Line-by-line technical explanation:

| Line | Code | Explanation |
|---|---|---|
| 1 | `with open("class_register.txt", "a") as file:` | Python `class_register.txt` file ko append mode mein open karta hai. Append mode ka matlab old data safe rahega aur new data end mein add hoga. `with` file ko automatically close karega. |
| 2 | `file.write("Aman - Python\n")` | File ke end mein ek student record add hota hai. `\n` ka matlab next line, taaki next record new line mein aaye. |
| 4 | `print("Student saved in register.")` | User ko confirmation milta hai ki data save ho gaya. |

Class mein kaise samjhao:

```text
File ek digital register hai.
Write mode naya page jaisa hai, old page replace ho sakta hai.
Append mode register ke end mein new entry jaisa hai.
Read mode register padhne jaisa hai.
```

Common technical mistake:

`w` mode use karne se purana data overwrite ho sakta hai. Student records ke liye mostly `a` mode use karna safe hota hai.

---

## Module 10 Story - Exception Handling as a Safety Net

Story:

Socho ek bank ATM hai. User wrong PIN enter kar sakta hai, balance se zyada amount withdraw kar sakta hai, ya machine mein network issue aa sakta hai. Agar ATM har galti par crash ho jaaye, toh user experience kharab ho jayega. Isliye ATM proper message show karta hai: "Wrong PIN", "Insufficient balance", "Try again later".

Python mein exception handling bhi wahi safety net hai. Error aaye toh program crash na ho, balki proper message show kare.

Real-world use cases:

| Situation | Error Handling Use |
|---|---|
| Calculator | Zero division handle karna |
| Login form | Wrong password message |
| File app | Missing file handle karna |
| Payment app | Failed transaction message |
| API app | Network/API error handle karna |

Technical explanation:

```python
try:
    risky_code
except:
    error_handling_code
finally:
    always_run_code
```

Meaning:

| Block | Technical Role |
|---|---|
| `try` | Code jisme error aa sakta hai |
| `except` | Error aane par alternative code |
| `finally` | Error aaye ya na aaye, final cleanup |

Example code:

```python
try:
    amount = int(input("Enter withdrawal amount: "))
    balance = 5000

    if amount > balance:
        print("Insufficient balance.")
    else:
        print("Withdrawal successful.")

except ValueError:
    print("Please enter amount in numbers only.")

finally:
    print("ATM session completed.")
```

Line-by-line technical explanation:

| Line | Code | Explanation |
|---|---|---|
| 1 | `try:` | Risky code start hota hai. User wrong input de sakta hai. |
| 2 | `amount = int(input(...))` | User input ko integer mein convert kiya ja raha hai. Agar user `abc` type karega toh `ValueError` aayega. |
| 3 | `balance = 5000` | Available balance set kiya gaya. |
| 5 | `if amount > balance:` | Check hota hai ki withdraw amount balance se zyada toh nahi. |
| 6 | `print("Insufficient balance.")` | Agar amount zyada hai, toh transaction allow nahi hota. |
| 7 | `else:` | Agar balance enough hai toh else block chalega. |
| 8 | `print("Withdrawal successful.")` | Successful withdrawal message show hota hai. |
| 10 | `except ValueError:` | Agar input number nahi hai, toh yeh block error catch karega. |
| 11 | `print("Please enter amount in numbers only.")` | User-friendly error message. |
| 13 | `finally:` | Yeh block hamesha run hota hai. |
| 14 | `print("ATM session completed.")` | Final message show hota hai. |

Class mein kaise samjhao:

```text
try ATM ka normal process hai.
except ATM ka error message system hai.
finally ATM ka session close message hai.
```

---

## Module 11 Story - Modules as Toolboxes

Story:

Ek mechanic ke paas alag-alag toolbox hote hain: screwdriver box, spanner box, drill machine box. Jab jo kaam hota hai, woh related toolbox nikalta hai. Har tool ko khud banana nahi padta.

Python modules bhi toolbox jaise hain. `math` mathematical tools deta hai, `random` random values deta hai, `os` system tools deta hai.

Real-world use cases:

| Need | Module |
|---|---|
| OTP generate karna | `random` |
| Date/time show karna | `datetime` |
| Folder create karna | `os` |
| Square root calculate karna | `math` |
| Email send karna | `smtplib` |

Technical explanation:

Module ek `.py` file hoti hai jisme reusable code hota hai.

```text
module = reusable Python file
library = collection of modules
```

Example code:

```python
import random
import datetime

otp = random.randint(100000, 999999)
current_time = datetime.datetime.now()

print("OTP:", otp)
print("Generated at:", current_time)
```

Line-by-line technical explanation:

| Line | Code | Explanation |
|---|---|---|
| 1 | `import random` | Random module import hota hai. Is module se random numbers generate kar sakte hain. |
| 2 | `import datetime` | Date and time ke liye datetime module import hota hai. |
| 4 | `otp = random.randint(100000, 999999)` | 6-digit random number generate hota hai. Yeh OTP jaisa use ho sakta hai. |
| 5 | `current_time = datetime.datetime.now()` | Current date and time get hota hai. |
| 7 | `print("OTP:", otp)` | Generated OTP print hota hai. |
| 8 | `print("Generated at:", current_time)` | OTP generate hone ka time print hota hai. |

Class mein kaise samjhao:

```text
Module ready-made toolbox hai.
Import ka matlab toolbox ko program mein lana.
Module function call ka matlab toolbox ka ek specific tool use karna.
```

---

## Module 12 Story - OOP as Real-World Blueprint

Story:

Builder ek house blueprint banata hai. Blueprint mein likha hota hai ki rooms, doors, windows ka design kaisa hoga. Us blueprint se multiple houses ban sakte hain. Har house ka color, owner aur location different ho sakta hai, lekin design same blueprint se aata hai.

OOP mein class blueprint hoti hai, object actual item hota hai.

Real-world mapping:

| Real World | OOP Concept |
|---|---|
| House blueprint | Class |
| Actual house | Object |
| Owner/color/location | Attributes |
| Open door, switch light | Methods |

Technical explanation:

| Concept | Meaning |
|---|---|
| Class | Blueprint/design |
| Object | Class se bana actual instance |
| Attribute | Object ka data |
| Method | Object ka behavior/action |
| Constructor | Object create hote hi initial data set karta hai |
| `self` | Current object ko refer karta hai |

Example code:

```python
class Student:
    def __init__(self, student_id, name):
        self.student_id = student_id
        self.name = name

    def introduce(self):
        print(f"My ID is {self.student_id} and my name is {self.name}")

student1 = Student("101", "Aman")
student2 = Student("102", "Sara")

student1.introduce()
student2.introduce()
```

Line-by-line technical explanation:

| Line | Code | Explanation |
|---|---|---|
| 1 | `class Student:` | Student class create hoti hai. Yeh blueprint hai. |
| 2 | `def __init__(self, student_id, name):` | Constructor define hota hai. Object create hote hi run hoga. |
| 3 | `self.student_id = student_id` | Current object ke andar student ID save hoti hai. |
| 4 | `self.name = name` | Current object ke andar name save hota hai. |
| 6 | `def introduce(self):` | Method define hota hai jo student ka introduction print karega. |
| 7 | `print(f"...")` | Object ke attributes use karke message print hota hai. |
| 9 | `student1 = Student("101", "Aman")` | Student class se first object create hota hai. |
| 10 | `student2 = Student("102", "Sara")` | Same class se second object create hota hai. |
| 12 | `student1.introduce()` | First object ka method call hota hai. |
| 13 | `student2.introduce()` | Second object ka method call hota hai. |

Class mein kaise samjhao:

```text
Class form ka blank format hai.
Object filled form hai.
self ka matlab hai yeh wala specific object.
```

---

## Module 13 Story - Automation as a Personal Assistant

Story:

Socho aapke computer ke Downloads folder mein 200 files hain: images, PDFs, text files, Python files. Manually sabko folders mein move karna boring aur time-consuming hai. Agar ek assistant ho jo file extension check karke files ko folders mein arrange kar de, toh kaam fast ho jayega.

Python automation wahi assistant hai. Repetitive tasks code se automatically ho jaate hain.

Real-world use cases:

| Repetitive Task | Automation Idea |
|---|---|
| Downloads folder clean karna | Bulk file organizer |
| Daily report folder banana | Auto folder creation |
| Log files rename karna | Bulk rename |
| Old files archive karna | File moving script |
| Backup banana | Copy files automatically |

Technical explanation:

Automation mein usually yeh steps hote hain:

```text
Read folder -> loop files -> check condition -> perform action
```

Example code:

```python
import os

folder = "Practice"

for filename in os.listdir(folder):
    if filename.endswith(".txt"):
        print("Text file found:", filename)
```

Line-by-line technical explanation:

| Line | Code | Explanation |
|---|---|---|
| 1 | `import os` | OS module import hota hai. Yeh folder/file operations ke liye use hota hai. |
| 3 | `folder = "Practice"` | Jis folder ko scan karna hai uska naam variable mein store hai. |
| 5 | `for filename in os.listdir(folder):` | Folder ke andar har file/folder name par loop chalega. |
| 6 | `if filename.endswith(".txt"):` | Check hota hai ki current file `.txt` se end hoti hai ya nahi. |
| 7 | `print("Text file found:", filename)` | Agar file text file hai, toh uska naam print hota hai. |

Class mein kaise samjhao:

```text
Automation ka matlab manual repetitive task ko Python se repeat karwana.
Loop ka matlab har file par same check.
Condition ka matlab kis file par action lena hai.
```

---

## Module 14 Story - Communication as a Notification System

Story:

Ek coaching institute mein class timing change hoti hai. Agar 100 students ko manually message karna pade, toh bahut time lagega. Python se notification sender bana sakte hain jo email, SMS ya WhatsApp message send karne mein help kare.

Communication using Python ka main idea hai: Python external services ke saath connect kare aur message send kare.

Real-world use cases:

| Situation | Notification Type |
|---|---|
| Class reminder | WhatsApp |
| Payment confirmation | SMS |
| Report delivery | Email |
| OTP system | SMS |
| Attendance alert | Email/SMS |

Technical explanation:

Communication projects mein 4 important parts hote hain:

| Part | Meaning |
|---|---|
| Sender | Jis account/number se message send hoga |
| Receiver | Jisko message milega |
| Message body | Actual text |
| Credentials/API key | Service access ke liye secret |

Email flow:

```text
Python -> SMTP server -> Receiver inbox
```

SMS flow:

```text
Python -> Twilio API -> Receiver phone
```

WhatsApp flow:

```text
Python -> PyWhatKit -> WhatsApp Web -> Receiver chat
```

Example code:

```python
student_name = "Aman"
class_time = "7 PM"

message = f"Hello {student_name}, your Python class starts at {class_time}."

print(message)
```

Line-by-line technical explanation:

| Line | Code | Explanation |
|---|---|---|
| 1 | `student_name = "Aman"` | Receiver/student name variable mein store hai. |
| 2 | `class_time = "7 PM"` | Class timing variable mein store hai. |
| 4 | `message = f"Hello {student_name}, ..."` | Dynamic message template create hota hai. f-string variables ko message ke andar insert karta hai. |
| 6 | `print(message)` | Final message preview print hota hai. Real project mein ye message email/SMS/WhatsApp mein send hoga. |

Class mein kaise samjhao:

```text
Pehle message template banao.
Phir receiver choose karo.
Phir service/API ke through send karo.
Credentials ko secret rakho.
```

Security explanation:

Credentials ko code mein direct likhna dangerous hai. Agar code GitHub par push hua, toh secret leak ho sakta hai. Isliye `os.getenv()` se environment variables use karte hain.

---

## Module 15 Story - Student Management System as a Mini Software

Story:

Ek coaching center grow ho raha hai. Ab students ka data notebook mein manage karna mushkil ho raha hai. Teacher ko features chahiye:

- New student add karna.
- Student search karna.
- Details update karna.
- Student delete karna.
- Saare records display karna.
- Data program close hone ke baad bhi save rehna.

Yahi Student Management System ka goal hai. Yeh ek mini real-world CLI software hai.

Real-world use cases:

| Organization | Similar Software |
|---|---|
| Coaching center | Student records system |
| School | Admission management |
| Library | Member management |
| Gym | Member database |
| Training institute | Course enrollment system |

Technical architecture:

| Layer | Role |
|---|---|
| CLI menu | User se choice lena |
| Student class | Student ka data represent karna |
| StudentManager class | Add/search/update/delete logic handle karna |
| File handling | Data permanently save karna |
| Exception handling | Missing file/error cases handle karna |

Data flow:

```text
User input -> Student object -> Convert to file line -> Save in students_data.txt
```

Search flow:

```text
User keyword -> Read file line by line -> Compare ID/name -> Display match
```

Delete flow:

```text
Read all records -> Skip matching ID -> Write remaining records back
```

Update flow:

```text
Read all records -> Replace matching ID record -> Write updated records back
```

Mini technical example:

```python
class Student:
    def __init__(self, student_id, name):
        self.student_id = student_id
        self.name = name

    def to_line(self):
        return f"{self.student_id},{self.name}\n"

student = Student("101", "Aman")

with open("students_data.txt", "a") as file:
    file.write(student.to_line())
```

Line-by-line technical explanation:

| Line | Code | Explanation |
|---|---|---|
| 1 | `class Student:` | Student ka blueprint create hota hai. |
| 2 | `def __init__(self, student_id, name):` | Constructor student ID aur name receive karta hai. |
| 3 | `self.student_id = student_id` | Object ke andar student ID save hoti hai. |
| 4 | `self.name = name` | Object ke andar student name save hota hai. |
| 6 | `def to_line(self):` | Method object ko file-save format mein convert karega. |
| 7 | `return f"{self.student_id},{self.name}\n"` | Student data comma-separated line ban kar return hota hai. |
| 9 | `student = Student("101", "Aman")` | Student object create hota hai. |
| 11 | `with open("students_data.txt", "a") as file:` | Data file append mode mein open hoti hai. |
| 12 | `file.write(student.to_line())` | Student object ka data file mein save hota hai. |

Class mein kaise samjhao:

```text
Student class ek student ka form hai.
StudentManager office staff ki tarah hai jo add/search/update/delete karta hai.
File storage register ki tarah hai.
Menu reception counter ki tarah hai jahan user option choose karta hai.
```

---

## How to Explain Any Code in Class

Jab bhi aap koi code explain karo, yeh order follow karo:

| Step | Question |
|---|---|
| 1 | Yeh code kis problem ko solve kar raha hai? |
| 2 | User se kya input aa raha hai? |
| 3 | Data kis variable mein store ho raha hai? |
| 4 | Condition kya check kar rahi hai? |
| 5 | Loop kahan repeat ho raha hai? |
| 6 | Function/class ka role kya hai? |
| 7 | Output kya aayega? |
| 8 | Error case kya ho sakta hai? |

Example explanation script:

```text
Yeh code student data save karne ke liye hai.
Pehle user se ID aur name input lete hain.
Phir Student object banate hain.
Object ko file line mein convert karte hain.
File append mode mein open hoti hai.
Data students_data.txt mein save hota hai.
Finally success message show hota hai.
```

---

## Final Revision

| Module | Key Point |
|---|---|
| Module 9 | File handling data permanently store karta hai |
| Module 10 | Exception handling program crash hone se bachata hai |
| Module 11 | Modules code ko organize aur reuse karne mein help karte hain |
| Module 12 | OOP real-world entities ko classes and objects mein model karta hai |
| Module 13 | Automation repetitive tasks ko fast banata hai |
| Module 14 | Python email, SMS aur WhatsApp notifications send kar sakta hai |
| Module 15 | Capstone project previous concepts ko combine karta hai |

Happy Coding.
