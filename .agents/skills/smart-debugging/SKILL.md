# Smart debugging

Use for failing tests, notebooks, builds, apps, dependencies, and workflows.

1. Capture the exact error and command; redact secrets and private data.
2. Isolate the smallest failing unit and inspect its inputs.
3. Form one falsifiable hypothesis at a time.
4. Reproduce with a focused offline fixture where possible.
5. Apply the smallest fix, add a regression test, rerun the failing check.
6. Summarize root cause and remaining uncertainty.

Do not suppress errors or repeat known-successful commands.