# How to Contribute

## Sign Up!

### Slack
You can sign up with your usask.ca, mst.edu or usst.ca email! Just go to https://usst.slack.com/signup and follow the instructions. Make sure to say hello so we can make sure you get credit for your contributions! :)

For everyone else, please send an email to recruitment@usst.ca and we will help you get set up.

### GitHub
You're already here! This is a tool for revision control - that is managing changes and versions as the project progresses. If you don't already have an account go to https://github.com/join. The free account is all you'll need.

### ZenHub
To make GitHub just a little more powerful (and fun!), we also use ZenHub. Go to https://www.zenhub.com/ and click the big button "Add ZenHub to GitHub". You'll need Firefox or Chrome now, but Safari and Edge support is coming soon.

Once it is installed, you should see a purple "Z" button and ZenHub will automatically help you connect your account.

### Google Drive
This is where we keep general files. To get access, you just need to click the link and sign in (preferably with a Google account). Note, we may also send you the occasional team email if it is really important! Click the link to get access.
https://drive.google.com/folderview?id=0ByloMJesKaMVNk1OX0RsS2h0TVE&usp=sharing

### Solidworks and PDM
Some of our mechanical designs are managed through Soidworks and the Workgroup PDM software. In order to use it, you will need to be on the usask network or work through a the campus VPN.
We have a limited number of Solidworks licenses to give away to team members. Please contact mechanical@usst.ca or vpeng@usst.ca for help getting set up, or ask on Slack!

## GitHub Roadmap
### Software Repositories
**roveberrypy:** Rover core python software framework. We are proud of this system and are happy to give back to the open source community!
**rover-webgui:** The web interface for operating the rover. Built with BottlePy!

**rover-user:** Any other user code and documentation for working with the rover, such as cameras and configuration tools.

**rover-os:** The operating system built for the current core computer board, and any setup tools.

**rover-embedded:** All the embedded C code that runs on each individual chip.

## Hardware Repositories
**rover-mechanical:** STL files mirroring our mechanical team for quick 3D Printing, as well as design information.

**rover-hardware:** PCB designs for all of our electrical designs. Built with KiCad!

## Team Repositories
**usst-electronics:** General KiCad parts for all kinds of projects at USST.

**usst-balloon:** Our High Altitude Balloon project.

**usst-navigation:** Autonomous navigation software and simulation project.

**usst-docs:** General team information, tutorials, and other fun stuff!

**usst-legacy:** Beware! Old code for old projects no longer compatible with the current design.

## Tools
The team uses GitHub for almost everything project related. If you're on Windows, you may want some additional tools. See <here> for more information!

## USST Flow
### Software
Our aim is to keep project management out of your way so you can solve problems and commit your code as easy as possible!

Almost all repositories have an *issues* list, and if you're using ZenHub they are organized nicely onto a task board. A few of those issues are attached to a Milestone and together they solve a problem or create a new feature.

With Git, the core idea is to work from branches so that nobody else affects your work! Typically, each milestone will have a branch already created for you. If not, go ahead and branch one off *master* for yourself!

When you're done, we want to make sure that master stays clean so others can make their own branches. Instead, make a pull-request to *dev*. Everyone at USST will be able to look at your code and if there are no issues the pull request can be accepted! When *dev* is looking good and ready to work on again, one of the team leads will push it to *master*.

If something happens, like you found a new bug in our *dev*, make sure to create an issue! You can even make a *hotfix* branch if you like, or let someone else deal with it!

Stay tuned for a nice flowchart of this process.

### Hardware
There typically is not nearly as much collaboration with hardware such as PCBs or mechanical designs - people like keep to themselves and design their own hardware. For each major component or project, team members can create their own branch and work in their own folder. When something is looking good, feel free to make a pull request to dev, and one of the team members will sort out any merge issues for you.

Stay tuned for a more detailed guide on how the PDM, GitHub and STL files will come together!

### Wiki Pages
These are there for adding any important design information, documentation, or links to other reference designs.

# Staying in Touch
All important team information will be in the #general channel on Slack. Make sure to sign up as that's where all the fun is! If its super-important you might even get an email.