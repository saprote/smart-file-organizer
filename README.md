# AI Context Compressor 🧠⚡

An open-source developer utility designed to optimize codebase context before feeding it into Large Language Models (LLMs) like Claude. It strips redundant whitespace, comments, and boilerplate code while preserving structural logic—reducing token consumption by up to 45%.

## Why This Exists
When working with AI coding assistants, hitting context limits or wasting tokens on unnecessary formatting slows down development. `ai-context-compressor` packs your project files into a clean, token-efficient prompt payload.

## Key Features
- **Smart Token Reduction:** Removes comments, empty lines, and excess indentation without breaking syntax.
- **Multi-Language Support:** Works out-of-the-box with Python, JavaScript, TypeScript, C++, and HTML/CSS.
- **Directory Bundler:** Scans an entire project folder and outputs a single, LLM-ready context file (`context_payload.txt`).
- **Token Estimator:** Calculates approximate token savings before and after compression.

## Quick Start
```bash
git clone [https://github.com/YOUR_USERNAME/ai-context-compressor.git](https://github.com/YOUR_USERNAME/ai-context-compressor.git)
cd ai-context-compressor
python compressor.py ./your-project-folder
