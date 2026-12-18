# 94_Examination-Timetable-Generator_RU-26-02458_1A
# Examination Timetable Generator

A Python-based console application that automatically generates an
examination timetable from a list of subjects, a starting date, and
optional holiday dates.

## Project Overview

Preparing an examination timetable manually can take time because dates
must be checked against the calendar, Sundays, and declared holidays.
This application automates the scheduling process and displays the
examination date and weekday for each subject.

## Features

-   Generate an examination timetable from user-entered subjects.
-   Preserve the order in which subjects are entered.
-   Schedule one examination per eligible day.
-   Automatically skip Sundays.
-   Skip user-entered holidays.
-   Validate dates entered in `DD-MM-YYYY` format.
-   Reject an empty subject list.
-   Detect and reject duplicate subject names.
-   Display each subject with its assigned date and weekday.

## How It Works

1.  Enter subject names separated by commas.
2.  Enter the starting date in `DD-MM-YYYY` format.
3.  Enter holiday dates separated by commas, or enter `none`.
4.  The application validates the input.
5.  The scheduler checks each date, skips Sundays and listed holidays,
    and assigns the next eligible date to each subject.
6.  The generated timetable is displayed in the console.

## Example

### Input

``` text
Enter subjects separated by commas: DAA, DBMS, OOP, Maths, CSA
Enter start date (DD-MM-YYYY): 12-10-2026
Enter holidays separated by commas (or enter none): 14-10-2026
```

### Output

``` text
EXAMINATION TIMETABLE

DAA  : 12-10-2026 (Monday)
DBMS : 13-10-2026 (Tuesday)
OOP  : 15-10-2026 (Thursday)
Maths: 16-10-2026 (Friday)
CSA  : 17-10-2026 (Saturday)
```

The holiday on `14-10-2026` is skipped.

## Test Cases

The project was tested with the following scenarios:

  -----------------------------------------------------------------------
  Test case               Input / scenario        Expected result
  ----------------------- ----------------------- -----------------------
  1\. Normal input        Multiple subjects and   Timetable is generated;
                          one holiday             the holiday is skipped.

  2\. Boundary / minimum  One subject; starting   Sunday is skipped and
  input                   date is Sunday          the subject is
                                                  scheduled on the next
                                                  eligible day.

  3(a). Invalid date      Start date:             An invalid-date error
  format                  `32-10-2026`            is displayed.

  3(b). Empty subject     No subject is entered   Error: at least one
  list                                            subject is required.

  3(c). Duplicate subject `DAA, DAA`              Duplicate subject is
                                                  rejected.

  4\. Different valid     Seven subjects; no      Timetable is generated
  scenario                holidays                and Sunday is skipped.
  -----------------------------------------------------------------------

## Main Functions

The application is organized around these functions:

-   `validate_subjects()` --- validates the subject list.
-   `validate_date()` --- validates the date input.
-   `validate_holidays()` --- validates the holiday dates.
-   `generate_timetable()` --- generates the examination schedule.
-   `display_timetable()` --- displays the generated timetable.
-   `main()` --- runs the console application.

## How to Run

1.  Install Python 3 on your computer.
2.  Download or clone this repository.
3.  Open the project folder in a terminal.
4.  Run the Python program using the filename of your main Python file.
    For example, if it is named `main.py`:

``` bash
python main.py
```

On some systems, use:

``` bash
python3 main.py
```

## Project Scope

This is a local, console-based application. It generates one timetable
from user-entered subjects, a starting date, and optional holidays. It
does not include a graphical interface, database, room or student
allocation, notifications, or online calendar integration.

## Author

**Moulik Jain**\
B.Tech -- Computer Science and Engineering

**Course:** Programming Fundamentals and Logic Building Using Python


## Project Mentor

**Mentored by:** [Mr. Satyaprakash Sethy](https://github.com/SATYAPRAKASHSETHY)

**GitHub:** [@SATYAPRAKASHSETHY](https://github.com/SATYAPRAKASHSETHY)

**Role:** Python Mentor / Technical Guide
