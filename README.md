# phish-lab
Educational demo site for an instructor-approved phishing simulation lab.

**What this contains**
- `index.html` — a safe, simulated phishing landing page. The page **does not** store real passwords; it only creates an anonymized token from the email and keeps it locally in the browser for demo purposes.

**How to publish on GitHub Pages**
1. Create a **new public repository** on GitHub named `phish-lab`.
2. Upload the files from this folder (or push with `git`).
3. In the repository settings → Pages: choose **Deploy from a branch**, select `main` and `/ (root)` and save.
4. Visit `https://<your-username>.github.io/phish-lab/` after a minute to see the site.

**Important safety rules**
- Keep a record of your instructor's approval.
- Only send test emails to authorized students.
- Do NOT collect real credentials. If you must record inputs for grading, document that only anonymized tokens/hashes are stored and show how they are protected.
