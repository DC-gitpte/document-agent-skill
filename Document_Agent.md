# Document Agent

Run a full document review pipeline on a file. Executes three skills in sequence:

1. **Plain English Writing** — rewrite/review for plain English, Minto Pyramid structure, and MECE principles
2. **Spec Document Reviewer** — verify completeness, consistency, clarity, spec alignment, and flag YAGNI
3. **Adversarial Review** — stress-test the document as a devil's advocate and simulate stakeholder pushback

## Usage

```
/Document_Agent <path-to-document>
```

## Instructions

When this command is invoked:

1. **Identify the target document.** Use the argument provided. If no argument is given, ask the user for the file path.

2. **Step 1: Plain English Writing Review**
   - Read the document
   - Apply the `plain-english-writing` skill: rewrite or flag issues using plain English principles, Minto Pyramid structure (situation-complication-resolution, answer-first), and MECE groupings
   - Apply fixes directly to the document
   - Report a brief summary of changes made

3. **Step 2: Spec Document Review**
   - Review the document for:
     - **Completeness:** TODOs, placeholders, "TBD", incomplete sections
     - **Coverage:** Missing error handling, edge cases, integration points
     - **Consistency:** Internal contradictions, conflicting requirements
     - **Clarity:** Ambiguous requirements that could be misinterpreted
     - **YAGNI:** Unrequested features, over-engineering, scope creep
   - If issues are found, fix them in the document and re-review until clean
   - Report status: Approved or Issues Found (with details)

4. **Step 3: Adversarial Review**
   - Run `superpowers:adversarial-review` on the document
   - Present the adversarial review report to the user
   - Do NOT auto-fix adversarial review findings — surface them for user decision

5. **Final Summary**
   - Present a consolidated report:
     - Plain English changes made
     - Spec review status
     - Adversarial review findings
   - Ask the user if they want to address any of the adversarial review findings

## Notes

- Steps 1 and 2 make direct edits to the document
- Step 3 is advisory only — the user decides what to act on
- If the review loop in Step 2 exceeds 3 iterations, stop and surface remaining issues to the user
