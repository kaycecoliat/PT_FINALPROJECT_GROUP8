<h1 align="center">✨ TRACK ATTACK ✨</h1> <h3 align="center">FIVESTACK · DISK SCHEDULING SIMULATOR</h3> <p align="center"><b>A Python desktop simulator for Disk Scheduling: FCFS, SSTF and Elevator (SCAN).</b></p> <p align="center"><i>Set the head. Queue the requests. Find the shortest track.</i></p>

# Overview

An interactive **disk scheduling simulator** written in Python (tkinter). Enter the head's starting
position and a queue of cylinder requests, then see how **FCFS**, **SSTF** and **SCAN** serve them:
the service sequence, a step-by-step computation table, and a bar chart comparing total head movement.

## ⭐ Main Features
| Feature | Description |
|---------|-------------|
| **Three algorithms** | FCFS, SSTF and Elevator (SCAN, with a Left/Right starting direction) |
| **Seek Path bar graph** | One bar per stop in service order; bar height is the cylinder number, with the step number and distance moved under each bar |
| **Step-by-Step table** | Every head movement (from → to) and its distance |
| **Comparison chart** | Compares the total head movement of all three algorithms and marks the lowest |
| **Algorithm Info tab** | Definition, how it works, advantages and disadvantages of the selected algorithm |
| **Accounts** | Create an account and log in; passwords are stored hashed, never as plain text |
| **Input tools** | Random request queue generator, input checking with clear error messages, one-click reset |

## 📚 Algorithms Covered

| Algorithm | How it works | Advantages | Disadvantages |
|-----------|--------------|------------|---------------|
| **FCFS** (First Come, First Served) | Serves requests one by one in the order they arrived | Easy to understand and implement; fair to incoming requests | Can cause long head movement; ignores nearby requests |
| **SSTF** (Shortest Seek Time First) | Always serves the pending request closest to the current head position | Usually less head movement than FCFS; prioritizes nearby requests | Far-away requests may starve; not served in arrival order |
| **Elevator (SCAN)** | Moves in one direction serving requests until the disk edge, then reverses and serves the rest | More predictable waiting times; less back-and-forth movement | May travel to the edge even when nothing is there; requests just behind the head wait longer |

## Requirements

- Python 3.8 or newer
- tkinter (included with Python on Windows and macOS; on Ubuntu/Debian run `sudo apt install python3-tk`)

No other packages are needed.

## Run

```bash
git clone <your-repository-url>
cd PT_FINALPROJECT_GROUP8
python src/frontend.py
```

On Windows you can also use `py src/frontend.py`.

## Run the tests

```bash
python -m unittest discover -s tests -t . -v
python -m tests.generate_test_report      # rewrites docs/TEST_REPORT.md
```

## Repository layout

```
PT_FINALPROJECT_GROUP8/
├── README.md
├── .gitignore               
├── requirements.txt            
├── Mago/
│   ├── assets/               
│       ├── login_bg.jpg             # backgroud image
│       ├── title_font.otf           # title font
├──src/ 
    ├── backend.py                   # input validation + FCFS, SSFT, SCAN
    ├── frontend.py                  # tkinter user interface
├── tests/
│   ├── __init__.py          
│   ├── cases.py                     # test cases with expected results
│   ├── test_fcfs.py
│   ├── test_sstf.py
│   ├── test_scan.py
│   ├── test_validation.py
│   ├── generate_test_report.py      # write docs/TEST_REPORT.md
├── docs/
    ├── USER_GUIDE.md                # how to run, inputs, reading the output
    ├── TEST_REPORT.md               # automated tests; expected vs actual
    ├── MANUAL_TEST.md               # GUI test cases 
```

## Documentation

- [USER_GUIDE.md](docs/USER_GUIDE.md)
- [TEST_REPORT.md](docs/TEST_REPORT.md) and [MANUAL_TESTS.md](docs/MANUAL_TESTS.md)

<table>
  <tr>
    <td align="center" width="190">
      <img src="docs/team/kayce.png" alt="Kayce" width="140"><br>
      <b>Kayce</b><br>
      <a href="https://github.com/USERNAME">GitHub Profile</a><br>
      Project Leader &amp; Integration
    </td>
    <td align="center" width="190">
      <img src="docs/team/anne-jeline.png" alt="Anne Jeline" width="140"><br>
      <b>Anne Jeline</b><br>
      <a href="https://github.com/USERNAME">GitHub Profile</a><br>
      Backend: Algorithms
    </td>
    <td align="center" width="190">
      <img src="docs/team/princess-nicole.png" alt="Princess Nicole" width="140"><br>
      <b>Princess Nicole</b><br>
      <a href="https://github.com/USERNAME">GitHub Profile</a><br>
      Backend: Input &amp; Accounts
    </td>
    <td align="center" width="190">
      <img src="docs/team/kenneth.png" alt="Kenneth" width="140"><br>
      <b>Kenneth</b><br>
      <a href="https://github.com/USERNAME">GitHub Profile</a><br>
      Frontend: Login Screen &amp; Look
    </td>
    <td align="center" width="190">
      <img src="docs/team/james-bryan.png" alt="James Bryan" width="140"><br>
      <b>James Bryan</b><br>
      <a href="https://github.com/USERNAME">GitHub Profile</a><br>
      Frontend: Simulator Screen
    </td>
  </tr>
</table>

### Who commits what

Everyone commits to the same GitHub repository. To avoid conflicts, **each member owns
specific files**. Only edit your own files; if you need a change in someone else's file,
tell them in the group chat (or open an Issue).




## Team

| Role | Name | GitHub username |
|---|---|---|
| Project Manager / Fullstack Developer | Kayce Coliat | kayce-coliat |
| Backend 1 | Kenneth Aclan | knnthaclan-cloud |
| Backend 2 | Princess Nicole Mago | magoprincessnicole |
| Frontend 1 | James Bryan De Guzman | jamesbryandeguzman5-spec |
| Frontend 2 | Anne Jeline Dimaano | dimaanoannejeline |


<p align="center">Made with 💖 by <b>FIVESTACK</b></p>
