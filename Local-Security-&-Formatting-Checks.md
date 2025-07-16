## 🧑‍💻 Local Security Checks 🛡️

## We have implemented Husky to run a pre-commit hook for Gitleaks, and a pre-push script to run Prettier, Gitleaks, and Semgrep prior to pushing.


### 1. Make sure dependencies are installed/up-to-date
   ```bash
   npm i
   ```

### 2. Install Husky
   ```bash
   npm run prepare
   ```

# Now all local checks will be run automatically when you push your code!

----

## To run these checks locally without committing or pushing:

### ✅ Prettier – Code Formatter 🧼

   ```bash
   npx prettier . --check    # Check for formatting issues
   npx prettier . --write    # Auto-format your files
   ```

This keeps the codebase clean and consistent.

---

### ✅ ESLint – Code Linting 🧹

   ```bash
   npx eslint .              # Identify code issues
   npx eslint . --fix        # Fix fixable ones
   ```

Run this before pushing to make sure your code follows project linting rules.

---

### ✅ Semgrep – Static Analysis ⌨

1. **Install Python & pip** (if you don’t already have them)  
  - **macOS (Homebrew)**  
     ```bash
     brew install python
     ```  
  - **Ubuntu / Debian**  
     ```bash
     sudo apt update && sudo apt install python3 python3-pip
     ```  
  - **Windows**  
     Download & install from [python.org](https://python.org), and be sure to check “Add Python to PATH.”

2. **Verify pip**  
   ```bash
   pip --version
   # e.g. pip 23.x.x from /usr/local/lib/python3.x/site-packages/pip (python 3.x)
   ```

3. **Install Semgrep**
   ```bash
   pip install semgrep
   ```

4. **Run the same scan we use in CI**
   ```bash
    semgrep scan \
   --config p/default \
   --config p/owasp-top-ten \
   --config ./security/semgrep \
   --exclude supabase/seed.sql \
   --metrics=off \
   --error
   ```

---

### ✅ Gitleaks – Secret Scanning 🕵️

To avoid committing sensitive info like API keys or tokens:

1. [Install Gitleaks](https://github.com/gitleaks/gitleaks#installation)
2. Run this in the project root:

    ```bash
    gitleaks detect --source . --redact --config .gitleaks.toml
    ```

This helps catch secrets before they hit GitHub.

---

### 🔒 Dependabot 🤖

Dependabot automatically scans for vulnerable dependencies and opens pull requests.

If you want to manually check for issues or outdated packages:

   ```bash
   npm audit
   npm outdated
   ```

---

### 🟡 CodeQL – Local Static Analysis (OPTIONAL)

Contributors only need to run CodeQL locally if you’re developing custom queries or debugging results. Here’s how:

1. **Install the CodeQL CLI**  
   - **Download** the appropriate CLI archive for your OS from https://github.com/github/codeql-cli-binaries/releases  
   - **Unpack** it somewhere on your PATH (e.g. `~/tools/codeql` or `C:\tools\codeql`)  
   - Verify with:  
     ```bash
     codeql version
     # Should print something like "CodeQL version: 2.x.x"
     ```

2. **Initialize a CodeQL database**  
   From the root of your repo, run:
   ```bash
   codeql database create codeql-db \
     --language=javascript \
     --command="npm install && npm run build"
   ```
`codeql-db` is the folder that will store the analysis database

The `--command` should be whatever builds your code (e.g. transpiles TS, bundles, etc.)

3. **Run the analysis**
Once the database is created, execute:

   ```bash
   codeql database analyze codeql-db \
     javascript-code-scanning.qls \
     --format=sarif-latest \
     --output=codeql-results.sarif
   javascript-code-scanning.qls is the built-in query pack for JS/TS
   ```
`codeql-results.sarif` is the output you can load into GitHub or VS Code

4. **View results**

  - GitHub: upload the SARIF file in a PR or Actions run

  - VS Code: install the [CodeQL extension](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-codeql) and open `codeql-results.sarif`


*Tip: If you only want to test a single query file, replace `javascript-code-scanning.qls` with the path to your .ql file.*