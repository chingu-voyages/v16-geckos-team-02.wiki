Welcome to the v16-geckos-team-02 wiki!

# User Story 
As a remote worker/team member

I want a virtual planning (dash)board that let's me pin up notes/reminders/dates/photos, add clocks with different time-zones, have status panels that will alert me on updates (i.e. the current weather). All pins should have an editable name/title and the board space should be easy to reorganise on the fly

So I can have just one app to organise my tasks, I can name/set clocks to know what time it is for my coworkers/team members and I can be kept updated on things.

# MPV's
## Goal
**Our North Star (every function and feature in the application should reinforce this goal)**
To create a personal productivity planning board that appears simple, quick, and easy to use.

## Features
- add widget menu (need)
- widget (need)
- core widgets
    - Sticky/note, with 3 types:
        - Date (title is event name) (want)
        - Todo (want)
        - note (info/photo/link) (need)
    - Clock (want)
        - set UTC(+/-)
    - Status, fetches data periodically and notifies users on update (want)
        - current weather

## Functions
- Board/add widget to board (need)
- Board/drag and drop widgets (want)
- Widget/edit widget title (need)
- contents/descendants scale-able so can be resized as needed (want)

### Attributes and roles of end users in relation to our features and functions
- Works in something productive -> widgets will help them organise ideas/plans/info

### Technical Stack
- Svelte 
- npm
- Basic front end web stack (HTML/CSS/JS)

Additional MVP Criteria
* Pleasant user experience
* Clean and pleasant UI / layout
* Handling of edge cases so your app doesn't crash when users use it
* Deployed to a website
* Responsive so users can see it on mobile and web