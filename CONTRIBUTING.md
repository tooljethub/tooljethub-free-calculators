# Contributing

Thanks for helping improve the free standalone calculators. Each calculator
here is one self-contained HTML file (ROAS, profit margin vs markup, EMI/loan,
ROI, and Zakat) that works offline with no sign-up, tracking, or upload.

## How to contribute

1. Open an issue first for a new calculator or a formula change, so the maths
   can be agreed before code is written.
2. Keep every calculator a single HTML file: no external libraries, fonts,
   trackers, or network calls. Numbers must never leave the browser.
3. Show the formula in plain words on the page and include a worked example
   whose inputs and results agree exactly with the calculator defaults.
4. Test your change by opening the file directly in a browser and checking
   the worked example by hand. State the values you tested in the pull request.
5. Keep text in English and professional. No fake claims, no invented rates
   or statistics, and never commit API keys or other secrets.

Daily-moving prices (for example gold and silver rates for Zakat) stay
user-entered; do not hard-code a price as if it were live.
