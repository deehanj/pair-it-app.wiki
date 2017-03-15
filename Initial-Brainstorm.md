Codename: Fullslack, a github enabled pair programming suite

MVP
TextEditor
	Users should be able to edit at the same time
	Linter?
	Can save to local machine of both driver and navigator
	Will overwrite existing file if necessary
Sockets showing live update of online copy of repo which can be saved which will over-write the desktop repo of the user for live updates if the program is running in the browser via node etc..
Virtual command line interface to take us through a simplified github commit/push etc..
Integrated with git and github
	JS library to access git commands and github repo
	Need to add, check status, commit, push, pull, checkout, make new branch, etc
	OAuth through github - only way a user can sign in
	In order to be able to overwrite the local machines copy of the repo, we would need to access the filepath to the repo in the local machine, could then use the CLI 
Desktop Application (electron)
Running on your native terminal, using your server to host and another tab to make git commands
Video Chat

Stretch Goal:
Terminal running from our desktop app that has access to the filesystem being shared(can be tabbed so that you can run the program at the same time as committing etc..
Webpack integration?

What to research:
Text editors - Ace? (https://ace.c9.io/#nav=about), Zed (http://zedapp.org/) desktop editor built using Ace, might be good to reference 
Video chatting
Interfacing git commands with buttons on the front end
Github API to allow us access to the Authorisation URL 
Efficiently saving to the local filesystem
Sending commands to the CLI
Nodegit.org
Could also be a teacher-student aspect, not just a pair programming thing. Used for tutoring

For Reference https://github.com/sindresorhus/awesome-nodejs


