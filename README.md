# Cyber-Sentinal

1. Text Scanner Tab 🔍
Input: Paste any email text into the text box.
Analysis: The system scans for phishing indicators:
Urgency keywords (urgent, verify, suspended, bank, password, etc.)
Generic greetings (Dear Customer, Dear User)
Excessive punctuation (!!!)
Suspicious URLs (HTTP only, IP addresses, long URLs)
Scam requests (gift cards, wire transfer, bitcoin, crypto)
Phishing phrases (Click Here, Update Account, Login Now)
Output: Risk Score (0-100) and explanation of why it's suspicious/safe.
2. Image Scanner Tab 📸
Input: Upload a screenshot (PNG/JPG) of an email.
Technology: Uses Tesseract.js (OCR) to read text from the image.
Analysis: Applies the same detection logic as the text scanner.
Output: Same risk score and explanations.
3. Dashboard Tab 📊
Total Scanned: Number of emails analyzed.
Safe Messages: Emails with no threats detected.
Phishing Detected: Emails flagged as suspicious or high risk.
Avg Threat Score: Average risk score of all scanned emails.
Charts:
Bar chart showing Safe vs Phishing count.
Doughnut chart showing detection rate.
4. Data Storage
Uses LocalStorage to save stats in your browser.
Stats persist even if you close/reopen the page.
"Clear All Data" button resets everything.
5. Accuracy
Uses heuristic analysis (rule-based detection).
Estimated accuracy: ~85-90% based on common phishing patterns.
Best used as a helper tool, not a replacement for human judgment.
