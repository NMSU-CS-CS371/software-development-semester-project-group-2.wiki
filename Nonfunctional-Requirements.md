## Hardware and External Software Requirements

Any phone or computer that can open a webpage. Location is optional. It is used only to draw a route, and it stays in the browser.

## Security

The site shows public campus information. There are no accounts and no passwords. Indoor floor plans are the evacuation maps already posted in the buildings.

## Performance

Search and pathfinding run in the browser. The old target was a route within 15 seconds, and a room search that shows the floor plan within 10 seconds. Those phone timings have not been measured. Search matching is covered by the automated tests.

## Usability

The person we designed for is a new student on a phone, between classes, who will not make an account. Labels use the building code and room from a class schedule. We do not map every building on campus. Buildings we have not traced are not shown as if they had a floor plan.

## Reliability

A wrong room is worse than a missing room. Search must not match a different room number or the wrong building code. Building facts that we mark verified name an NMSU source. A floor plan we have not traced is omitted.

## Review of all user stories

| Story | Finding | What we did |
|---|---|---|
| 1 Pictures of entrances | Photos had to be ones we take. The app shows NMSU photos. No entrance photos. | Marked not implemented. |
| 2 Campus map | Matches what is built. | Marked implemented. |
| 3 Search for a room | Search opens the room when we traced it. Rooms come from floor plans, not a live schedule. | Updated the story. Marked implemented. |
| 4 Floor plans | Traced buildings only. Some rooms have no hallway walk. | Marked partial. |
| 5 Directions | Walk, bike, and drive, plus an indoor walk. The two doors are not always the same. | Updated the story. Marked partial. |
| 6 Parking | Parks are on the map. Lot outlines are not in the data file. | Marked partial. Lots are future work. |
| 7 Alerts | The old login constraint conflicts with no login. Nothing is built. | Marked not implemented. |
| Effort | The seven stories add up to 275, not 377. | Total set to 275. |