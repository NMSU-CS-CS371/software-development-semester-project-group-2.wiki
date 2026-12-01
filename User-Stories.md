# User Stories

Effort is in Fibonacci numbers, sized against Pictures of entrances (55). The seven stories add up to 275.

Each story has a status. Implemented means it is on the site on main. Partial means part of it is on the site. Not implemented means it is future work and is not on this version.

## 1: Pictures of entrances

Status: Not implemented. Future work.

Story: As a Freshman, I need pictures of the entrances of the building, so I can use them as landmarks for the map entrances.

Elaboration: Since the blueprints for the insides of the buildings have no indication of which entrance you are at we need to have a picture of the entrance, so you could cross reference with the entrance you are at.

Constraints: Photos have to be ones we take ourselves.

Effort Estimation: 55

Acceptance Test: Test every entrance picture that was stored and cross reference them with the real life entrance to make sure they match up and that it is easily recognizable.

## 2: Campus map

Status: Implemented.

Story: As a new student, I want to see a campus map with the buildings marked so that I know where my classes are.

Elaboration: Tapping a building will show its name, address and building code.

Constraints: Has to work on a phone with no login.

Effort Estimation: 21

Acceptance Test: Open the map on a phone and check the buildings are marked and their info matches NMSU's records.

## 3: Search for a room

Status: Implemented.

Story: As a student, I want to search a room the way it's written on my schedule (like SH 118A) so that I can find my class.

Elaboration: Searching a room opens that building and can highlight the room on its floor plan. Searching a building name or code opens that building.

Constraints: Room numbers come from the floor plans we traced off posted evacuation maps. They are not loaded live from the class schedule. A room we did not trace will not be found.

Effort Estimation: 34

Acceptance Test: Search SH 118A and check it goes to Science Hall.

## 4: Floor plans

Status: Partial. Implemented for the buildings whose plans we traced. Not every campus building, and not every room has an indoor walk.

Story: As a student in a new building, I want to see the floor plan so that I can find my room.

Elaboration: Each building will show its floor plan with the rooms labeled.

Constraints: Floor plans will come from the evacuation maps posted in each building.

Effort Estimation: 55

Acceptance Test: Open a building and check its floor plan matches the posted map.

## 5: Directions

Status: Partial. Outdoor directions are implemented. The indoor walk is implemented where hallways are traced. The outdoor door and the indoor door are not always the same door.

Story: As a student running late, I want directions to my class so that I get there on time.

Elaboration: The map shows a walking, biking, or driving route from where you are to the building, with turn-by-turn steps and an arrival message. Inside a traced building, arrows follow hallway center lines from a door to the room. Another floor uses the stairs.

Constraints: Needs location permission. The outdoor route ends at the nearest mapped door. The indoor walk starts at the main entrance. 

Future work: use the same door for both.

Effort Estimation: 55

Acceptance Test: Get directions to a building and walk the route to check it gets you there.

## 6: Parking

Status: Partial. Parks are implemented. Parking lot outlines are not in the repository. Permit colors are future work.

Story: As a commuter student, I want to see where I'm allowed to park so that I don't get a ticket.

Elaboration: Parking lots will show their permit color.

Constraints: Lots and permits will come from NMSU Parking Services.

Effort Estimation: 21

Acceptance Test: Check five lots on the map against NMSU's parking map.

## 7: Alerts

Status: Not implemented. Future work. We are not building this in the final version.

Story: As a student, I want to be able to see campus events and alerts.

Elaboration: ASNMSU is giving away free hats and I want an alert that tells me where.

Constraints: The original note said events would only be visible when logged in. That conflicts with the no-login requirement, so this story is out of scope. We are not adding accounts.

Effort Estimation: 34

Acceptance Test: Look up an event by ASNMSU and see that the alert pops up.
