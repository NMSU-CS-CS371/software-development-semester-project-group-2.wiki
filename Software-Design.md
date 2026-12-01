**Status:** This diagram is the software design. The notes under it say what the site on main actually does.

## UML Diagram
<img width="603" height="588" alt="Screenshot 2026-10-21 at 11 46 59 AM" src="https://github.com/user-attachments/assets/b0a26483-3694-444e-a75c-af7e03d60d90" />

#### Description
The diagram shows a user looking up a building on a campus. A building has floor plans, and a floor plan contains rooms. The campus includes walk, bike, and drive routes, and a building is where a route is headed.
On the site, a person can look at buildings and floor plans without searching. Search can open a building or a room. Search does not start a route by itself. Outdoor routing draws a walk, bike, or drive path to the building. Indoor routing draws a hallway walk and uses stairs for another floor. That indoor walk is not a separate box on this diagram.

## Not implemented (future work)
- Student, Visitor, and Faculty are not separate accounts. There is no login.
- Classes are not saved. The line labeled "saves" on a route is not in the site.
- Entrance photos (user story 1).
- Campus alerts (user story 7).
- Parking lot outlines. The lot file has no features.
- One shared door for the outdoor arrival and the indoor start.
- Indoor walks for rooms with no hallway beside the door, including BL and HA.
