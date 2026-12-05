# 🌱 Contributing to Linux Basics

Thank you for helping improve a practical learning resource. Changes should make the material technically correct, easier to follow, and reproducible by a beginner.

## 🚀 Useful contributions

- Correct an inaccurate command or explanation.
- Document a distribution or version difference.
- Improve a sample input, expected result, or exercise solution.
- Repair navigation or make terminology consistent.
- Add a focused beginner topic that fits the existing chapter structure.

Discuss a large restructuring before rewriting multiple chapters. Keep a correction focused so reviewers can understand both the problem and the result.

## 🙌 Writing conventions

Use clear English and explain technical terms on first use. Prefer a command's purpose followed by an example and a short interpretation of its result. A table of commands can support a lesson but should not replace the explanation.

Every lesson should include:

1. Objectives and prerequisites.
2. The relevant concepts and sample-data setup.
3. Explained command examples in fenced code blocks.
4. Expected output or a description of variable output.
5. Common mistakes and corrections.
6. Exercises with a sample solution inside `<details>`.
7. Primary-source references.
8. Relative navigation to the chapter index and surrounding material.

Use `bash` for commands, `text` for output/configuration, and an appropriate language for other code. Omit shell prompt symbols. Use blank lines around headings, lists, tables, and code fences. Keep filenames lowercase and hyphenated, while retaining the standard `README.md` filename for indexes.

## 💡 Example design

Use self-contained, fictional sample data in a clearly identified practice directory. Prefer ordinary-user examples. State when a repeated command replaces a sample file. Quote paths and variables, and explain the meaning of options.

For administrator operations, explain the prerequisite, starting state, intended effect, verification, and appropriate cleanup or rollback. Do not assume the presence of a package, service unit, account, network interface, cron daemon, or sudo policy. Use an explicitly labeled disposable-VM exercise when a change affects the system.

Avoid examples that download and execute unreviewed scripts, broadly disable protections, overwrite unknown credentials, or recursively change permissions without a narrow reason. Use documentation addresses for fictional network targets and explain that they must be replaced with an authorized lab host.

## 🛠️ Technical verification

Verify the exact commands you change in a suitable Linux lab. Record your distribution, tool version, and any prerequisites in the pull request when they affect the result.

- Use `bash -n script.sh` for the syntax of an actual Bash script.
- Run scripts with normal inputs, missing inputs, and paths containing spaces where relevant.
- Check content and exit statuses, including expected negative results.
- Confirm relative links resolve from the file that contains them.
- Preview tables, fenced code blocks, and collapsible solutions on GitHub.
- Check the installed manual and an upstream or distribution reference for version-sensitive behavior.

Syntax checking does not prove that an example produces the right result. A package installation, account change, or SSH workflow also needs the correct environment; record untested assumptions clearly.

## 🤝 Contribution workflow

1. Fork or clone the repository using its actual GitHub URL.
2. Create a focused branch, for example `docs/explain-directory-permissions`.
3. Make the change and verify it in a lab.
4. Update the chapter index or quick reference if navigation or command coverage changes.
5. Open a pull request describing the issue, the revised behavior, and the validation performed.

Suggested pull request structure:

```text
Problem
What is inaccurate, unclear, or missing?

Change
What does the proposed revision teach or correct?

Validation
Which commands or links were checked, and in what environment?

References
Which official sources support version-specific behavior?
```

[Repository home](README.md)
