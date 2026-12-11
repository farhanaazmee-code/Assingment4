# Python DateTime and JSON

This repository contains two simple Python programs developed for academic purposes to practice and demonstrate basic Python programming concepts, including working with date and time and converting Python dictionaries into JSON strings.

## Projects

### 1. Current Date and Time

The Current Date and Time program uses Python's built-in datetime module to retrieve and display the current date and time.

**Features:**

- Imports the datetime module.
- Retrieves the current date and time.
- Formats the date and time using strftime().
- Displays the formatted date and time.

**Example Output:**

```text
Current Date and Time: 2026-12-11 18:25:45
```

*Note: The output depends on the actual date and time when the program runs.*

### 2. Dictionary to JSON

The Dictionary to JSON program creates a Python dictionary containing a student's name, age, and department. It then converts the dictionary into a JSON string using Python's built-in json module.

**Features:**

- Imports the json module.
- Creates a dictionary containing student information.
- Stores the student's name, age, and department.
- Converts the dictionary into a JSON string using json.dumps().
- Displays the converted JSON string.

**Input:**

```python
student = {
    "name": "Rahim",
    "age": 20,
    "department": "CSE"
}
```

**Expected Output:**

```text
{"name": "Rahim", "age": 20, "department": "CSE"}
```

## Technologies Used

- Python
- datetime module
- json module
- Dictionaries
- datetime.now() method
- strftime() method
- json.dumps() method
- Variables
- print() function

## Project Structure

```text
Python-DateTime-and-JSON/
│
├── Current Date and Time/
│   └── problem1.py
│
├── Dictionary to JSON/
│   └── problem2.py
│
└── README.md
```

## Setup and Run Instructions

### Prerequisites

Make sure Python is installed on your computer.

### Run Current Date and Time

Open a terminal and navigate to the Current Date and Time folder, then run:

```bash
python problem1.py
```

The program will display the current date and time.

### Run Dictionary to JSON

Navigate to the Dictionary to JSON folder and run:

```bash
python problem2.py
```

The program will convert the student dictionary into a JSON string and display the result.

## Academic Purpose

These projects are created for academic purposes as part of Python programming practice. They demonstrate fundamental Python concepts, including working with built-in modules, retrieving date and time information, handling dictionaries, and converting structured data into JSON format.

## Conclusion

These two projects provide simple examples of using Python's built-in modules to perform different programming tasks. The Current Date and Time project focuses on retrieving and formatting date and time information, while the Dictionary to JSON project demonstrates how to convert Python dictionaries into JSON strings.
