# LogLens Setup and Usage Guide

This guide explains how to get LogLens v1.0, check that it runs on the included sample file, and then use it on your own CSV log file. For a short overview of what LogLens does, see the [README](../README.md).

The guide is written for students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens before.

> **No installation step:** LogLens is a single Python script that uses only the Python standard library. You do not run `pip install` or install any packages. "Setup" means having Python and a copy of the repository files.

## Before you begin

You need:

- **Python 3.10 or newer** (Step 1 shows how to check)
- **A terminal**, such as Terminal on macOS or Linux, or Command Prompt or PowerShell on Windows
- **A copy of the LogLens repository files** (Step 2)

You do not need a network connection to run LogLens. It reads your file locally and does not upload, transmit, or store your data anywhere else.

## Step 1: Check your Python version

In a terminal, run:

```bash
python --version
```

The output should report version 3.10 or higher, for example `Python 3.12.1`.

If the command is not found, or it reports a version older than 3.10, try the other Python launcher names:

```bash
python3 --version
```

```bash
py --version
```

Use whichever name reports 3.10 or newer in place of `python` in every command in this guide. If none of them do, install Python 3.10 or newer before you continue.

## Step 2: Get the LogLens files

Get a copy of the LogLens repository, either by downloading it as a ZIP archive and extracting it or by cloning it with Git.

Either way, you end up with a folder that contains at least these files:

```text
loglens.py
README.md
data/
    sample_logs.csv
docs/
    INSTALL.md
```

This folder is the **repository root**. If you downloaded a ZIP archive, make sure you have extracted it. If extracting the archive created a folder inside another folder, the repository root is the one that directly contains `loglens.py`.

## Step 3: Open a terminal in the repository root

Use the `cd` command to move to the repository root. Replace `path/to/loglens-folder` with the actual location of the folder on your computer:

```bash
cd path/to/loglens-folder
```

To confirm that you are in the right place, list the folder's contents (`ls` on macOS or Linux, `dir` on Windows). You should see `loglens.py` in the list.

Run every command in the rest of this guide from the repository root.

## Step 4: Run LogLens on the sample file

The repository includes a sample log file, `data/sample_logs.csv`. Use it to check that LogLens works before you try your own data.

Count only the `ERROR` records:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

Count all records by leaving out the optional `--level` argument:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

If you see these outputs, LogLens is set up correctly. If you see an error instead, go to [Troubleshooting](#troubleshooting).

## Step 5: Run LogLens on your own CSV file

### Check the file format

Your file must meet these requirements:

- **Header row:** The first row must contain columns named exactly `timestamp`, `level`, and `message`, in lowercase. Other names, such as `date`, `severity`, or `details`, are rejected. Additional columns are allowed.
- **Level values:** LogLens recognizes the levels `INFO`, `WARN`, and `ERROR`. When you use `--level`, it matches values exactly, so a record whose level is written `error` or `Error` is not counted as `ERROR`.
- **Encoding:** LogLens reads the file as UTF-8 text.

### Run the command

Your file does not need to be inside the repository. Give LogLens its path, replacing `path/to/your-log.csv` with the location of your file:

```bash
python loglens.py --file path/to/your-log.csv --level WARN
```

If the path contains spaces, put it in quotation marks, for example `--file "path/to/my log.csv"`.

The `--level` value must be `INFO`, `WARN`, or `ERROR` in uppercase. To count all records, leave out `--level`. To see every available option, run:

```bash
python loglens.py --help
```

LogLens only reads your file. It does not change, repair, or rewrite it.

## Troubleshooting

LogLens prints error messages after a `usage:` line that summarizes the valid options. Find the message you see in this table.

| Message or symptom | Likely cause | What to do |
| --- | --- | --- |
| The terminal says `python` is not found or not recognized. | Your Python launcher has a different name. | Try `python3` or `py` instead (see [Step 1](#step-1-check-your-python-version)). |
| `error: the following arguments are required: --file` | The command does not include `--file`. | Put `--file` before the path, for example `--file data/sample_logs.csv`. |
| `error: argument --level: invalid choice: 'error'` | The level is not one of the accepted values, or it is not in uppercase. | Use `INFO`, `WARN`, or `ERROR` in uppercase. |
| `error: File not found: data/sample_logs.csv` | The terminal is not in the repository root, or the path has a typo. | Return to the repository root ([Step 3](#step-3-open-a-terminal-in-the-repository-root)) and check the path's spelling. You do not need to reinstall Python. |
| `error: CSV must contain timestamp, level, and message columns` | The header row is missing, or the column names do not match exactly. | Rename the header columns to `timestamp`, `level`, and `message` ([Step 5](#check-the-file-format)). |
| `error: Cannot read file: ...` | Your user account does not have permission to read the file. | Check the file's permissions, or copy the file to a location you can read. |
| The count is lower than you expected. | Some level values in the file are not exactly `INFO`, `WARN`, or `ERROR` (for example, lowercase `error`). | Check how levels are written in your file. LogLens counts only exact, uppercase matches. |

## Reporting a problem

If the troubleshooting table does not solve the problem, contact the project maintainers with:

- the exact command you ran
- the complete error message
- your Python version (the output of `python --version`)
- a short description of what you expected to happen and what happened instead
- if the problem depends on your data, a **small, sanitized example** CSV file: just the header row and the few records needed to show the problem

> **Protect sensitive data:** Do not post private or sensitive log data publicly, and do not attach your original log file. Logs can contain usernames, IP addresses, hostnames, file paths, or other confidential details. Before you share an example, replace that information with placeholder values. For example, change `Login failed for jsmith from 10.4.2.17` to `Login failed for USER from IP_ADDRESS`.
