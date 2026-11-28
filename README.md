# Online Voting System (C · Singly Linked Lists)

[![Language](https://img.shields.io/badge/Language-C-00599C?logo=c&logoColor=white)](https://en.cppreference.com/w/c)
[![Data Structure](https://img.shields.io/badge/Data%20Structure-Dynamic%20Linked%20Lists-2563EB)](#modules)

Menu-driven console **Voting Management System** written in C using dynamic linked lists for `Candidate` and `Voter` records, enforcing duplicate-vote validation and tallying live election results.

---

## Modules (`main.c`)

| Panel | Core Functions | Capabilities |
| :--- | :--- | :--- |
| **Candidate Management** | `candidateOptions`, `addCandidate`, `updateCandidate`, `deleteCandidate`, `displayCandidates` | Register candidates, edit profiles, remove entries, view ballot list |
| **Voter Management** | `voterOptions`, `addVoter`, `updateVoter` | Register eligible voters and update voter details |
| **Voting & Tallying** | `giveVote`, `displayResult` | Cast verified ballots per voter and summarize live candidate vote counts |

---

## Build & Run

```bash
git clone https://github.com/redoy1491/Online-Voting-System-Simple-Project-Data-Structure-Linked-List.git
cd Online-Voting-System-Simple-Project-Data-Structure-Linked-List

gcc main.c -o voting_system
./voting_system      # On Windows: voting_system.exe
```

---

## Author

**Ashraful Islam Redoy** — Medical AI Researcher & Final-Year CSE Student, Daffodil International University

- Portfolio: [redoy1491.vercel.app](https://redoy1491.vercel.app/)
- GitHub: [@redoy1491](https://github.com/redoy1491)
- LinkedIn: [linkedin.com/in/redoy1491](https://www.linkedin.com/in/redoy1491/)
