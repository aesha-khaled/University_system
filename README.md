# University Course Enrollment System

A console discrete-event simulation (CS 201 project). It processes enroll, drop, open-section, close-section and swap events over timesteps, keeps priority waitlists, auto-promotes students when seats open, and prints statistics at the end.

## Files

| File | Purpose |
| --- | --- |
| `enrollment_system.cpp` | The whole program (single file) |
| `README.md` | This file |

## Build and run

```
g++ -o enrollment enrollment_system.cpp
./enrollment
```

On Windows: `enrollment.exe`.

## How to use

The program asks for everything in this order:

1. **Prerequisites**: number of pairs, then for each pair the prerequisite course and the course that requires it.
2. **Sections**: number of sections, then for each: section ID, course ID, capacity, start time, end time (numbers; end must be after start).
3. **Students**: number of students, then for each: student ID, level (Senior / Junior / Sophomore / Freshman), GPA (0 to 4), maximum credit limit, and the completed courses.
4. **Events**: number of events, then for each: type, timestep (1 or more) and its details.
5. **Output file name**: where the results will be saved (for example `output.txt`).

Invalid entries (wrong type, duplicate ID, out-of-range number) are rejected and asked again.

### Event types

| Code | Meaning | Details asked |
| --- | --- | --- |
| `E` | Enroll | student ID, section ID |
| `D` | Drop | student ID, section ID |
| `O` | Open a section | new section ID, course ID, capacity, start, end |
| `X` | Close a section | section ID |
| `S` | Atomic swap | student ID, FROM section, TO section |

Events can be entered in any order. They run in order of timestep, and events at the same timestep run in the order entered.

## During the simulation

At each timestep the screen shows:

- the events executed and their results,
- the automatic waitlist promotions,
- a snapshot of every section (roster, capacity, waitlist head) and every student (credits and schedule),
- the next 5 upcoming events.

Press **Enter** to go to the next timestep.

## Rules applied

- **Enroll checks, in order:** duplicate course, prerequisites (`Prereq`), time overlap (`Time`), credit limit (`Credits`). If all pass and the section is full, the student is waitlisted.
- **Waitlist priority:** higher level first (Senior > Junior > Sophomore > Freshman), then earlier request timestep, then higher GPA.
- **Auto-promotion:** when a seat opens (drop, swap, section opened or expanded), the best waitlisted student who is still eligible is enrolled at the same timestep.
- **Swap:** the destination is checked as if the source section were released. Either both the drop and the enroll happen, or nothing changes.
- **Close:** enrolled and waitlisted students are removed and logged.
- Every course has a default of 3 credit hours.

## Output

After the last timestep the program prints the full log and summary on screen, and writes the same text to the output file you named.

Log line format: `TS Action SID SecID Result [Reason]`

```
1 Enroll S103 SEC1 OK
2 Enroll S102 SEC1 Waitlisted
5 Drop S103 SEC1 OK
5 Promote S102 SEC1 OK
```

The summary contains:

- request outcomes (total, accepted, waitlisted, rejected) and swap counts,
- average time-to-enroll and total promotions (churn),
- seat utilization per section,
- acceptance rate by student level,
- conflicts prevented (Time, Prereq, Credits, other).

## Search menu

After the summary, a menu lets you look up a student by ID, a section by ID, or the log entries for a student or section ID. Choose `0` to exit.

## Data structures

Everything is built from linked lists and pointers, with no STL containers: courses, sections, students, rosters, schedules and completed courses are linked lists; the event queue is a time-ordered linked list; each waitlist is a priority-ordered linked list; the audit log is a linked list with head and tail pointers.
