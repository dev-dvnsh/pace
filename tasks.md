# Pace — Build Tasks

A global CLI time tracker built in Go. Tracks what you're working on across any period — a week, a sprint, a month, or a custom range. One tool, one place, works for developers, learners, or anyone who wants a minimal CLI to stay on top of their time.

Data lives in `~/.pace/periods/` and is accessible from anywhere on your machine.

---

## Task 1: Set Up Go Project Structure and Initialize Cobra CLI

**What this step does:**
Creates the project skeleton — Go module, folder structure, and a working binary that responds to `--help`. This is the foundation every other task builds on. Nothing functional yet, just the frame.

**Prerequisites:**
- Go installed (`go version` should return 1.21+)
- A terminal and a code editor
- Basic comfort running commands from a terminal

**What to learn:**
- What a Go module is and what `go mod init` does
- The purpose of `go.mod` and `go.sum`
- How Cobra structures a CLI: root command, subcommands, `Execute()`
- How Go organizes code into packages and what `main.go` is responsible for
- How to add an external dependency with `go get`
- Read the Cobra README: https://github.com/spf13/cobra

**What to execute:**
1. Create a project directory and `cd` into it
2. Run `go mod init github.com/yourusername/<toolname>` (use any module path you like)
3. Install Cobra: `go get github.com/spf13/cobra`
4. Create the following layout:
   ```
   <toolname>/
   ├── main.go
   └── cmd/
       └── root.go
   ```
5. In `root.go`, define a root Cobra command with a short one-line description of the tool
6. In `main.go`, call the root command's `Execute()` function
7. Run `go run main.go --help` and confirm output appears
8. Run `go build -o <toolname> .` to produce a binary, then run `./<toolname> --help`

**If you get stuck:**
Share the full contents of `main.go` and `cmd/root.go`, the exact error message, and which step caused it. Also include output of `go version` and `cat go.mod`.

**What success looks like:**
```
$ ./<toolname> --help
Track your time across any period — week, sprint, month, or custom.

Usage:
  <toolname> [command]

Available Commands:
  help        Help about any command

Flags:
  -h, --help   help for <toolname>

Use "<toolname> [command] --help" for more information about a command.
```

**Document your learning:**
Once the binary builds and `--help` works, write a short entry in a `devlog.md` (or wherever you keep notes) answering:
- What does `go mod init` actually create, and why is the module path needed?
- How does Cobra know which function to run when you type a command?
- What confused you most about Go's project layout coming from Node.js, and how did you resolve it?
- Anything that surprised you — a compiler error, a Go behavior, something that worked differently than expected.

Keep it informal. A few sentences per point is enough.

---

## Task 2: Design the Data Model and Global Storage Structure

**What this step does:**
Defines how all data is structured and where it lives on disk before writing a single command. Getting this right early means you won't need to refactor your JSON shape mid-project. This task is design and code — no user-facing commands yet.

**Prerequisites:**
- Task 1 complete
- Basic understanding of Go structs from Task 1 reading

**What to learn:**
- How Go structs work and how to define nested structs (a Period contains Tasks)
- How JSON struct tags (`json:"fieldName"`) control what gets written to disk
- How `os.UserHomeDir()` works and how to build cross-platform file paths with `filepath.Join`
- How `os.MkdirAll` creates a full directory path if it doesn't exist
- How to write and read a file with `os.WriteFile` and `os.ReadFile`
- What `encoding/json` `Marshal` and `Unmarshal` do

**What to execute:**
1. Create `cmd/storage.go` — this file will hold all data model definitions and file helpers
2. Define the following structs:
   ```
   Task
     Name           string
     Category       string
     TargetMinutes  int
     LoggedMinutes  int

   Period
     ID          string     (e.g. "2025-05-26_2025-06-01")
     Focus       string     (the one-liner goal for this period)
     StartDate   string     (stored as YYYY-MM-DD)
     EndDate     string     (stored as YYYY-MM-DD)
     Tasks       []Task
   ```
3. Write a helper function `storageDir()` that returns `~/.pace/periods/`
4. Write a helper function `savePeriod(p Period)` that marshals to indented JSON and writes to `~/.pace/periods/<ID>.json`
5. Write a helper function `loadLatestPeriod()` that reads all files in the directory, sorts by filename, and returns the most recent one unmarshalled into a Period
6. Write a small test in `main.go` temporarily: create a dummy Period, save it, load it back, and print the Focus field to confirm the round-trip works
7. Remove the test from `main.go` once confirmed

