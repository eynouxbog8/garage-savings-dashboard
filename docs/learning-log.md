# Learning log

## Session template
- What I did: I deleted the old repo and the raw Excel, created a new public repo with GitHub Desktop, and committed the synthetic dataset. Then I worked through the generator's logic
- Why: Mileage saving is requested miles minus mapped miles, times the rate. For other charges, saving is the request times frac. About one garage in ten is an inflator, padding miles by around thirty-eight percent instead of eighteen
- What confused me: Mainly the dice roll versus frac. The dice roll only picks a branch, below 0.8 means frac is 1.0 and the charge is fully declined, otherwise frac is a fresh number between 0.3 and 0.7. You also briefly read the 0.3 to 0.7 range as 70, and mixed up whether frac of 1.0 meant nothing saved or everything saved. It's everything



- What I did: Deleted the old repo and the raw Excel. Created a new public repo with GitHub Desktop and committed the synthetic dataset. Loaded the four files into Power BI, fixed the headers on dim garage, and linked the tables in Model view, all many to one with single direction filtering.
- Why: The real data belonged to the AA, so I built a synthetic dataset I can publish and explain. Understanding every step means I can recreate it later.
- What I learned: Mileage saving is requested miles minus mapped miles, times the rate. For other charges, saving is the request times frac. About one garage in ten is an inflator who pads miles by around thirty-eight percent instead of eighteen. And the fact table sits on the many side because one garage has many claims.
- What confused me: I mixed up the dice roll with frac. The roll only decides the branch, below 0.8 means fully declined, and frac is a separate number. I also thought the 0.3 to 0.7 range applied to the roll.


2.1
What I did.
Why: A Date table lets the report group savings by month in the right order. I link on date_logged because a saving only exists once it is logged. Measures recalculate with whatever filter is applied, so the same figures work for any month, garage or charge type.
What I learned:
A column is calculated per row and stored. A measure is calculated on the fly from the current filters.
DIVIDE is safer than / because it doesn’t error on zero.
Measures can reuse other measures, which keeps the logic in one place.
What confused me:
The relationship said “one to many” instead of “many to one”. It’s the same relationship, and it only depends on which table I dragged from.
I first thought date_logged was chosen for prediction. The dashboard is descriptive. It shows what happened, not what will happen.


2.2
What I did: I built the Overview page: five KPI cards, savings by month, savings by charge type, a garage table of mileage inflation, and savings by decline reason, each with a title and a one-line insight. I created a Mileage Claims measure and used it to filter out garages with too few mileage claims. I removed the AA logo so the project stays neutral.
Why: Each chart answers one business question, and the insight line under it is the story. Filtering on mileage claims avoids small samples that look extreme by chance.
What I learned: Volume and value differ. Excessive mileage is the most common decline reason, with 514 claims, but not chargeable under the agreement saves the most, at about £16k. Two garages, 53 and 9, sit near 39 percent mileage inflation against a 20.6 percent average. Clicking a bar cross-filters the whole page.
What confused me: Fields landing in the wrong well, which gave me "count of charge type". The two percentage cards looking similar: 55.8 percent is the saving rate, 20.6 percent is mileage inflation. And garage 70 and 21 dropping out once the filter counted only mileage claims.

3.1
What I did: I added a piggy bank icon and tidied the Overview page. I took a screenshot, wrote the README with findings, the data model and DAX measures, and pushed it to GitHub. I fixed a broken image link caused by Paint saving the file as overview.png.png. I corrected the tools list to say the Python generator was AI-assisted, updated my CV, and added the project to LinkedIn. I also removed the Dispatch Operations Dashboard from my Projects section.

Why: A hiring manager reads the README and CV first, so both have to be accurate. I didn't write the Python, so I shouldn't claim it. The dispatch dashboard used confidential AA data that I can't show, so it doesn't belong in a personal projects list.

What I learned:

A README should state the problem, the findings and the design decisions, not only list the files.
File extensions can hide a double .png.png, and GitHub links need exact file names.
Be honest about which skills are mine, and about what AI helped with. I can still explain the logic.
Public projects shouldn't point to confidential or inaccessible work.

What confused me: Why the screenshot showed as a broken image on GitHub, and how to turn on file name extensions in File Explorer. I also wasn't sure at first whether I'd used Python in this project.

Still to do: the layout reflection (what I'd change with another hour), and the week's questions and job ad research.