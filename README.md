# readme-agent

An intelligent Kiro CLI agent that auto-generates a comprehensive README.md by analyzing your codebase — no manual configuration needed.

---

## Purpose

Eliminate the manual effort of writing documentation. The agent inspects your project structure, extracts scripts, env vars, and API routes, and produces a clear, accurate README — no filler, no guessing.

---

## Solutions Offered

| Problem | Solution |
|---|---|
| Writing README from scratch | Auto-generates based on project files |
| Missing env var documentation | Extracts keys from `.env.example` automatically |
| Outdated scripts section | Reads directly from `package.json`, `Makefile`, etc. |
| No API route documentation | Detects and documents routes from source code |
| Generic boilerplate READMEs | Infers real features from code and dependencies |

---

## Benefits

- **Zero config** — infers everything from your project files
- **Accurate** — only documents what actually exists in the code
- **Multi-language support** — Node.js, Python, Go, Java, Rust, Ruby, and generic projects
- **Complete coverage** — installation, usage, env vars, scripts, routes, and license
- **Consistent output** — follows the same best-practice sequence every time

---

## How It Works

The agent runs 3 skills in sequence:

```
analyze_project → analyze_structure → generate_readme
```

| Skill | What it does |
|---|---|
| `analyze_project` | Detects language, framework, and dependencies in a single pass |
| `analyze_structure` | Finds entry points, scripts, env vars, and API routes |
| `generate_readme` | Writes the complete README.md |

---

## Installation

**1. Clone the repo**
```bash
git clone https://github.com/ramesherrorhunter/kiro-readme-agent.git
```

**2. Copy the agent into your project**
```bash
cp -r kiro-readme-agent/.kiro /path/to/your/project/
```

Or copy into the current directory:
```bash
cp -r kiro-readme-agent/.kiro .
```

That's it — the agent and all skills are now available in your project.

---

## SOP — Standard Operating Procedure

### Prerequisites
- Kiro CLI installed
- Project directory accessible

### Steps

**1. Navigate to your project**
```bash
cd /path/to/your/project
```

**2. Start Kiro CLI**
```bash
kiro-cli
```

**3. Select the agent**

Type `/agent` and from the dropdown select `readme-agent`

**4. Review generated file**
```
README.md    ← complete project documentation
```

### Expected Output Sections

| Section | Source |
|---|---|
| Title + description | Project name from config files |
| Features | Inferred from routes and dependencies |
| Tech stack | Detected language, framework, key deps |
| Installation | Standard clone + install steps |
| Environment variables | Keys from `.env.example` / `.env.sample` |
| Available scripts | `package.json`, `Makefile`, `pyproject.toml` |
| API routes | Detected from Express, Flask, FastAPI, etc. |
| License | Inferred from `LICENSE` file |

### Notes
- Sections with no detectable data are skipped automatically
- Re-run the agent after adding new routes, scripts, or env vars

## License

MIT
