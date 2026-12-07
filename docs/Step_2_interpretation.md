# Step 2 Interpretation · Flying Drones (Team 28 · Client: Leonardo S.p.A.)

This document summarises the final `PROD` outputs of `notebooks/04_step2_competitive_landscape.ipynb` executed on Samuele's locked Step 0 family roster (`data/raw/00_family_roster.csv`: **71,197 DOCDB families** across `2004–2025`, comprising `61,967` core and `9,230` boundary-rescue families).
---

## Preparation:
* Setting up the environnement and extracting all information from the congif file and the core family_roster
* Querying the PATSTAT database and harmonizing the names of the companies

## Question 1: how concentrated is the field, and is it consolidating?

The flying-drone field is highly fragmented and is not consolidating: it has become less concentrated over time. Over 2020-2022 (complete years only), 21,355 harmonised applicants share the families, and the four largest hold only 5.4% of them (CR4), the eight largest 7.5% (CR8). The Herfindahl index is 0.0015, which corresponds to about 650 equal-sized applicants (1/HH). Using raw PATSTAT names instead gives a CR4 of 4.0%, so name harmonisation raises concentration slightly but does not change the picture.

The distribution is nevertheless very unequal within this large population (Gini 0.60, coefficient of variation 5.7): a small group of prolific applicants sits on top of a long tail of thousands of occasional filers.

Over time, concentration falls rather than rises. Between 2005-2007 and 2020-2022, CR4 dropped from 9.7% to 5.0% and 1/HH rose from 235 to 689, while the number of active applicants grew from 676 to 9,245 and the number of families from 391 to over 20,000. CR4 was highest in 2005-2007, when the field was tiny. The decline is mainly driven by the massive entry of new applicants since 2014, not by large players losing ground.

Implication for Leonardo. No player dominates the field, and entry has been easy. Competition is therefore diffuse, and the client's position (28 families, far from the top) should be read against a field where even the leaders hold only a few percent of the families.

## Question 2: who are the incumbents, and who are the new entrants?

Incumbents. The 15 largest applicants all filed their first family before 2018, so all are incumbents. The leaders are DJI (1,643 families) and State Grid Corp of China (1,618), followed by Boeing (606), Beihang University (538), Nanjing University of Aeronautics and Astronautics (529) and Autel Robotics (454). Ten of the 15 are Chinese (five are universities or research institutes), four are American (Boeing, Amazon, Alphabet, Honeywell) and one European (Airbus, 265).

Two generations of incumbents can be distinguished:

* **Historical players:** Boeing and Airbus (2004), Honeywell (2005), Beihang (2006), Alphabet and the Nanjing university (2009). They keep a substantial share of their activity before 2018, for example 50% of Boeing's families and 41% of Airbus's.
* **The 2011-2016 wave:** mostly Chinese: DJI (2011), State Grid (2012), Autel and Amazon (2013), XAG, Northwestern Polytechnical University and Beijing Institute of Technology (2014), Power Grid (2016). Their filings are concentrated recently: 94% of State Grid's families and about 90% of the three Chinese universities' families date from 2018 or after.

* **New entrants:** 17,336 applicants started filing in the sector from 2018 on, but they are small: the largest, Huaneng (91 families, first family in 2020), would rank only 75th overall, far behind the 15th incumbent (265 families). The leaders include Beta (84, US, 2019), Lingkong (72), Sankuai (68), Sensyn (62, Japan), Tengdun (52), Aerospace Times Feihong (51), Porsche (46) and HAPSMobile (44, Japan). Most appear to be Chinese start-ups, corporate subsidiaries or universities; the others are non-Chinese firms from other industries diversifying into drones. By type, entrants are mostly unclassified applicants, firms (4,725) and individuals (3,228), with 962 universities.

Renewal rate: Each year since 2017, about 2,100 to 2,500 applicants are new to the sector, about 60% of the active applicants, and 25 to 30% of the active applicants have never patented before. These newcomers file less: they hold between 37% and 42% of each year's families in 2018-2022. Meanwhile, 55% of the 52,975 families filed since 2018 involve at least one entrant. The field therefore renews itself continuously, but the established players still hold most of the volume. About 55-60% of applicants active in a given year (2014-2019) never file again in the sector, which fits a long tail of occasional filers.

**Implication for Leonardo:** The client is an incumbent by date (first family in 2009), but a minor one: 28 families (rank 319), 17 of them since 2018. 108 entrants have filed more families than Leonardo since 2018. Its weight in the field is therefore lower than that of recent entrants, not only than that of the leaders.

## Question 3: which subfields are growinf the fastest:
The whole sector more than doubles between 2013-2017 and 2018-2022 (16,055 to 32,845 families, +104.6%), so the useful question is which subfields grow faster than the sector, i.e. gain share. Three stand out, all in the areas of autonomy and use cases:

* G05D1/10 (Systems for controlling or regulating non-electric variables (autonomy, flight control)) is the largest and one of the fastest. It went from 2,922 to 7,748 families (+165%), and its share of the sector rises from about 18% to 23.6% (+30% relative to the sector).
* B64U2101 (Indexing scheme: UAVs characterised by intended use (military, surveillance, delivery, agri)) grows the most in absolute rate: 1,416 to 4,155 families (+193%), reaching 12.7% of the sector (+43% relative to the sector)
* G05D1/22 (command input arrangements, e.g. remote control and interfaces) is smaller but fast: 340 to 840 families (+147%, share 2.6%).

By contrast, the hardware and mature technology subfields grow, but more slowly than the sector, and thus lose share: propulsion and power supply (B64U50/19, +71%), lift and wings (B64U30/20, +47%), airspace traffic management (G08G5/55 and /57, +30%), and the UAV control and navigation indexing codes (B64U2201/10 and /20, +18% and +6%). G05D1/00 even declines (−11.8%).

Overall, the technological centre of gravity of the field is shifting from vehicle design towards autonomy, control and application-specific uses.

## Question 4: which forces shape the field? PEST analysis
ceck the PEST analysis file