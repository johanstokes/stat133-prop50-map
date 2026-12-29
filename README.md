# Did Prop 50 tilt California's House map?

I re-ran California's 2024 House election on the new AB 604 congressional map, holding every vote fixed, to see what the district lines alone change.

**To view the dashboard:** download this repository and open `project.html` in a browser.

| | 2024 map | AB 604 map |
|---|---|---|
| Democratic seats (of 52) | 43 | 46 |
| Efficiency gap (positive favors Democrats) | 9.2% | 17.9% |
| Mean-median score (positive favors Democrats) | 1.5 pts | -2.8 pts |

The seat count and efficiency gap moved toward Democrats, while the mean-median score moved the other way.

**Method:** I split each precinct's votes across its census blocks by where registered voters live, then added the blocks up by new district.

**Limits:** voters, turnout, and candidates will differ in later elections, and five 2024 races were not Democrat vs. Republican.

**Data:** Statewide Database (UC Berkeley), California Secretary of State, US Census Bureau, and the Assembly Elections Committee. The block map, `ab604.csv`, and shapefiles are too large to include, so download them before rendering `project.qmd`.

Made for STAT 133 at UC Berkeley, Fall 2026.
