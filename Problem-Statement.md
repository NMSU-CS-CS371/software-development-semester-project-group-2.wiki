# Problem Statement

## Problem

New students at NMSU have a hard time finding their classes. The class schedule only gives a building code and room number, like "SH 118A". Students have to figure out what the code means, find the building, and then find the room inside. The campus maps we have used show buildings, but you can't search for a room and there are no floor plans. The only floor plans are the evacuation maps posted inside the buildings, so you don't see them until you are already there.

## What we built

A website that works on phones and shows a map of the NMSU Las Cruces campus. It does not need a login or an app download. It is hosted on GitHub Pages. The map uses MapLibre. The interface is our own CSS, with Framework7 icons.

## Shipped in this version:

- A campus map with the buildings we support marked.
- Search for a building name, a building code, or a room written like a schedule (SH 118A, SH118A).
- A page for each supported building with its floor plan, photos, and facts, plus a link to NMSU's map.
- Where a hallway was traced, a walk from a door or stair to the room.
- Walking, biking, or driving directions to the building, with turn-by-turn steps and an arrival message.
- Map settings, a locations list, and filters. Parks are on the map. Parking lot outlines are not checked in yet.

## Not in this version (future work):

- Entrance photos we take ourselves.
- Campus alerts. No accounts.
- The outdoor route and the indoor walk using the same door.
- A hallway walk for every room, and a floor plan for every campus building.
- Saving a class schedule. Phone GPS cannot tell the floor, so the floor plan does the indoor guiding.

## End User Profile

Our main user is a new NMSU student (freshman or transfer) trying to find their classes.

- They use their phone for most things and already know how to use apps like Google Maps and Apple Maps.
- They can look up their schedule on myNMSU or Canvas.
- They don't know the building codes yet (SH, BD, HJLC, EC2).
- They don't know the campus or where the entrances are.
- They get lost inside buildings looking for room numbers.
- They don't have a lot of time between classes.
- They won't want to make an account or download an app just to find a room.
- Some have older phones, so it has to run okay on those.

## Quantified Value Proposition

Right now a student has to figure out the building code, find the building, and then search inside for the room. With our website they can type the room from their schedule and see the building and the room on the floor plan in one search.

These are our target numbers. The two timings have not been measured on a phone. The room-search and building-fact checks are covered by the automated tests.:

- Under 10 seconds from typing a room code to seeing the room highlighted on the floor plan.
- 100% of the rooms on our test list are found when typed like the class schedule.
- 0 rooms shown that don't exist.
- The map loads and is usable in under 3 seconds.
- 0 wrong building codes, addresses, or years built compared to NMSU's records.

## Product Core

Getting a student from the room code on their schedule to the actual room, for the buildings we traced.
