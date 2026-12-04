# Collection Manipulator - Student Data Organizer

A simple Python console application that stores and manages student records using Python collections such as lists, dictionaries, sets, and tuples.

## Features

- Add a new student record
- Display all saved student records
- Update an existing student record
- Delete a student record using Student ID
- Display all unique subjects offered
- Exit the program

## Requirements

- Python 3.x

No external libraries or packages are required.

## How to Run

1. Save the Python code in a file, for example:

   ```bash
   student_data_organizer.py
   ```

2. Open a terminal or command prompt.

3. Run the program using:

   ```bash
   python student_data_organizer.py
   ```

   On some systems, you may need to use:

   ```bash
   python3 student_data_organizer.py
   ```

## Menu Options

| Option | Description |
|---|---|
| `1` | Add a new student |
| `2` | Display all students |
| `3` | Update an existing student |
| `4` | Delete a student by Student ID |
| `5` | Display all subjects offered |
| `6` | Exit the program |
| Any other value | Shows an invalid-choice message |

## Student Details Collected

When adding a student, the program asks for:

- Student ID
- Name
- Age
- Grade
- Date of Birth in `YYYY-MM-DD` format
- Subjects, entered as comma-separated values

Example:

```text
Enter Student ID : S101
Enter Name : John
Enter Age : 20
Enter Grade : A
Enter Date of Birth (YYYY-MM-DD) : 2006-05-10
Enter Subjects (comma separated) : Python, Math, Science
```

## Python Collections Used

| Collection | Variable | Purpose |
|---|---|---|
| List | `students` | Stores all student records |
| Dictionary | `student` | Stores one student's details as key-value pairs |
| Set | `subject_set` | Stores unique subjects and removes duplicates |
| Tuple concept | `tup_id`, `tup_dob` | Represents immutable student ID and date of birth |

Python lists are mutable sequences, dictionaries store key-value pairs, and sets store unordered collections of unique elements. [19][21] Tuples are immutable sequences, meaning their contents cannot be changed after creation. [20][22]

## Option 1: Add Student

The program collects the student's details, removes extra spaces from subject names, converts the subjects into a set, and adds the complete record to the `students` list.

Example subject input:

```text
Python, Math, Python
```

The stored subject set will contain only:

```text
Python, Math
```

## Option 2: Display All Students

If records exist, the program displays each student's:

- Student ID
- Name
- Age
- Grade
- Date of Birth
- Subjects

If no records are available, it displays:

```text
No records found!...
```

## Option 3: Update Student

The user enters a Student ID. If the ID is found, the program asks for new values.

- If a new name, grade, or subject list is entered, it updates that field.
- The program also asks for a new age.
- The updated student record remains in the `students` list.

## Option 4: Delete Student

The user enters a Student ID. If a matching student is found, the record is removed from the `students` list.

If the ID is not found, the program displays:

```text
Student ID Not Found!
```

## Option 5: Display Subjects Offered

The program displays the subjects stored in student records.

Because subjects are stored in sets, duplicate subject names are automatically removed.

## Option 6: Exit

Selecting option `6` displays a thank-you message and ends the program using the `break` statement.

## Important Notes

- The program expects numeric input for age and menu choices.
- If the user enters text where a number is required, the program may show an error because `int()` cannot convert non-numeric text.
- Student ID and Date of Birth are stored as strings in the current code.
- The update option currently asks for a new age even if the user does not want to change it.
- The subjects display may show subjects in a different order each time because sets are unordered. [19][22]

## Future Improvements

- Add error handling using `try` and `except`
- Prevent duplicate Student IDs
- Validate the Date of Birth format
- Allow users to skip updating the age field
- Search for a student by ID or name
- Save student records to a file
- Sort student records by name or ID

## License

This project is for educational purposes.
