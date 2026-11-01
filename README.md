# Multi-File_Data_Processing_Pipeline
## Overview
Soko Fresh Supermarkets runs branches in Nairobi, Mombasa, Kisumu and Nakuru. Every night each branch's till system drops a CSV of the day's sales into a shared folder, and finance builds its reports from them.

The files are not as clean as finance assumes. Branch exports sometimes leave fields blank, a retry can re-send yesterday's transactions, and a recent POS upgrade quietly changed one column's name. Your job is to build a pipeline that discovers every daily file, checks it, cleans what can be trusted, combines the good rows into one CSV, and keeps a separate, explainable record of everything it refused — so finance can chase the branches instead of chasing you.

__Objectives__
1. Discover and read many files from a folder using pathlib and the csv module
2. Validate file structure against a set of required columns
3. Detect missing values, invalid numbers and duplicate transaction IDs across files
4. Clean and consolidate records using loops, dictionaries, sets and comprehensions
5. Separate accepted and rejected records with a reason for every rejection
6. Produce a processing summary an operations team can read at a glance

### Key steps followed
*1. Read multiple CSV files*

Implement read_transactions(path) to read one daily file into a header and a list of row dicts. Every row must keep track of the file (and line number) it came from, because the rejected-records report needs it.

*2. Discover files with pathlib*

Implement discover_files(folder, pattern) using pathlib.Path.glob so the pipeline picks up any transactions_*.csv dropped in the folder, sorted by date. Adding a fourth day's file must need zero code changes.

*3. Validate required columns*

Implement validate_columns(header, required) with set operations. Decide what happens to a file whose header is wrong — reject the whole file, or map a known alias — and justify the choice in your README.

*4. Find missing values and duplicate transaction IDs*

Implement find_problems(row, seen_ids) to return every reason a row is invalid: blank required fields, quantities or prices that are not positive numbers, and IDs already seen anywhere in this run (including in earlier files). A row can have more than one reason.

*5. Clean records with loops, dicts, sets and comprehensions*

Implement clean_row(row) to strip whitespace, convert numbers to int, and add a computed line_total. Use at least one comprehension and one set in your cleaning stage, and avoid pandas for this step.

*6. Combine valid records into one CSV*

Write all accepted rows to output/consolidated_transactions.csv with the columns shown in the expected output, including source_file. Exact repeats of an already-accepted transaction must appear only once.

*7. Save rejected records separately*

Write every rejected row to output/rejected_transactions.csv with its source file, row number and all of its reasons joined into one field. Nothing that was read may silently disappear: accepted + rejected must equal rows read.

*8. Generate a processing summary*

Implement build_summary(stats) and print it at the end of a run (also save it to output/summary.txt). Follow the layout in the expected-output resource; the numbers must reconcile with the two CSVs.
