# from Google Doc:
Jam Map - build out functionality
- Who wants to go to this event with me?
- Friends or friends of friends - make new friends through the app
Treasure Hunt (mobile) - like geocaching - get clues to the next location when you get to each location
- Hints to when you are close (hot/cold)
- When you get there, you find info and secrets about where it is and what happened in history
- Compete with friends
- Advertising targeting
- Use Image recognition to see if users are at the correct location
- How would it work?
- User enters how much time they have to play
MVP
- User can signup/login/logout
- Listing of types of hunts to go on
- Can find your location
- Must be mobile
- Detect when someone has found the right location and unlock the next location
- Hints
- Pictures of destination or roads to take to get there
- Historical clues
- Suggestions for food/things to do at each location
- Pathfinding for hints/creation of routes
- Auto generate through API (wikipedia) hints and location info
- Room (sockets? Long polling?) so that people can do it as a group
- Timer in the background to gather data and improve the game for future users and for affecting the next clues
- Payment system (secure)
- Integrate audio (text-to-speech?)
Gabe’s feedback:
- Seen people look at geofencing and stuff and other app integration
- Strong possibility
- Worry about content generation
- Tough to get the resources in the database
- Screen-cast, not live demos for final presentation
- Need to show how it works in real life
- Core idea is technically interesting
- On it’s own the app doesn’t do a lot unless we fill it with stuff, not particularly open for expansion
- Gabe prefers the other one better

Cloud Vision
- Reconstruction of old Penn Station
- 3D rendering - historical research
- Where do we get the plans? How do we know what it looked like?
- Find outdoor/indoor space to hang out that meets specific needs
- Are there good gathering places that are free/cheap?
- “All the best free places to do ___________”
- Like yelp but for spaces that meet your needs
- Chrome extension that denotes political bias
- Colors the page to red or blue based on keywords/sources
- Watson
- “Distance from center” - how far left or right is it?
- Suggestions for articles on the opposite side of the spectrum
- Check the facts and determine how accurate the info is
- Real time fact checking
- Historical fact checking
- http://www.allsides.com/
- Tinder for job searching and/or just for web development/design
- Eliminate references to gender, race, religion etc in resumes


- GeoLocation
- React-Native
- Modals
- OAuth
- Photo Upload
- Path Finding
- Secure Payment
- Video Streaming

**video /github pair programming suite, live coding and git commit/merging**
- desktop/electron app that would have a live video feed of programmers, a live text field for editing script together, and integrations with waffle.io
Gabe feedback: github -centered editor with collaboration tools
- Load up editor and sync, you can get the latest stuff from github
- Github project url that you can use locally
- Tricky but not impossible
- At least 2 big ideas, real-time code editing, github centric project collaboration
- Would be great to have both, covery synergistic, how would we start planning out the core of it
- What is the unified concept to start working on.
- CLI, could integrate the way VS code would, needs more research, it is possible to run node commands from our app, but getting the feedback could be tricky
- There could be a package out there that does this for us.
- Ambitious 
- Next step would be to consolidate and focus begin research stage, figure out roadblocks and start to map out the way forward.


# Codename: Fullslack, a github enabled pair programming suite

## MVP

**TextEditor**
- Users should be able to edit at the same time
- Linter?
- Can save to local machine of both driver and navigator
- Will overwrite existing file if necessary

**Sockets**
- Sockets showing live update of online copy of repo which can be saved which will over-write the desktop repo of the user for live updates if the program is running in the browser via node etc..

**Virtual command line interface to take us through a simplified github commit/push etc..**

**Integrated with git and github**
- JS library to access git commands and github repo
- Need to add, check status, commit, push, pull, checkout, make new branch, etc
- OAuth through github - only way a user can sign in
- In order to be able to overwrite the local machines copy of the repo, we would need to access the filepath to the repo in the local machine, could then use the CLI 

**Desktop Application (electron)**
- Running on your native terminal, using your server to host and another tab to make git commands

**Video Chat**

## Stretch Goal:
- Terminal running from our desktop app that has access to the filesystem being shared(can be tabbed so that you can run the program at the same time as committing etc..
- Webpack integration?

## What to research:

- Text editors - Ace? (https://ace.c9.io/#nav=about), Zed (http://zedapp.org/) desktop editor built using Ace, might be good to reference 
- Video chatting
- Interfacing git commands with buttons on the front end
- Github API to allow us access to the Authorisation URL 
- Efficiently saving to the local filesystem
- Sending commands to the CLI
- Nodegit.org
- Could also be a teacher-student aspect, not just a pair programming thing. Used for tutoring

For Reference https://github.com/sindresorhus/awesome-nodejs


