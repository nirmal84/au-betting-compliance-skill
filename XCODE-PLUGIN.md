# au-betting-compliance — Xcode Plugin Integration

This document shows how to wire the `au-betting-compliance` skill to your Xcode
workflow in three ways: as a Source Editor Extension, a pre-commit hook, and a
GitHub Actions CI gate. No external backend required — just the Anthropic API.

---

## Option 1: Xcode Source Editor Extension (Inline IDE Annotations)

### What it does
Adds a "Check Betting Compliance" menu item to Xcode's Editor menu. When invoked on
the current file, it sends the selected code (or entire file) to Claude with the skill's
system prompt and displays findings as an Xcode console report.

### Setup

```swift
// BettingComplianceCommand.swift — Xcode Source Editor Extension target

import XcodeKit

class BettingComplianceCommand: NSObject, XCSourceEditorCommand {
    
    func perform(with invocation: XCSourceEditorCommandInvocation,
                 completionHandler: @escaping (Error?) -> Void) {
        
        let code = invocation.buffer.completeBuffer
        let fileName = invocation.buffer.contentUTI ?? "unknown"
        
        Task {
            do {
                let findings = try await ComplianceClient.shared.analyse(
                    code: code,
                    fileName: fileName
                )
                // Print to Xcode console
                print("\n🎲 AU Betting Compliance Report\n" + findings)
                completionHandler(nil)
            } catch {
                completionHandler(error)
            }
        }
    }
}
```

```swift
// ComplianceClient.swift

import Foundation

struct ComplianceClient {
    static let shared = ComplianceClient()
    
    // Load the SKILL.md system prompt from bundle
    private var systemPrompt: String {
        guard let url = Bundle.main.url(forResource: "SKILL", withExtension: "md"),
              let content = try? String(contentsOf: url) else {
            fatalError("SKILL.md not found in extension bundle")
        }
        return content
    }
    
    func analyse(code: String, fileName: String) async throws -> String {
        
        let apiKey = ProcessInfo.processInfo.environment["ANTHROPIC_API_KEY"] ?? ""
        
        let body: [String: Any] = [
            "model": "claude-sonnet-4-6",
            "max_tokens": 2000,
            "system": systemPrompt,
            "messages": [[
                "role": "user",
                "content": """
                Please analyse this iOS code for Australian betting regulatory compliance.
                File: \(fileName)
                
                ```swift
                \(code)
                ```
                
                Check all 9 regulated surfaces. Output findings with severity, jurisdiction,
                regulation reference, fix required, and end with the state-by-state summary table.
                """
            ]]
        ]
        
        var request = URLRequest(url: URL(string: "https://api.anthropic.com/v1/messages")!)
        request.httpMethod = "POST"
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        request.setValue(apiKey, forHTTPHeaderField: "x-api-key")
        request.setValue("2023-06-01", forHTTPHeaderField: "anthropic-version")
        request.httpBody = try JSONSerialization.data(withJSONObject: body)
        
        let (data, _) = try await URLSession.shared.data(for: request)
        let response = try JSONDecoder().decode(AnthropicResponse.self, from: data)
        
        return response.content.first?.text ?? "No findings returned."
    }
}

struct AnthropicResponse: Decodable {
    struct ContentBlock: Decodable { let text: String }
    let content: [ContentBlock]
}
```

### Bundle the skill files
Add to your Xcode extension target:
- `SKILL.md` → Bundle Resource
- `references/regulations-by-state.md` → Bundle Resource
- `references/enforcement-precedents.md` → Bundle Resource

Update `ComplianceClient` to load reference files into context when needed:
```swift
// Load reference files on demand based on what surfaces are detected
private func loadReferenceIfNeeded(_ name: String) -> String {
    guard let url = Bundle.main.url(forResource: name, withExtension: "md"),
          let content = try? String(contentsOf: url) else { return "" }
    return content
}
```

---

## Option 2: Pre-Commit Git Hook (Zero-Xcode-Required)

Runs automatically before every `git commit`. No Xcode extension required.

### Install

```bash
# From your project root:
cp hooks/pre-commit .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit

# Set your API key:
export ANTHROPIC_API_KEY="your-key-here"
# (Add to ~/.zshrc or ~/.bashrc to persist)
```

### Hook script

```bash
#!/bin/bash
# .git/hooks/pre-commit

SKILL_PATH="$(git rev-parse --show-toplevel)/.claude-skills/au-betting-compliance-skill/SKILL.md"
CHANGED_FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -E '\.(swift|m|mm)$')

if [ -z "$CHANGED_FILES" ]; then
    exit 0
fi

echo ""
echo "🎲 Running Australian Betting Compliance check..."
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

SYSTEM_PROMPT=$(cat "$SKILL_PATH")
ERRORS=0

for FILE in $CHANGED_FILES; do
    CODE=$(git show ":$FILE" 2>/dev/null)
    if [ -z "$CODE" ]; then continue; fi
    
    RESPONSE=$(python3 - <<EOF
import json, urllib.request, os, sys

system_prompt = """$SYSTEM_PROMPT"""
code = """$CODE"""
file_name = "$FILE"

payload = {
    "model": "claude-sonnet-4-6",
    "max_tokens": 1500,
    "system": system_prompt,
    "messages": [{
        "role": "user",
        "content": f"Analyse this file for Australian betting compliance:\\nFile: {file_name}\\n\\n{code}\\n\\nFocus on ERROR-level findings only for speed. Output findings + state summary table."
    }]
}

req = urllib.request.Request(
    "https://api.anthropic.com/v1/messages",
    data=json.dumps(payload).encode(),
    headers={
        "Content-Type": "application/json",
        "x-api-key": os.environ.get("ANTHROPIC_API_KEY", ""),
        "anthropic-version": "2023-06-01"
    }
)

with urllib.request.urlopen(req) as resp:
    data = json.loads(resp.read())
    print(data["content"][0]["text"])
EOF
)
    
    echo ""
    echo "📁 $FILE"
    echo "$RESPONSE"
    
    if echo "$RESPONSE" | grep -q "🔴 ERROR"; then
        ERRORS=$((ERRORS + 1))
    fi
done

echo ""
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

if [ $ERRORS -gt 0 ]; then
    echo "❌ Commit blocked: $ERRORS file(s) have compliance ERRORs. Fix before committing."
    exit 1
else
    echo "✅ No compliance errors found. Commit proceeding."
    exit 0
fi
```

