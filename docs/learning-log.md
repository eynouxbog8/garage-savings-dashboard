# Learning log

## Session template
- What I did: I deleted the old repo and the raw Excel, created a new public repo with GitHub Desktop, and committed the synthetic dataset. Then I worked through the generator's logic
- Why: Mileage saving is requested miles minus mapped miles, times the rate. For other charges, saving is the request times frac. About one garage in ten is an inflator, padding miles by around thirty-eight percent instead of eighteen
- What confused me: Mainly the dice roll versus frac. The dice roll only picks a branch, below 0.8 means frac is 1.0 and the charge is fully declined, otherwise frac is a fresh number between 0.3 and 0.7. You also briefly read the 0.3 to 0.7 range as 70, and mixed up whether frac of 1.0 meant nothing saved or everything saved. It's everything



- What I did: Deleted the old repo and the raw Excel. Created a new public repo with GitHub Desktop and committed the synthetic dataset. Loaded the four files into Power BI, fixed the headers on dim garage, and linked the tables in Model view, all many to one with single direction filtering.
- Why: The real data belonged to the AA, so I built a synthetic dataset I can publish and explain. Understanding every step means I can recreate it later.
- What I learned: Mileage saving is requested miles minus mapped miles, times the rate. For other charges, saving is the request times frac. About one garage in ten is an inflator who pads miles by around thirty-eight percent instead of eighteen. And the fact table sits on the many side because one garage has many claims.
- What confused me: I mixed up the dice roll with frac. The roll only decides the branch, below 0.8 means fully declined, and frac is a separate number. I also thought the 0.3 to 0.7 range applied to the roll.


2.2
What I did: I built a Date table in DAX with CALENDAR, added Year, Month Number and Month Name columns, and sorted the month names by month number. I marked it as the date table and linked it to fact_claims on date_logged. Then I created five measures: Total Saved, Total Requested, Claims, Saving % and Avg Saving per Claim. My cards show £44.63k saved across 1,000 claims.

Why: A Date table lets the report group savings by month in the right order. I link on date_logged because a saving only exists once it is logged. Measures recalculate with whatever filter is applied, so the same figures work for any month, garage or charge type.

What I learned:

A column is calculated per row and stored. A measure is calculated on the fly from the current filters.
DIVIDE is safer than / because it doesn’t error on zero.
Measures can reuse other measures, which keeps the logic in one place.

What confused me:

The relationship said “one to many” instead of “many to one”. It’s the same relationship, and it only depends on which table I dragged from.
I first thought date_logged was chosen for prediction. The dashboard is descriptive. It shows what happened, not what will happen.
