# Week 01 — Weekly Task

## Requirements Completed
1. Created the `~/ros2_workspace/` directory in the home directory with `src/`, `logs/`, and `config/` subdirectories.
2. Created `~/ros2_workspace/README.md` with the required workspace title and environment details.
3. Created `~/ros2_workspace/config/setup_notes.txt` with the required configuration note.
4. Used `tree -U` to display the directory structure of `~/ros2_workspace/`.
5. Saved the `tree` output into `~/workspace_structure.txt`.
6. Took a screenshot of the terminal showing the `tree` command and its output.

## Commands Used
* **`mkdir`** — Creates new directories.
* **`cd`** — Changes the current directory.
* **`pwd`** — Prints the full path of the directory you are currently in.
* **`cat`** — Displays a file's contents.
* **`touch`** — Creates a new empty file.
* **`nano`** — Edits the file.
* **`ls`** — Lists the files and folders in the current directory.
* **`tree`** — Displays folders and files in a tree structure.

## Directory Structure (`tree -U ~/ros2_workspace`)
```text
/home/ammar-abugosh/ros2_workspace
├── config
│   └── setup_notes.txt
├── logs
├── README.md
└── src
```

## Contents of `~/ros2_workspace/README.md`
```markdown
# ROS 2 Workspace
This workspace is prepared for ROS 2 development.
- Ubuntu 24.04 LTS
- ROS 2 Jazzy Jalisco
```

## Contents of `~/ros2_workspace/config/setup_notes.txt`
```text
Configuration files will be placed here.
```

## Screenshot
![tree output](screenshots/tree-output.png)

## Files
* [workspace_structure.txt](workspace_structure.txt)

## Validation Checklist
- [x] `~/ros2_workspace/` created with `src/`, `logs/`, and `config/`
- [x] `README.md` created inside `~/ros2_workspace/`
- [x] `setup_notes.txt` created inside `~/ros2_workspace/config/`
- [x] `workspace_structure.txt` generated and uploaded to `week-01/`
- [x] Screenshot uploaded to `week-01/screenshots/tree-output.png`
