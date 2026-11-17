# Learning log

## Session template
- What I did: I deleted the old repo and the raw Excel, created a new public repo with GitHub Desktop, and committed the synthetic dataset. Then I worked through the generator's logic
- Why: Mileage saving is requested miles minus mapped miles, times the rate. For other charges, saving is the request times frac. About one garage in ten is an inflator, padding miles by around thirty-eight percent instead of eighteen
- What confused me: Mainly the dice roll versus frac. The dice roll only picks a branch, below 0.8 means frac is 1.0 and the charge is fully declined, otherwise frac is a fresh number between 0.3 and 0.7. You also briefly read the 0.3 to 0.7 range as 70, and mixed up whether frac of 1.0 meant nothing saved or everything saved. It's everything



- What I did: Deleted the old repo and the raw Excel. Created a new public repo with GitHub Desktop and committed the synthetic dataset. Loaded the four files into Power BI, fixed the headers on dim garage, and linked the tables in Model view, all many to one with single direction filtering.
- Why: The real data belonged to the AA, so I built a synthetic dataset I can publish and explain. Understanding every step means I can recreate it later.
- What I learned: Mileage saving is requested miles minus mapped miles, times the rate. For other charges, saving is the request times frac. About one garage in ten is an inflator who pads miles by around thirty-eight percent instead of eighteen. And the fact table sits on the many side because one garage has many claims.
- What confused me: I mixed up the dice roll with frac. The roll only decides the branch, below 0.8 means fully declined, and frac is a separate number. I also thought the 0.3 to 0.7 range applied to the roll.
