# Taxi-Fleet-Operation-System

C-based taxi fleet simulation for student bookings, driver assignment, simulated payments, and fleet reporting.

## Team Members

- Giorgi Jajanidze
- Andria Gabadze
- Timur Kabanchuk

## Project

TUDENGITAKSO is a console application for TalTech students travelling between six fixed locations. It supports student registration, fictional card linking, taxi booking, driver assignment, simulated payment, trip cancellation and completion, and administrator fleet reports.

## Releases

### Release 1

- [Checkpoint 1 submission](docs/R1/TUDENGITAKSO_Checkpoint_1_Submission.md)
- [Release 1 scenario flowcharts](docs/R1/ScenarioFlowchart-R1.pdf)

### Release 2

- [Release 2 SRS](docs/R2/SRS-R2_Updated.docx)
- [Release 2 flowchart](docs/R2/ScenarioFlowchart-R2_Updated.pdf)
- [Release 2 booking/payment test evidence](docs/R2/TUDENGITAKSO_R2_Test_Evidence_2026-10-21.txt)
- [Release 2 fleet test evidence](docs/R2/TUDENGITAKSO_R2_Fleet_Test_Evidence_2026-10-21.txt)
- [Release 2 single-file implementation](docs/Code.c).

### Release 3

R3 separates the program into C modules built with a Makefile. It reads and saves driver records in `drivers.csv`, appends completed trips to `trip_log.csv`, and uses a dynamically allocated driver array that grows when full. Driver statistics persist between runs and are cumulative, not filtered by date.

- [Release 3 SRS](docs/SRS-R3_Updated.docx)
- [Release 3 test evidence summary](docs/R3_Test_Evidence.txt)
- [Release 3 raw test logs](docs/R3/)

### Release 4

R4 selects the Extended level. The driver collection and cumulative driver statistics are restored from `drivers.csv` at startup and saved on exit. Numeric input is validated as a complete line, so values such as `1x` are rejected and payment accepts only a single `0` or `1`.

- [Release 4 SRS (Word)](docs/SRS-R4_Updated.docx)
- [Release 4 SRS (PDF)](docs/SRS-R4_Updated.pdf)
- [Software Development Completion Report (Word)](docs/R4/SW_Development_Completion_Report.docx)
- [Software Development Completion Report (PDF)](docs/R4/SW_Development_Completion_Report.pdf)
- [Completion report (editable Markdown)](docs/R4/SW_Development_Completion_Report.md)
- [R4 test evidence summary](docs/R4/R4_Test_Evidence.txt)
- [R4 test transcripts](docs/R4/)

## Build and Run

Requirements: GCC and Make.

```sh
make clean
make
./tudengitakso
```

On Windows, run these commands in a terminal with GCC and Make installed. The text files `drivers.csv` and `trip_log.csv` are created in the working directory.

## Module Structure

- `main.c`: program startup, data loading/saving, and memory cleanup.
- `menu.c`: client and administrator menus with complete-line input validation.
- `trip.c`: booking validation, locations, distance lookup, and fare calculation.
- `driver.c`: driver selection and dynamic driver-array allocation/resizing.
- `admin.c`: administrator authentication and fleet-change permissions.
- `storage.c`: CSV loading and saving.
- `.h` files: shared data definitions and function declarations.

The files group related responsibilities so changes to one area are easier to locate. The Makefile compiles each module and links the program consistently.

## R3 Metrics and Checks

- C functions: 20, including `main`.
- Bugs fixed during R3 review: 3. The program now rejects non-finite driver distances, preserves an unreadable driver file when falling back to defaults, and reports CSV write/close failures.
- Build: `make clean && make` passed with GCC using `-std=c99 -Wall -Wextra` and no warnings.
- Resize: adding driver ID 3 grew capacity from 2 to 4 and retained the existing records.
- Trip sequence: Karl's en-route status was restored after cancellation; successful completion added one trip and EUR 11.70; repeating completion did not change the totals.
- Persistence: after restart, the fleet report still showed Karl with one completed trip and EUR 11.70.
- Validation: a `nan` distance was rejected both when adding a driver and when loading `drivers.csv`; the unreadable input file was preserved. File write/close failures now return an error to the caller.

See [R3 verification evidence](docs/R3_Test_Evidence.txt) for the test sequence and results. The raw console logs and generated trip log are in [`docs/R3`](docs/R3/).

## R4 Metrics and Checks

- C functions: 26, including `main` and the input helpers.
- R4 defect fixed: numeric prompts now validate complete lines, preventing a valid numeric prefix followed by extra characters from being accepted.
- Build: `make clean && make` passed with GCC using `-std=c99 -Wall -Wextra -g`, with no warnings.
- Payment regression: `1x`, `2`, and `01` were rejected and prompted again; `0` left the booking unpaid.
- Cancellation/completion: cancellation restored Karl's en-route status; a later successful trip added EUR 11.70 exactly once and made Karl free. Repeating completion changed nothing.
- Persistence: the same report was restored after restart.
- Dynamic memory: a third driver grew array capacity from 2 to 4; all three records loaded after restart.

See [R4 verification evidence](docs/R4/R4_Test_Evidence.txt) for detailed scenarios and outputs.

### Raw R3 console evidence

- [Regression run](docs/R3/r3_regression_output.txt)
- [Restart and reload run](docs/R3/r3_restart_output.txt)
- [Invalid-distance validation](docs/R3/r3_invalid_distance_output.txt)
- [Trip log generated by the regression run](docs/R3/trip_log_test_output.csv)