**If you get stuck:**
Share `cmd/storage.go`, the exact error, and — if the file was created — paste its raw contents. If the load is failing, describe what `loadLatestPeriod()` is returning vs what you expect.

**What success looks like:**
A file like `~/.pace/periods/2025-05-26_2025-06-01.json` gets created and read back correctly. The printed Focus matches what you put in. No errors. The file looks like:
```json
{
  "id": "2025-05-26_2025-06-01",
  "focus": "Test period",
  "startDate": "2025-05-26",
  "endDate": "2025-06-01",
  "tasks": []
}
```

**Document your learning:**
- How do Go struct tags work — what happens if you omit them?
- What does `filepath.Join` do that plain string concatenation doesn't handle?
- What is the difference between `json.Marshal` and `json.MarshalIndent`?
- Did the round-trip (save → load → print) work first try? If not, what was off and how did you find it?

---

## Task 3: Implement `new` — Create a New Period Interactively

**What this step does:**
Adds the first real user-facing command. The user runs `new` and is walked through setting a focus, choosing a duration (week / month / custom end date), and adding tasks with categories and target minutes. The period is saved to `~/.pace/periods/`.

**Prerequisites:**
- Task 2 complete — storage helpers work and the data model is defined

**What to learn:**
- How to read user input interactively from stdin using `bufio.Scanner`
- How to present a numbered menu and read the user's choice
- How to parse and validate a date string in Go using `time.Parse` with the layout `"2006-01-02"` (Go's reference time — read why this specific date is used)
- How to add N days to a `time.Time` value using `.AddDate()`
- How to format a `time.Time` back to a string with `.Format()`
- How to register a new Cobra subcommand

**What to execute:**
1. Create `cmd/new.go`
2. Define a Cobra command named `new`
3. In the `Run` function, walk the user through this flow interactively:
   - Ask: "What's the focus for this period?" — read a one-line string
   - Ask: "How long is this period?" and show 3 options:
     - 1. One week (7 days)
     - 2. One month (30 days)
     - 3. Custom end date
   - If option 3, prompt for an end date in DD-MM-YYYY format, parse and validate it
   - Set `startDate` to today, calculate `endDate` from the choice
   - Generate the period ID as `YYYY-MM-DD_YYYY-MM-DD` from start and end dates
   - Enter a task-adding loop:
     - Ask for task name (empty line to finish)
     - Ask for category (e.g. learning / client / personal)
     - Ask for target minutes
     - Append to the tasks slice
   - Save the period using `savePeriod()`
   - Print a confirmation showing the period range and number of tasks added
4. Register the command in `root.go`

**If you get stuck:**
Share the full contents of `cmd/new.go`, the exact error or unexpected behavior, and the contents of the saved JSON file if it was created. If date parsing is failing, share the exact input string and the error from `time.Parse`.

**What success looks like:**
```
$ ./<toolname> new

What's the focus for this period?: Ship Cobra CLI + study Go errors
How long?
  1. One week (7 days)
  2. One month (30 days)
  3. Custom end date
> 1

Adding tasks (press Enter on name to finish):
Task name: Go fundamentals
Category: learning
Target minutes: 120

Task name: API integration
Category: client
Target minutes: 90

Task name:

Period created: May 26 → Jun 1 (7 days)
Focus: Ship Cobra CLI + study Go errors
2 tasks added.
```

**Document your learning:**
- Why does Go use `"2006-01-02"` as its date format layout instead of `YYYY-MM-DD` like most languages? Write what you actually understand about this after reading it.
- How does `time.AddDate()` work, and how is it different from just adding `7 * 24 * time.Hour`?
- How did you handle invalid date input from the user — what did your validation loop look like?
- What felt different about reading interactive input in Go vs Node.js?

---

## Task 4: Implement `log` — Record Time Spent on a Task

**What this step does:**
Adds the command to record time. The user runs `log "task name" 45` and that task's logged minutes are updated in the current period's JSON file.

**Prerequisites:**
- Task 3 complete — at least one period exists with tasks in it

**What to learn:**
- How to access positional arguments in a Cobra command (`args []string`)
- How to convert a string to an integer with `strconv.Atoi`
- How to find and update a struct inside a slice in Go — specifically the pointer vs value semantics issue (this is the most common Go gotcha at this stage, read about it carefully)
- How to overwrite an existing file with updated JSON

**What to execute:**
1. Create `cmd/log.go`
2. Define a Cobra command named `log` that takes exactly 2 arguments: task name and minutes
3. In the `Run` function:
   - Load the current period with `loadLatestPeriod()`
   - Parse the minutes argument as an integer
   - Find the task in the period's task slice by name (case-sensitive)
   - Add the minutes to that task's `LoggedMinutes`
   - Save the updated period back to disk with `savePeriod()`
   - Print: `Logged 45 min to "Go fundamentals"`
4. Register the command in `root.go`

**If you get stuck:**
Share the full contents of `cmd/log.go`, the exact error, and the current contents of the period JSON file. If the file updates but numbers are wrong, describe what you expected vs what you see. If the update doesn't persist, you've likely hit the pointer vs value issue — describe what you tried.

**What success looks like:**
```
$ ./<toolname> log "Go fundamentals" 45
Logged 45 min to "Go fundamentals"

$ ./<toolname> log "Go fundamentals" 30
Logged 30 min to "Go fundamentals"
```

The JSON file should now show `"loggedMinutes": 75` for that task.

**Document your learning:**
- What is the pointer vs value semantics problem when updating a struct inside a slice, and exactly how did you solve it? Write this out clearly — it will come up again in Go.
- How does `strconv.Atoi` handle errors compared to `parseInt` in JavaScript?
- What does the load → modify → save cycle look like in your code? Describe it step by step in plain English.

---

## Task 5: Implement `status` — Show the Current Period at a Glance

**What this step does:**
Adds the `status` command — the most-used command in the whole tool. It shows the period header with days remaining, tasks grouped by category, per-task progress bars, and an overall summary line at the bottom.

**Prerequisites:**
- Tasks 3 and 4 complete — a period exists with some logged time in it

**What to learn:**
- How to iterate over a slice with `range` in Go
- How to group items by a string field (category) — Go doesn't have a built-in groupBy, so think about using a `map[string][]Task`
- How to format aligned columnar output with `fmt.Printf` and width specifiers
- How to build a simple ASCII progress bar with `strings.Repeat`
- How to calculate percentage safely (guard against divide-by-zero)
- How to work with `time.Now()` and `time.Parse` to calculate days remaining

**What to execute:**
1. Create `cmd/status.go`
2. Define a Cobra command named `status`
3. In the `Run` function:
   - Load the current period
   - Parse start and end dates, calculate days remaining from today
   - Print the period header:
     ```
     ── May 26 → Jun 1  "Ship Cobra CLI + study Go errors"  (4 days left) ──
     ```
   - Group tasks by category using a map
   - For each category, print the category name, then each task underneath:
     ```
      learning
       Go fundamentals   75/120 min   [██████░░░░]   45 min left
       Cobra CLI         60/60  min   [██████████]   DONE
     ```
   - Progress bar is 10 chars wide, filled proportional to logged/target
   - Show `DONE` if logged >= target
   - Print a summary line at the bottom:
     ```
     2/3 tasks done  |  135/210 min logged  |  4 days left
     ```
4. Register the command in `root.go`

**If you get stuck:**
Share `cmd/status.go`, the contents of the current period JSON, and the actual terminal output vs what you expected. If grouping by category is wrong, paste what your map contains.

**What success looks like:**
```
$ ./<toolname> status

── May 26 → Jun 1  "Ship Cobra CLI + study Go errors"  (4 days left) ──

 learning
  Go fundamentals   75/120 min   [██████░░░░]   45 min left
  Cobra CLI         60/60  min   [██████████]   DONE

 client
  API integration   30/90 min    [███░░░░░░░]   60 min left

2/3 tasks done  |  165/270 min logged  |  4 days left
```

**Document your learning:**
- How did you implement grouping by category in Go — what does the map structure look like?
- How does `fmt.Printf` column alignment work? What format verbs did you use?
- How did you calculate days remaining and what `time` package functions did you use?
- What was the hardest part of this command to get looking right, and how did you fix it?

---

## Task 6: Implement `add` — Add a Task to the Current Period

**What this step does:**
Lets the user add a task to an already-running period without recreating it. Useful for when you pick up a new piece of work mid-week. Simple command, but important for making the tool feel flexible.

**Prerequisites:**
- Tasks 3–5 complete

**What to learn:**
- How to append to a slice in Go
- How Cobra handles commands that can work both interactively and with arguments
- Reinforces the load → modify → save pattern from Task 4

**What to execute:**
1. Create `cmd/add.go`
2. Define a Cobra command named `add`
3. In the `Run` function:
   - Load the current period
   - Prompt the user for task name, category, and target minutes (same prompts as in `new`)
   - Append the new task to the period's task slice
   - Save with `savePeriod()`
   - Print: `Added "New task" to current period`
4. Register the command in `root.go`

**If you get stuck:**
Share `cmd/add.go` and the period JSON before and after running the command. If the task isn't persisting, you've likely hit the same pointer/value issue from Task 4 — re-read your notes from that task.

**What success looks like:**
```
$ ./<toolname> add
Task name: Read Go testing docs
Category: learning
Target minutes: 45
Added "Read Go testing docs" to current period.

$ ./<toolname> status
(new task appears in the learning group with 0 min logged)
```

**Document your learning:**
- How does appending to a slice work in Go — what does `append()` actually return and why do you have to reassign it?
- Did reusing the load → modify → save pattern feel easier this time compared to Task 4? What's more comfortable now?
- What would break if two people ran `add` at the same time on the same file? (You don't need to fix this — just think about it and write down what you'd do.)

---

## Task 7: Implement `done` — Close the Current Period and Start Fresh

**What this step does:**
Adds the `done` command to close the current period. It shows a final summary, archives the period (it stays in the folder as a record), and asks if you want to roll any incomplete tasks into a new period or start completely fresh.

**Prerequisites:**
- Tasks 3–6 complete and working

**What to learn:**
- How to list and sort files in a directory with `os.ReadDir`
- How to take user confirmation input (y/n prompt) in Go
- How to copy or reconstruct a slice with modified fields (resetting LoggedMinutes to 0)
- How to chain into `new` period creation after closing — either by calling the save logic directly or prompting inline

**What to execute:**
1. Create `cmd/done.go`
2. Define a Cobra command named `done`
3. In the `Run` function:
   - Load the current period
   - Print a final summary — same format as `status` but with a "Period complete" header
   - Show how many tasks were fully done vs incomplete
   - Ask: "Roll incomplete tasks into a new period? (y/n)"
   - If yes: collect the incomplete tasks, then walk through the same `new` period flow (focus, duration) and pre-populate those tasks with their original targets and `loggedMinutes` reset to 0
   - If no: just confirm the period is archived and exit
   - Print: `Period archived. See you next week.`
4. Register the command in `root.go`

**If you get stuck:**
Share `cmd/done.go`, the period JSON, and the exact point in the flow where it breaks. If the roll-forward isn't working, paste both the old and new JSON files.

**What success looks like:**
```
$ ./<toolname> done

── Period Complete: May 26 → Jun 1 ──
 2/3 tasks done  |  165/270 min logged

Incomplete tasks:
  API integration  (30/90 min)

Roll incomplete tasks into a new period? (y/n): y

What's the focus for the new period?: Continue client API + Go testing
How long?
  1. One week (7 days)
  2. One month (30 days)
  3. Custom end date
> 1

New period created: Jun 2 → Jun 8
1 task rolled over, 0 min logged.
Period archived. See you next week.
```

**Document your learning:**
- How did you handle the roll-forward logic — did you share code with `new.go` or duplicate it? What are the tradeoffs?
- How does `os.ReadDir` return files and how did you sort them to find the current period?
- What did implementing `done` teach you about how the commands relate to each other structurally?

---

## Task 8: Add Input Validation and Error Handling Across All Commands

**What this step does:**
Makes the tool safe to use by real people. Adds clear, helpful error messages for every bad input scenario so the tool never panics, silently fails, or does something unexpected.

**Prerequisites:**
- All commands from Tasks 3–7 working in the happy path

**What to learn:**
- How Go handles errors as return values — the `error` interface pattern
- The difference between writing to `os.Stdout` vs `os.Stderr` and why it matters for CLI tools
- How to exit with a non-zero status code using `os.Exit(1)`
- How `cobra.ExactArgs(n)` and `cobra.MinimumNArgs(n)` enforce argument counts automatically
- How `os.IsNotExist(err)` detects a missing file specifically vs a generic error
- Go's philosophy: no panics in user-facing code, always return or print a meaningful error

**What to execute:**
Go through each command and add these specific guards:

`new`:
- If a period is already active (a JSON file exists and its end date hasn't passed), warn the user and ask if they want to create a new one anyway
- If custom date input is unparseable, re-prompt instead of crashing

`log`:
- Enforce exactly 2 arguments via Cobra
- Reject zero or negative minutes with a clear message
- If the task name isn't found, print an error and list available task names
- If no period exists, tell the user to run `new` first

`add`:
- If no period exists, tell the user to run `new` first
- Reject empty task name input

`status`:
- If no period exists, print a friendly message instead of crashing

`done`:
- If no period exists, print an error
- If the period's end date hasn't been reached, warn the user and confirm before closing early

**If you get stuck:**
Describe the specific scenario you're handling, share the relevant file, and paste the actual output including any panic stack trace.

**What success looks like:**
```
$ ./<toolname> log "nonexistent" 30
Error: task "nonexistent" not found.
Available tasks: Go fundamentals, API integration

$ ./<toolname> log "Go fundamentals" -10
Error: minutes must be a positive number.

$ ./<toolname> status
Error: no active period. Run "new" to create one.

$ ./<toolname> log
Error: accepts 2 arg(s), received 0
```
No command panics. All errors print to stderr and exit with code 1.

**Document your learning:**
- How does Go's `if err != nil` pattern feel compared to try/catch in JavaScript after using it across multiple commands?
- What is the difference between `os.Stderr` and `os.Stdout` and when did it actually matter?
- Which error case was hardest to get right and what did solving it teach you?
- Write down one thing about Go error handling you'd want to remember six months from now.

---

## Task 9: Write README with Install Instructions, Usage, and a Full Demo

**What this step does:**
Creates the public face of the project — a README that lets any developer understand what the tool does, install it in under 5 minutes, and see a realistic example of it in use. This is what makes it a real open source project.

**Prerequisites:**
- All commands working and validated (Tasks 1–8 complete)
- The binary builds cleanly with `go build`

**What to learn:**
- How `go install` works and how to make a Go CLI globally installable
- What makes a good open source CLI README — what questions a stranger would ask
- How to write a usage walkthrough that shows the tool as a coherent workflow, not just isolated commands
- Markdown: fenced code blocks, headers, inline code, badges (optional)

**What to execute:**
Write a `README.md` in the project root with these sections:

1. **Name, one-line description, and a brief "what problem does this solve" paragraph** — 3–5 sentences, no bullet lists. Write it for someone who has never heard of it.

2. **Install**
   - Prerequisites: Go 1.21+
   - Clone and build: `git clone` + `go build`
   - Global install: `go install` + adding `$GOPATH/bin` to PATH
   - Verify: `<toolname> --help`

3. **Command reference** — one short paragraph per command explaining what it does and when you'd use it:
   - `new` — create a period, choose duration, add tasks
   - `log` — record time on a task
   - `add` — add a task mid-period
   - `status` — see the full picture
   - `done` — close the period, optionally roll tasks forward

4. **Full demo walkthrough** — a single fenced code block showing a realistic session from `new` through `done`. Use real output from your actual binary.

5. **Data storage** — where files live, what the JSON looks like, how to back it up or move it

6. **Why CLI / design philosophy** — 2–3 sentences on why this is a CLI tool and not an app. Be honest and direct.

7. **Known limitations** — at least 3 honest notes (e.g. single-user only, no time-of-day tracking, week numbering is date-based not calendar-week-based)

**If you get stuck:**
Run each command, capture the real output, and use that directly. The best README demos come from actual usage, not from memory.

**What success looks like:**
A stranger who knows Go can read this README, install the tool, and run their first `new` + `log` + `status` cycle in under 5 minutes with no questions asked. The demo shows a complete, realistic workflow from start to finish.

**Document your learning:**
This is the final entry — use it as a full project retrospective:
- What is the one Go concept that clicked most clearly by the end of this project?
- What still feels shaky or worth revisiting?
- How does building a CLI in Go compare to Node.js — what did Go make easier, what was harder?
- What would you do differently if you started over?
- Is this a tool you'll actually use? What would need to change for that to be true?
- What's the next Go project or concept you want to tackle?

Write this one longer than the others. It's the most useful thing you'll have when you look back at this six months from now.
