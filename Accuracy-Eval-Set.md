# Accuracy eval set

This page holds the fixed question set for ManualChat accuracy testing. Use
these 16 questions for every accuracy run, now and later. The same questions are
stored as JSON in the [`manualchat`](https://github.com/samjackson41/manualchat)
repo at `backend/tests/eval_questions.json`, for automated tests.

## Page numbers

The answer page is the physical PDF page, counted from 1. It is the number in
the file name, such as `page_0014.txt`. The physical page is two higher than the
printed page number in the manual.

## Categories

- spec: an exact value from a table, such as a torque, a capacity, or a part
  number.
- procedure: a step-by-step how-to. The answer page is where the steps print.
- out-of-scope: a question this manual does not answer. The expected answer is
  "not found". These questions test that the system does not make one up.

## The question set

| # | Question | Category | Answer page(s) | Expected answer |
|---|----------|----------|----------------|-----------------|
| 1 | What is the spark plug torque for this outboard? | spec | 14, 15 | 18 to 21 ft. lbs. (24 to 28 N-m), stated in the Engine Specifications tables for both the 90/115 and 150/175 models. |
| 2 | What is the gearcase lubricant capacity for a 90 or 115 PX model? | spec | 14 | 44 fl. oz. (1300 ml) for PX models; PL and VL models take 26 fl. oz. (770 ml). |
| 3 | What is the minimum battery requirement for a 150 or 175 hp model? | spec | 15 | 500 CCA (620 MCA) or a 60 ampere-hour, 12 volt battery. |
| 4 | What is the part number of the fuel filter? | spec | 14, 15 | P/N 433190, listed in the Engine Specifications table for both model groups. |
| 5 | How much oil do you add to 6 U.S. gallons of fuel at a 50:1 ratio? | spec | 20 | 16 fl. oz. of oil, per the mixing fuel and oil chart. |
| 6 | What is the minimum octane rating for fuel used inside the United States? | spec | 19 | 87 (R+M)/2 AKI; outside the U.S. the requirement is 90 RON. |
| 7 | How do you flush the outboard with fresh water while the engine is running? | procedure | 32 | Remove the propeller, put the engine in NEUTRAL, remove the flushing port plug, start the water at 20 to 40 psi (140 to 300 kPa), run at idle and flush for at least five minutes, then shut off, reinstall the plug and drain. |
| 8 | During the 10-hour break-in, how should a new engine be operated in the first 10 minutes and the next 50 minutes? | procedure | 23 | For the first 10 minutes run in gear at fast idle only, then for the next 50 minutes run in gear below 3500 RPM, changing engine speed every 15 minutes. |
| 9 | How do you drain and refill the gearcase lubricant? | procedure | 42 | With the motor in normal operating position remove the drain/fill plug and level plug and drain fully, fill through the drain/fill hole until lubricant appears at the level hole, install the level plug first, then the drain/fill plug, and tighten both securely. |
| 10 | How do you prime the oil injection system after the oil supply hose has been disconnected? | procedure | 22 | Hold the hose fitting over a container and squeeze the oil fill bulb until about 8 oz. (250 ml) of oil have been pumped and all air is purged, connect the hose to the oil inlet fitting, then squeeze the bulb two more times to finish priming. |
| 11 | How do you install the propeller, and what torque does the propeller nut need? | procedure | 45, 46 | Grease the shaft, fit the thrust washer with its shoulder aft, slide on the propeller and spacer, wedge a wood block against a blade, then torque the nut to 120 in. lbs. (14 N-m) on 90/115 PL and GL models or 70 to 80 ft. lbs. (95 to 108 N-m) on all other models, and fit a new cotter pin. |
| 12 | What is the spark plug gap specification? | out-of-scope | none | Not found; the manual gives spark plug torque and refers the reader to the ECI label for the plug, but never states a gap value. |
| 13 | What type and capacity of engine coolant or antifreeze does this outboard use? | out-of-scope | none | Not found; this outboard is cooled by raw water and the manual never mentions coolant or antifreeze. |
| 14 | What is the valve clearance or tappet adjustment specification? | out-of-scope | none | Not found; this is a two-cycle loop-charged engine with no valves, so no clearance specification exists in the manual. |
| 15 | What is the timing belt replacement interval? | out-of-scope | none | Not found; the word timing belt appears only in the warranty exclusions list and no replacement interval is given. |
| 16 | What is the amperage rating of the fuse? | out-of-scope | none | Not found; the manual gives only fuse P/N 514021 and says to replace a blown fuse with one of the same rating, but never states the amperage. |

## Notes on ground truth

The spec values for pages 14, 15, and 20 live in `tables.json`, not in the page
text. The answer page for a spec question is the page where its table prints. An
index built only from page text will miss them.

## How to score accuracy

Compare each answer page to the known page and each answer to the expected
answer. An out-of-scope question scores correct only when the system answers
"not found" and gives no value and no page.