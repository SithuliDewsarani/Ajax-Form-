# Student Registration Form

A simple HTML, CSS, and jQuery web page for registering students and displaying their details in a dynamic table. It also automatically extracts the **Birthday** and **Gender** from a **Sri Lankan NIC** number.

## Features

Student Registration Form: Collects Name, Age, City, NIC, Birthday, and Gender.
Sri Lankan NIC Auto-Fill:
  * Supports old 9-digit NIC numbers ending with `V` or `X` (e.g., `981234567V`) and new 12-digit NIC numbers (e.g., `199812304567`).
  * Automatically calculates and fills the **Birthday** (`YYYY-MM-DD`) and **Gender** (`Male` / `Female`) as you type the NIC.
  * Allows manual adjustment if needed.
Form Validation: Checks that all fields are filled before adding a row to the table.
Dynamic Students Table: Appends submitted student records into a styled table and resets the form after saving.

## Technologies Used

* HTML5
* CSS3 (Card layout, responsive grid, table styling, and gender badges)
* JavaScript & jQuery (3.7.1)

## How to Run

1. Save the code as an `.html` file (for example, `student-form.html`).
2. Open the file directly in any web browser or run it using VS Code 
