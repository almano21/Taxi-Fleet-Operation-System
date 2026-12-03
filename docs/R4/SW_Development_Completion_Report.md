# Software Development Completion Report

**Project:** TUDENGITAKSO — Taxi Fleet Operation System  
**Course:** ICS0004 Fundamentals of Programming  
**Release:** 4 (Final Checkpoint)  
**Team:** Giorgi Jajanidze, Andria Gabadze, Timur Kabanchuk  
**Date:** 3 December 2026

## 1. Completed program

TUDENGITAKSO is a C console application for TalTech students. It supports student registration, fictional card linking, taxi booking between fixed locations, simulated driver assignment and payment, trip cancellation and completion, and authenticated fleet reporting. Release 4 uses the **Extended** level: it restores the dynamic driver collection and cumulative statistics from `drivers.csv` at startup and saves them before exit. Completed trips are appended to `trip_log.csv`.

This is a classroom simulation. It does not process real payments, use GPS, or permanently store client and card profiles.

## 2. Team contributions and evidence

Some work was shared. In particular, Andria and Timur collaborated on debugging, dynamic memory, CSV storage, SRS support and tests. The evidence below identifies the code and documents that show the team’s work; shared evidence is listed for both contributors where appropriate.

| Team member | Contribution | Evidence |
|---|---|---|
| **Giorgi Jajanidze** | Wrote and edited the core application, especially the menu, booking workflow and driver selection. Created and organized the GitHub repository and prepared the SRS and flowcharts. | `menu.c` (`runMainMenu`); `trip.c` (booking rules and route/fare functions); `driver.c` (`selectDriver`); `README.md`; `docs/SRS-R4_Updated.docx`; `docs/R2/ScenarioFlowchart-R2_Updated.pdf`. |
| **Andria Gabadze** | Collaborated on debugging, dynamic-memory management and file storage; helped Giorgi with SRS work; participated in testing. | `driver.c` (`createDriverArray`, `doubleDriverArray`, `addDriver`, `freeDriverArray`); `storage.c` (`loadDrivers`, `saveDrivers`, `appendTripLog`); `docs/R3_Test_Evidence.txt`; `docs/R4/R4_Test_Evidence.txt` and the R4 test transcripts. |
| **Timur Kabanchuk** | Collaborated with Andria on debugging, dynamic memory and file storage; helped review SRS work and participated in testing. | Shared implementation evidence in `driver.c` and `storage.c`; `docs/R3/` regression/restart logs; `docs/R4/R4_Test_Evidence.txt` and the R4 test transcripts. |

## 3. Why we implemented it this way

The program is split into `.c` and `.h` modules so the menu, trip rules, driver operations, administrator actions and storage have clear responsibilities. The Makefile builds those modules together consistently. A dynamic array is used because an administrator can add drivers; `count` records how many drivers exist and `capacity` records how many slots are allocated. Resizing uses a temporary pointer so a failed `realloc` does not lose the original array.

CSV files were chosen because the project requires simple text-file storage and the records can be inspected with ordinary tools. Driver status and cumulative statistics are restored at startup and saved at exit; trip history is appended separately. Complete-line input validation was added after the lecturer found that numeric-prefix input such as `1x` could be accepted as payment success and leave `x` for the next prompt. The revised prompts reject malformed lines before changing trip state.

## 4. Verification results

The program builds with GCC using `-std=c99 -Wall -Wextra -g`. `make clean && make` completed without warnings or errors. The source contains 26 function definitions, including `main` and the input helpers. The R4 input defect was fixed by checking complete input lines at all numeric prompts and accepting only a single `0` or `1` for simulated payment.

Executed checks showed that:

- Karl was assigned to a TalTech-to-Airport booking when he was en route and Gustavo was unavailable; the route was 9.2 km and cost €11.70.
- Payment inputs `1x`, `2` and `01` were rejected and prompted again. Entering `0` left the booking unpaid; cancellation restored Karl’s en-route status and left the report unchanged.
- A new booking was paid and completed. Karl became free and the report increased to one trip and €11.70 exactly once. Repeating completion made no further change.
- Restarting restored the same report. In a separate test, adding a third driver grew capacity from 2 to 4, preserved all driver details and restored all three drivers after restart.
- Malformed input at the main-menu, order-hour and pickup-location prompts was rejected without affecting the next prompt.

Detailed results and raw console output are in `docs/R4/R4_Test_Evidence.txt` and the adjacent transcript files. These results apply to the executed scenarios only; they do not claim exhaustive testing of every input or operating-system failure.

## 5. What worked and what remains limited

The integrated registration, booking, driver assignment, simulated payment, cancellation, completion, report, administrator, dynamic-memory and text-file persistence paths worked in the executed checks. Tested invalid inputs produced messages and preserved the trip, driver and report state.

The project remains intentionally small: it uses fixed locations, simulated driver distances, one student profile per run and fictional card details. It has no real payment processing or live location services. Client and card data are session-only. The recorded tests do not cover every possible file-system or allocation failure.

## 6. Live demonstration plan

1. Start the application and show driver records restored from `drivers.csv`.
2. Register a demo student and link fictional card details.
3. In fleet administration, set Karl to en route and Gustavo to unavailable.
4. Book TalTech Main Building to Tallinn Airport and show Karl, 9.2 km and €11.70.
5. At payment, enter `1x` and show it is rejected. Enter `0`, cancel the booking and show Karl restored and the report unchanged.
6. Book the same route again, pay successfully, complete it, and show one trip / €11.70. Attempt completion again and show that totals do not increase.
7. Exit and restart; show that the report is restored from the CSV file.

## 7. Submission files

- `README.md`: build instructions, module overview, release links and R4 metrics.
- `docs/SRS-R4_Updated.docx` and `.pdf`: updated existing SRS sections and recorded test results.
- `docs/R4/R4_Test_Evidence.txt`: R4 test summary and observed outcomes.
- `docs/R4/r4_*.txt`: raw transcripts for regression, restart, input validation and dynamic-array checks.
- The `.c` and `.h` files and `Makefile`: program source and build instructions.
- `drivers.csv`: clean sample driver records. `trip_log.csv` is created/appended when trips complete.
