# Job Card Maker & Calculator — Easy CV BD

Same-to-same rebuild of https://easycvbd.com/tools/job_card.php

Free, simple web tool to keep daily duty / overtime records like a digital khata.

## What it does — same as the original
- **Daily entry:** Date, Shift (Day / Night / Offday / Night Off / CL / PL / SL), Time In, Time Out, Holiday checkbox, Additional Duty checkbox, Save Entry button
- **Profile / setup:** OT Rate per hour (default ৳67.50), Day General Duty, Night General Duty (5h), Lunch Minus (1h 20m), Day / Night / Holiday Allowance
- **Calculation:** Day shift = gross − lunch minus, first part General Duty, rest OT. Night shift = first 5h General, rest OT + night allowance. Holiday / Additional Duty = whole time OT + holiday allowance. Pay = OT hours × OT Rate + Allowance
- **Monthly summary:** Total Hr, Gen Duty, Over Time, OT Days, Holy Days, Nights, Offday, Night Off, CL / PL / SL, Total Leave, Earn Total
- **Table:** Date | Shift | In/Out | Gen Hr | OT Hr | Allow | Pay | Act. (Edit/Del), Clear Month, Excel download (CSV), PDF / Print
- Demo rows from the original page are preloaded: 01-12 Gen 07:00–18:30, Gen 8h10m, OT 2h, Allow 20, Pay ৳155; 02-12 Ngt 19:45–07:15, Gen 5h, OT 6h30m, Allow 182, Pay ৳621; Earn Total ৳776.

## How to use
1. Open `index.html` in a browser, or visit the GitHub Pages site for this repo.
2. Set your OT Rate and allowances in Profile, then add a daily entry with Time In / Time Out.
3. Click **Save Entry (লাইভ হিসাব করুন)** — the monthly table and summary update live.

## Live site
Easy CV BD: https://easycvbd.com/

Made by Easy CV BD — https://github.com/easycvbd
