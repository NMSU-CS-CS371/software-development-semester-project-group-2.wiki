# Verification and Validation

**Verification** asks "did we build it right?". Our automated tests answer that. **Validation** asks "did we build the right thing?". Using the site on a phone, including the final demo, answers that.

## Verification: automated tests

From the repository root, with Node.js installed, run `npm test`. There are no npm packages to install. `npm run coverage` runs the same files with a coverage report.

Result checked against the test files on Nov 30, 2026: **60 tests, 60 pass, 0 fail.** 

| Test file | What it proves |
|---|---|
| `tests/searchMatch.test.js` | `SH 118A`, `SH118A`, and `118a` find the room. A wrong building code, a wrong number, and unrelated words do not. A typo is allowed in longer words only. |
| `tests/directions.test.js` | Distances (ft, mi, m, km), the door closest to you, one-way streets, turn words (left, right, head north, arrive), and driving being faster than walking. |
| `tests/indoorRoute.test.js` | A same-floor walk goes from a door to the room. A different floor walks to a stair, then continues on the other floor. |
| `tests/hallwayGraph.test.js` | Crossing halls meet at a junction, and a T still connects the two center lines. |
| `tests/hallways.test.js` | A wide hall's center line runs along the middle, and a tall hall's center line runs up the middle. |
| `tests/dijkstra.test.js` | The cheapest path is the one Dijkstra returns. |
| `tests/geometry.test.js` | Points, boxes, and the inside-a-polygon check. |
| `tests/placeOnHallway.test.js` | A point snaps onto the nearest hallway center line. |
| `tests/places.test.js` | Every place has its facts and a defined category. Parks and lots list no floors. Every plan file belongs to a listed floor. At least ten buildings have NMSU-sourced facts, a scraper record, and a photo. |
| `tests/jsonErrorLocator.test.js` | A typo in a JSON file is reported with its line. |

`npm run test:python` runs `tests/test_build_places.py` for the parks and lots builder. That builder is a tool. The site does not need it to open.

### Coverage

60 tests, 60 pass, and 86.40% of lines on Nov 30, 2026. The map, GPS, and page files are not in that number.

Only code that can run in Node is measured. The map, GPS, route card, and page files need a browser and are not in this report. Indoor routing is hallway center lines in `js/betterdirections/indoor/`. Outdoor turns are in `js/betterdirections/outdoor/`.

### Known gaps in verification

- The outdoor shortest path is covered by `tests/directions.test.js`.
- `js/core/config.js` needs a browser (`fetch`, `jsyaml`), so it is not in `npm test`.
- An indoor walk follows hallway center lines from the doors. Another floor is reached by a stair. A room with no hallway drawn up to its door has no walk.
- `data/parking-lots.geojson` has no lot outlines, so the place test is not a check of five real lots.

## Validation: does it do what people need?

| Story | Acceptance test | Status |
|---|---|---|
| 1 Pictures of entrances | Compare each stored entrance photo to the real door. | Not implemented. No entrance photos. |
| 2 Campus map | Open on a phone. Check buildings and their info against NMSU's records. | Data check: `tests/places.test.js`. Phone check: final demo. |
| 3 Search for a room | Search `SH 118A`. Check it goes to Science Hall. | Matching tested. Confirm on the published site during the demo. |
| 4 Floor plans | Open a building. Check the plan matches the posted map. | Confirm one traced building in the demo. |
| 5 Directions | Get directions, follow the route, check you arrive. | Turn logic is tested. A live GPS walk is a demo check. Indoor and outdoor doors may differ. |
| 6 Parking | Check five lots against NMSU's parking map. | Not validated. Lot outlines are not in the repo. Parks can be shown from the filter. |
| 7 Alerts | Look up an ASNMSU event and see an alert. | Not implemented. Out of scope. |