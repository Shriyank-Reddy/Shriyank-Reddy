## Shriyank Reddy

Computer Science student at **Arizona State University**, working where AI meets cybersecurity: how LLM-based systems get attacked, and how to detect and measure those attacks.

**Looking for Summer 2027 internships** in AI security, security engineering or ML engineering.
Contact: ssingir9@asu.edu

### Projects: an AI-security toolkit

Each project takes one way an AI system can be manipulated, builds a working detector or defense for it, and reports results on a held-out test set that was never used for tuning, including where it fails.

| Project | Attack surface | What it does |
|---|---|---|
| [**ToolGuard**](https://github.com/Shriyank-Reddy/ToolGuard) | Agent tools (MCP) | Static scanner for poisoned tool descriptions, hidden instructions, over-permissions and silent "rug-pull" changes. CLI, SARIF for GitHub code scanning, GitHub Action, pre-commit hook. |
| [**PoisonWell**](https://github.com/Shriyank-Reddy/PoisonWell) | RAG knowledge bases | Attack + defense lab: plants malicious documents in an assistant's knowledge base and measures attack success with and without a layered defense. |
| [**HiddenInk**](https://github.com/Shriyank-Reddy/HiddenInk) | Documents read by AI screeners | Finds hidden prompt injections in PDF/DOCX resumes (white text, tiny fonts, off-page text, hidden layers) and scores the risk. |
| [**AgentBlackBox**](https://github.com/Shriyank-Reddy/AgentBlackBox) | Agent actions at runtime | Tamper-evident flight recorder and policy firewall for agents: hash-chained logs, taint tracking, canary tokens, a measured attack benchmark. |
| [**Netrix**](https://github.com/Shriyank-Reddy/Netrix) | Personal data at rest | Offline scanner that maps Indian personal data (Aadhaar, PAN, UPI and more) across files and databases, with masked output and SARIF reports. |

All five are Python, tested in GitHub Actions CI, use synthetic data only, and document their limitations in the README.

**Tools I use:** Python, scikit-learn, pytest, GitHub Actions, Streamlit, React/TypeScript.
