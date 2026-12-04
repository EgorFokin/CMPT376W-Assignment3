# LogLens

LogLens v1.0 is a command-line Python script that counts the records in a CSV log file. It can count every record or only the records at one log level: `INFO`, `WARN`, or `ERROR`.

This README gives an overview and a quick start. For step-by-step setup, input file requirements, and troubleshooting, see the [LogLens Setup and Usage Guide](docs/INSTALL.md).

## Who this is for

This documentation is written for students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens before. It does not assume that you know this repository's structure, commands, or options.

## What LogLens does and does not do

LogLens:

- reads a CSV log file and prints how many records it contains, either in total or at a single log level
- runs locally on your computer

LogLens does **not**:

- repair, rewrite, or otherwise modify your CSV file
- upload, transmit, or store your data outside your computer
- diagnose system failures or explain why an error happened; it only counts records

## Requirements

- **Python 3.10 or newer.** To check your version, see [Step 1 of the setup guide](docs/INSTALL.md#step-1-check-your-python-version).
- **No other software.** LogLens uses only the Python standard library, so you do not need `pip install` or any third-party packages.

## Quick start

1. Get a copy of the repository files (see [Step 2 of the setup guide](docs/INSTALL.md#step-2-get-the-loglens-files)).
2. Open a terminal in the **repository root**. This is the folder that contains `loglens.py`, along with the `data` and `docs` folders.
3. Run LogLens on the included sample file, `data/sample_logs.csv`:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

> **Note:** The examples in this documentation use `python`. On some computers, the Python launcher is named `python3` or `py` instead. If `python` does not work, use one of those names in every command.

## Usage

```bash
python loglens.py --file PATH_TO_CSV [--level LEVEL]
```

| Option | Required? | Description |
| --- | --- | --- |
| `--file PATH_TO_CSV` | Yes | Path to the CSV log file to read. |
| `--level LEVEL` | No | Count only records at this level. Must be `INFO`, `WARN`, or `ERROR`, in uppercase. If you omit it, LogLens counts all records. |
| `--help` | No | Show the available options and exit. |

To count all records in the sample file, leave out `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

## Input format

LogLens reads a CSV file whose header row has columns named exactly `timestamp`, `level`, and `message`. For example, these are the first lines of `data/sample_logs.csv`:

```text
timestamp,level,message
2026-01-03T09:00:00Z,INFO,Startup complete
2026-01-03T09:05:00Z,WARN,Memory usage high
2026-01-03T09:10:00Z,ERROR,Connection lost
```

The full input requirements are in [Step 5 of the setup guide](docs/INSTALL.md#step-5-run-loglens-on-your-own-csv-file).

## Getting help

1. Run `python loglens.py --help` to confirm the available options.
2. Check the [troubleshooting table](docs/INSTALL.md#troubleshooting) in the setup guide.
3. If you still need help, describe the problem to the project maintainers. See [Reporting a problem](docs/INSTALL.md#reporting-a-problem) for what to include.

> **Protect sensitive data:** Do not post private or sensitive log data publicly. When you ask for help, describe the problem and share a small, sanitized example instead of your original log file.
