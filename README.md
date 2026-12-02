<div align="center">

<img src="icon.png" width="96" height="96" alt="VSCode Helper Icon" />

# 🛠️ VSCode Helper

### **Smart Multi-Language Diagnostics, Quick Fixes, Secret Detection & Bilingual Code Intelligence**

<p>
  <a href="https://github.com/anom-developer/vscode-helper/actions/workflows/ci.yml">
    <img src="https://github.com/anom-developer/vscode-helper/actions/workflows/ci.yml/badge.svg" alt="CI Status" />
  </a>
  <a href="package.json">
    <img src="https://img.shields.io/badge/version-0.3.0-00ff9d?style=for-the-badge" alt="Version 0.3.0" />
  </a>
  <a href="package.json">
    <img src="https://img.shields.io/badge/VS_Code-%5E1.85.0-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code ^1.85.0" />
  </a>
  <a href="package.json">
    <img src="https://img.shields.io/badge/TypeScript-5.3-3178c6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-a78bfa?style=for-the-badge" alt="MIT License" />
  </a>
</p>

<p>
  <a href="#-features"><b>✨ Features</b></a>
  &nbsp;·&nbsp;
  <a href="#-supported-languages--rules"><b>🌍 Languages & Rules</b></a>
  &nbsp;·&nbsp;
  <a href="#-commands--settings"><b>⚙️ Commands & Settings</b></a>
  &nbsp;·&nbsp;
  <a href="CONTRIBUTORS.md"><b>👥 Contributors</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/anom-developer/vscode-helper/issues"><b>🐛 Report Bug</b></a>
</p>

<br/>

<img src="media/demo.gif" alt="VSCode Helper Animated Demo" width="100%" />

</div>

---

## ✨ Features

- **⚡ Instant Multi-Language Linting** — Real-time & on-save diagnostics for **14 languages**: JavaScript, TypeScript, JSX/TSX, Python, Java, C, C++, Go, Rust, JSON, HTML, CSS, and Markdown.
- **🔧 One-Click Quick Fixes & Fix-on-Save** — String-and-comment-aware auto-fixes (`Ctrl+.` / `Cmd+.`) plus `VSCode Helper: Fix All Issues in File` and optional `vscodeHelper.fixOnSave`.
- **🔍 Workspace-Wide Scanner** — Analyze your entire repository in one command (`VSCode Helper: Analyze Entire Workspace`) and view every issue in the Problems panel.
- **🔒 Hardcoded Secret & Homoglyph Guard** — Catches leaked API keys/tokens (`sk-...`, `ghp_...`, `AKIA...`) and accidental Cyrillic homoglyphs (`а`, `с`, `е`, `о`, `р`, `х`) inside code identifiers with 1-click auto-replacement.
- **🌍 Full Bilingual Support (EN / RU)** — Auto-detects VS Code locale or switches manually between English and Russian for diagnostics, hover docs, status bar, and menus.
- **🎨 Visual Editor Highlights & Hover Docs** — Subtle severity-colored borders, overview ruler markers, rich Markdown hover explanations, and smart code snippets.

---

## 🌍 Supported Languages & Rules

| Language | Key Rules |
| :--- | :--- |
| **JS / TS / React** | `no-var`, `eqeqeq`, `no-debugger`, `no-console`, `no-eval`, `empty-catch`, `nan-compare`, `cyrillic-in-code` |
| **Python** | `py-bare-except`, `py-mutable-default`, `py-none-compare`, `cyrillic-in-code` |
| **Java / C / C++** | `java-string-compare`, `c-unsafe-gets`, `cpp-null`, `cpp-goto`, `cyrillic-in-code` |
| **Go / Rust** | `go-builtin-println`, `go-panic`, `rust-unwrap`, `rust-println`, `rust-unsafe`, `cyrillic-in-code` |
| **CSS** | `css-important` (`!important` maintainability hint) |
| **All Languages** | `hardcoded-secret`, `trailing-whitespace`, `long-line`, `TODO`/`FIXME`/`НАДО`/`ИСПРАВИТЬ` markers |

---

## ⚙️ Commands & Settings

### Commands (`Ctrl+Shift+P` / `Cmd+Shift+P`)

| Command | Description |
| :--- | :--- |
| `VSCode Helper: Analyze Current File` | Run diagnostics on the active editor |
| `VSCode Helper: Analyze Entire Workspace` | Scan up to 100 workspace files (excluding `node_modules`, `.git`, `dist`, `out`) |
| `VSCode Helper: Fix All Issues in File` | Apply all safe auto-fixes in the active file |
| `VSCode Helper: Show Suggestions List` | Open QuickPick navigator to jump to any issue |
| `VSCode Helper: Show File Analysis Summary` | View severity breakdown and fixable count |
| `VSCode Helper: Toggle Enable/Disable` | Quickly enable or disable the extension |
| `VSCode Helper: Clear Diagnostics & Highlights` | Clear all diagnostics and editor decorations |

### Key Settings

| Setting | Default | Description |
| :--- | :--- | :--- |
| `vscodeHelper.enable` | `true` | Enable or disable VSCode Helper |
| `vscodeHelper.language` | `"auto"` | Output language (`auto`, `ru`, `en`) |
| `vscodeHelper.analyzeOnSave` | `true` | Analyze file automatically on save |
| `vscodeHelper.fixOnSave` | `false` | Auto-fix safe issues when saving |
| `vscodeHelper.analyzeOnType` | `false` | Live analysis while typing (300ms debounce) |
| `vscodeHelper.severity` | `"hint"` | Minimum severity (`error`, `warning`, `information`, `hint`) |
| `vscodeHelper.maxLineLength` | `120` | Threshold for `long-line` hints |
| `vscodeHelper.disabledRules` | `[]` | Array of rule IDs to disable globally |

---

## 🛠️ Development & Testing

```bash
npm install
npm run compile   # Compile TypeScript -> out/
npm run lint      # Run ESLint
npm test          # Run unit test suite
npm run package   # Build .vsix package
```

---

## 🤝 Contributing & Contributors

- Meet the contributors in [`CONTRIBUTORS.md`](CONTRIBUTORS.md).
- See [`CHANGELOG.md`](CHANGELOG.md) for release history.

<div align="center">

Made with ❤️ by **[anom-developer](https://github.com/anom-developer)** and **[contributors](CONTRIBUTORS.md)**  
Released under the [MIT License](LICENSE)

</div>
