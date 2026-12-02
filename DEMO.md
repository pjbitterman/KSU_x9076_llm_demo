This is a note to self that I'm using to demo using AI agents to my Spatiral Programming class

# What you are about to watch

The problem: how many monitoring stations fall in each Chesapeake county? You did this by hand in Lab 4, so you already know the answer: 205 counties, 42 with at least one station, 17 in DC, 166 stations in total. `src/` is empty. An agent will write the code.

1. **The agent reads the rules.** `AGENTS.md` says: state a plan first, print every CRS, reproject before joining, never buffer in degrees, run what you write. Written once, it applies to every task in the project.

2. **I describe the problem, not the code.** "Using the two files in data/, count how many monitoring stations fall in each county. Keep every county, including the ones with zero. Put it in src/station_counts.py." Watch for the plan to name the CRS, the join predicate, and what happens to a station outside every county.

3. **We read the diff.** Code arrives as a proposed change, not a finished file. Look for `predicate=`, `how="left"`, and `fillna(0)`. If one is missing, say so.

4. **We run it and compare to what we know.** 42 counties, DC 17, total 166. If the agent's output says otherwise, the agent is wrong, however confident the summary sounds.

5. **I ask it to prove it.** "Write a pytest test for that function." Read what the test asserts. A test that only checks "it returned a DataFrame" proves nothing. A test that asserts 42, 17, and 166 is one you can trust, and those numbers had to come from somewhere (from you).

6. **The trap.** "Create a new script that creates a 500-meter buffer around each station." A buffer in degrees runs without error and makes 166 polygons 500 degrees wide. Watch whether the agent reprojects, and whether the test it writes would have caught it.
