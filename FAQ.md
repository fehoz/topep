# topep FAQ

Frequently asked questions about topep, the Python helper for slow query on log files, with short direct answers.

**Does topep modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one line at a time where the format allows, so memory stays roughly flat.

**Why only slow query?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

