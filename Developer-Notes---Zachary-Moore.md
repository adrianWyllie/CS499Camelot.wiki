# 4/14/2020
* Reported skybox bug
* Fixed read clue functionality
* Full run through testing with reset functionality and end clue system

# 4/11/2020
* Wrote the reset functionality
* Added clue selection system for end game

# 4/10/2020
* Wrote test for add_clue
* Wrote test for reset_global
* Wrote test for action
* Added sound to castle scene

# 4/9/2020
* Wrote comments for the master game controller file
* Reorganized master game controller function to make replayable
* Wrote comments for the action file
* Wrote comments for the add_clue file
* Wrote comments for castle_setup file
* Wrote comments for begin_game file
* Wrote comments for castle_controller file
* Wrote comments for end_cutscene_setup file
* Wrote comments for end_cutscene file
* Created reset file for begin game globals
* Wrote comments for master_action_controller file
* Rearranged inventory management functions
* Rearranged talk controller functions
* Wrote comments for talk controller
* Added sound effect to castle scene
* Added new lines to dialogues and narrations
* Added new inventory clue system


# 4/8/2020
* Reported bug that prevents new line in dialogue and narration
* Reported bug that prevents prevents the king from sitting in the ruins throne
* Merged ending cutscenes into current master
* Setup meeting with Dr. Ware and Dr. Hayes
* Replaced all scene naming convention with place name convention
* Started template for clue picking system
* Implemented execution dialogue for main perpetrators
* Reported dialogue highlighting bug
* Reported city sky bug
* Finished execution scene

# 4/7/2020
* Fixed bugged that prevented the character from punching the guard in the dungeon scene
* Added clues from scene_one to the clue system
* Implemented global list of characters
* Implemented global accusation system

# 4/6/2020
* Performed full integration of city scene into existing game code
* Renamed controllers for consistency
* Organized global game state variables by scene
* Debugged import statements and sanitized them
* Formatted game controller to have smooth scene transitions
* Debugged missing paranthesis in city_setup file
* Fixed bug in inventory management system
* Fixed Dungeon scene show dialog function

# 4/3/2020
* Created Storage Scene
* Moved tester into this scene
* Added Alchemist Note clue
* Added potion bottle in chest clue
* Added logic to avoid bug with guards while in storage closet
* Added arrest after exiting storage scene
* Fixed bug with Grand Maester's speech
* Deleted Timer aspect, made guards come when you try to leave.
* Reported spotlight bug
* Created ruins place for accusations
* Populated Ruins scene with characters
* Made modular for accusations

# 4/1/2020
* Added QueensCup clue to scene one
* Added post queen death dialogue options
* Moved ledger location
* Added Taste tester clue

# 3/23/2020
* Downloaded Version 3
* Fixed bug with conversation introduced by new version
* Abstracted dialogue function to take up less lines of code
* Improved optimization by checking which actions need error catching
* Reported 5 bugs with Camelot

# 3/3/2020
* Fixed logic around detecting queen's death
* Started working on post death actions
* Started arrest cutscene
* Added facial expressions to scene one

# 2/27/2020
* Added more characters to scene 1
* Added inventory key to master actions list
* Created generic talk action with talk action controller
* Added dialogue for a majority of the characters
* Added new line bug to Trello board
* Added Pickup bug to Trello board

# 2/23/2020
* Started separation of files into each scene
* Brainstormed on master controller input problem
* Found a solution with a master game controller and a master action controller
* Got the opening cutscene in a good place

# 2/20/2020
* Implemented a way to manually communicate with Camelot while in the automated experience manager
* Added Sit and Talk action functions
* Created multitude of characters and items for scene 1
* Moved beginning function to own file
* Moved action function to own file
* Created Beginning Cutscene
* Logged Bugs with camera positioning

# 2/19/2020
* Installed pytest library
* Had great difficulty organizing the test structure. Going to leave the test file in the same folder for now
* Got pytest officially working with one test case
* Started mock for scene 1
* Broke begin game set up into its own function
* Messed around with fragmenting input for sit function
* Added Queen to the scene
* Learned more about how to format EnableIcon()

# 2/18/2020
* Created local repository for experience manager on my laptop
* Copied example python experience manager into repository
* Pushed example to remote

# 2/14/20 Working on Project Plan Assignment
* I got the idea to create a use case diagram to better understand all the facets in which a person playing the game would interact with the game engine and consequently interact with the experience manager. This will give us a better idea of all the things we need to consider when coding the individual scenes. 
* I linked all the existing documentation for the Camelot Engine so that people can actually see first hand what we are working with.
* Also linked this Github and the wiki for the assignment.
* I created consistent title pages for all the 3 documents we are turning in for the project plan
* Added my sections to the Table of Contents
* Created 4 Function and 4 Nonfunctional requirements needed for the MVP. 
* Developed acceptance criteria for each of the functional requirements