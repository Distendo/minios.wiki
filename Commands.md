# Shell Commands

The minios shell supports **40+ built-in commands**, command history (16 entries via up/down arrows), mid-line editing (left/right, Home, End, Delete), and **tab completion** (matches commands and filenames).

## General

| Command | Description |
|---------|-------------|
| `help` | Show all available commands |
| `clear` | Clear the terminal |
| `echo <text>` | Print text to terminal |
| `uname` | Print system info |
| `whoami` | Print current user (root) |
| `date` | Show current date/time from RTC |
| `uptime` | Show system uptime |
| `neofetch` | Display fancy system info |
| `about` | Display about message |
| `hostname` | Show hostname |

## System

| Command | Description |
|---------|-------------|
| `shutdown` | Shut down the system (QEMU) |
| `reboot` | Reboot the system |
| `ps` | List running windows |
| `meminfo` | Show memory usage |
| `env` | Show environment variables |
| `sleep <n>` | Delay for N seconds (max 60) |
| `seq <n>` | Print sequence of numbers |
| `expr <expr>` | Evaluate arithmetic expression |
| `which <cmd>` | Locate a command (built-in or file) |
| `true` | Exit with success |
| `false` | Exit with failure |

## File Management

| Command | Description |
|---------|-------------|
| `ls` | List files in filesystem |
| `cat <file>` | View file contents |
| `head <file>` | Show first N lines of file |
| `hexdump <file>` | Hex dump of file |
| `wc <file>` | Word/line/char count of file |
| `rm <file>` | Delete a file |
| `mv <old> <new>` | Rename a file |
| `touch <file>` | Create an empty file |
| `create <file>` | Create a file (`--shell` for .sh) |
| `edit <file>` | Edit a file (opens Notepad in GUI) |
| `basename <path>` | Strip directory from path |
| `dirname <path>` | Strip filename from path |
| `sort <file>` | Sort lines of text |
| `uniq <file>` | Report/filter repeated lines |
| `rev <str>` | Reverse a string |

## GUI Applications

| Command | Description |
|---------|-------------|
| `window` | Open a new terminal window |
| `paint` | Drawing program |
| `snake` | Snake game |
| `browser` | Web browser (HTTP) |
| `settings` | System settings |
| `files` | File manager |
| `calc` | RPN calculator |
| `notepad` | GUI text editor |
| `winver` | About screen |

## Utilities

| Command | Description |
|---------|-------------|
| `yes` | Print y repeatedly |
| `cal` | Show calendar |
| `python <file>` | Run Python script (.py) |
| `tcc <file>` | Compile C source (.c) |
| `apt` | Package manager |

## Tab Completion

Press **Tab** at any prompt to auto-complete commands and filenames:

```
$ cl<Tab>     → $ clear
$ fi<Tab>     → $ files
$ cat /s<Tab> → $ cat /settings.cfg
```

If multiple matches exist, Tab prints them all then re-displays the prompt.

## Command History

- **Up arrow** — recall previous command
- **Down arrow** — recall next command
- History persists across commands (16 entries, newest-first)

## Line Editing

| Key | Action |
|-----|--------|
| Left / Right | Move cursor within line |
| Home | Jump to start |
| End | Jump to end |
| Delete | Delete character at cursor |
| Backspace | Delete character before cursor |
| Tab | Auto-complete |
