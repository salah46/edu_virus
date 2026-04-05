# Educational Virus Demo

`edu_virus.py` is an educational proof-of-concept script created for a systems security course project.

## What it does

- Prints a harmless payload message intended to demonstrate a virus-style notification.
- Scans a target directory for immediate subfolders.
- Copies itself into each subfolder.
- Creates a hidden marker file named `.infected` inside each folder to avoid re-infecting the same directory.
- Executes each replicated copy as a separate process.
- Replicated copies stop after showing the payload when launched with `--replicated`.

## Key behaviors demonstrated

- **Replication**: copies itself into subfolders of a selected directory.
- **Execution**: runs each replicated copy automatically.
- **Payload**: displays a harmless message.
- **Persistence**: uses a marker file to avoid repeated infection.

## Safety note

This script is intended only as a harmless demonstration. It does not delete or modify existing files beyond creating its own copy and a marker file in subfolders. Use it with caution and only in a safe test environment.

## Usage

1. Open a terminal.
2. Change to the directory containing `edu_virus.py`.
3. Run:

```bash
python3 edu_virus.py
```

4. Enter the target directory path when prompted.
   - By default the script uses the current working directory as the target.
   - You can change this behavior in `edu_virus.py` by editing the target selection logic around lines 92 and 177.

## Behavior details

- If a folder already contains `.infected`, the script skips that folder.
- If a folder contains the marker file but not the virus script, the script may copy itself again to recover from a partial infection.
- When a replicated copy runs, it shows the payload message and waits for Enter before exiting.

## Notes

- The target directory is chosen interactively.
- The script assumes `python3` is available on non-Windows systems.
- On Windows, it uses a new console window for replicated copies.