---

## Option 3: GitHub Actions CI Gate (PR Compliance Report)

Posts a structured compliance report as a PR comment. Blocks merge on errors.

```yaml
# .github/workflows/betting-compliance.yml
name: AU Betting Compliance

on:
  pull_request:
    branches: [main, release/*]
    paths:
      - '**/*.swift'
      - '**/*.m'
      - '**/*.mm'

jobs:
  compliance-check:
    name: Australian Betting Regulations
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Get changed Swift files
        id: changed
        run: |
          FILES=$(git diff --name-only origin/${{ github.base_ref }}...HEAD | grep -E '\.(swift|m|mm)$' | head -20)
          echo "files<<EOF" >> $GITHUB_OUTPUT
          echo "$FILES" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: Run compliance scan
        id: scan
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          python3 .github/scripts/compliance_scan.py \
            --skill .claude-skills/au-betting-compliance-skill/SKILL.md \
            --files "${{ steps.changed.outputs.files }}" \
            --output compliance-report.md

      - name: Post PR comment
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const report = fs.readFileSync('compliance-report.md', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: report
            });

      - name: Fail on errors
        run: |
          if grep -q "🔴 ERROR" compliance-report.md; then
            echo "Compliance errors found. See PR comment for details."
            exit 1
          fi
```

```python
# .github/scripts/compliance_scan.py

import anthropic, argparse, sys
from pathlib import Path

def scan(skill_path: str, files: str, output: str):
    skill_md = Path(skill_path).read_text()
    client = anthropic.Anthropic()
    
    all_findings = []
    error_count = 0
    
    for file_path in files.strip().split('\n'):
        if not file_path.strip():
            continue
        try:
            code = Path(file_path).read_text()
        except FileNotFoundError:
            continue
        
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=2000,
            system=skill_md,
            messages=[{
                "role": "user",
                "content": f"Analyse this file for Australian betting compliance:\nFile: {file_path}\n\n```swift\n{code}\n```\n\nOutput full findings with state-by-state summary table. Use the compliance report template format."
            }]
        )
        
        findings = response.content[0].text
        all_findings.append(f"\n### 📁 `{file_path}`\n\n{findings}")
        if "🔴 ERROR" in findings:
            error_count += 1
    
    status = "❌ BLOCKED" if error_count > 0 else "✅ CLEAR"
    report = f"""## 🎲 Australian Betting Compliance Report
**Status:** {status} | **Files with errors:** {error_count}

---
{''.join(all_findings)}

---
*au-betting-compliance skill | Claude Sonnet*"""
    
    Path(output).write_text(report)

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--skill", required=True)
    parser.add_argument("--files", required=True)
    parser.add_argument("--output", required=True)
    args = parser.parse_args()
    scan(args.skill, args.files, args.output)
```

---

## Directory Layout for Your Project

```
YourWageringApp/
├── .claude-skills/
│   └── au-betting-compliance-skill/
│       ├── SKILL.md                          ← core skill
│       ├── references/
│       │   ├── regulations-by-state.md
│       │   └── enforcement-precedents.md
│       └── scripts/
│           └── compliance-report-template.md
├── .git/hooks/
│   └── pre-commit                            ← Option 2 hook
├── .github/
│   ├── workflows/
│   │   └── betting-compliance.yml           ← Option 3 CI gate
│   └── scripts/
│       └── compliance_scan.py
└── BettingComplianceExtension/              ← Option 1 Xcode extension
    ├── BettingComplianceCommand.swift
    ├── ComplianceClient.swift
    └── SKILL.md (bundled resource copy)
```

---

## Cost Estimate

Using `claude-sonnet-4-6` at typical file sizes (~200 lines Swift):
- Per file scan: ~3,000 input tokens + ~1,500 output tokens ≈ **~$0.02 per file**
- Per PR with 10 changed files: **~$0.20**
- Pre-commit hook (single file): **~$0.02**
- Monthly for active team of 5 devs: **~$5–15/month**

---

## FAQ

**Q: Does the skill need internet access to check regulations?**
A: No. All regulatory knowledge is embedded in `SKILL.md` and the reference files.
   The skill reasons from its training and the bundled documents — no external calls
   to government websites.

**Q: How do I keep the skill up to date when regulations change?**
A: Update the relevant section in `references/regulations-by-state.md` or
   `references/enforcement-precedents.md`. The SKILL.md rarely needs updating
   unless a new regulated surface is added.

**Q: Can I use this for non-iOS code (React Native, Flutter, backend)?**
A: Yes — remove the Swift-specific framing from the user prompt. The regulatory
   logic applies to any code that implements wagering functionality.

**Q: What if the skill gives wrong advice?**
A: Always validate against primary sources (ACMA, VGCCC, AUSTRAC websites) before
   making legal decisions. The skill is a developer aid, not legal advice.
