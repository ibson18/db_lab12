# Experiment 12 — MySQL and GitHub

This public repository contains the test files for Experiment 12 on embedded SQL concepts, MySQL session variables, stored procedures, cursors, and version control.

## Files

- `Experiment 12.sql` — guided `score_lab` examples and the `library_lab` book tasks.
- `github_test.txt` — a small file used to demonstrate uploading, editing, and reviewing commit history.

## Running the SQL

Open `Experiment 12.sql` in MySQL Workbench with the existing `score_lab` and `library_lab` databases. Execute each complete statement separately. The ID 999 lookup is intentional and demonstrates Warning 1329; the stored procedures handle missing rows cleanly.

The script finishes by removing only the procedures created for the experiment. The practice score is deleted inside the procedure and the surrounding transaction is rolled back.

## Version-history check

The test file was uploaded, revised with one additional sentence, and committed again. The commit history therefore shows both the original upload and the later revision.
