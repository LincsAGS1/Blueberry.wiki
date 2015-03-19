User Stories for the second sprint go below (copied from the Wish List).

Only the Scrum Master should edit this page.

Status should show either:

    * ToDo - The story is as yet unassigned
    * <Who> - The name of the person the story is assigned to
    * TestMe - The story has been completed and needs approval* from the group

*Work that have been approved should have its story moved to the Completed page.

--------------------------------------------------------------------

The Definition of Done:

-The new artifacts* are "Ready to Ship" (with regards to the goal of the current sprint).
- All acceptance criteria are passed (the work done is appropriate).
- All regression tests are passed (nothing has been broken).
- The new artifacts have been committed to the repository.

- New regression tests have been included for the new artifacts and these have been added to the list.

(*artifacts in this sense are the result of work, e.g. code or art assets).

----------------------------------------------------------------------
Ready Story: As Carol I want the game’s levels to be different every time I play so that the game has more variety across multiple playthroughs.

Task: Randomly Generate Agent Positions in the Levels

Acceptance Criteria 1: Place the AI at random locations

Acceptance Criteria 2: AI locations cannot overlap existing Game Objects

Acceptance Criteria 3: All agents should face the center of the map at the start of the game.

Estimated Time: 4hrs


Task: Randomly Generate Objects in any given room, with toggles for random rotation & placement near a wall.

Acceptance Criteria 1: Objects must be given random positions in the room.

Acceptance Criteria 2: Objects must not overlap

Acceptance Criteria 3: Objects must have a toggle to place them near a wall, and be placed at a wall if required.

Acceptance Criteria 4: Object must have a toggle to be rotated to a random angle, and be rotated if required.

Estimated Time: 4hrs

Status: Conner W (Done)


Ready Story: As Carol I want an obvious display of any enemies that are permanently blueberries so that I know what enemies should be avoided.

Acceptance Criteria 1: The Images of any agent should be replaced by a blueberry if they have become a blueberry.

Acceptance Criteria 2: The colliders of the agent should be toggled to a collider appropriate to the new object shape.

Time: 1hr

Status: Conner W

---

User Story 1: As Tess I what to have a start option or a 5 second count down so that the game doesn’t start straight away.

Estimated time: 4 hours

Acceptance Criteria 1: There’s a short delay so that the player has time to settle before the game starts.

Acceptance Criteria 2: Game is frozen until the delay finishes.

Status: Buggy

Task 1: Doing the necessary research to program the delay.

Estimated time: 2 hours

Status: Alex R (Done)

Task 2: Program Delay Functionality

Estimated time: 2 hours

Status: Alex R (Done)

User story 2: As Caryl, I want one player on the Kinect playing and another player on the controller.

Estimated time: 4 hours

Acceptance Criteria 1: Kinect works with Player one.

Acceptance Criteria 2: Controller works with Player two.

Acceptance Criteria 3: Both Kinect and Controller works together.

Status: Alex R (Done)

Task 1: Getting the Kinect to work with new code.

Estimated time: 2 hours

Status: Alex R (Done)

Task 2: Getting the controller working with the new code.

Estimated time: 1 hour

Status: Alex R (Done)

Task 3: Getting both hardware’s to work together.

Estimated time: 1 hour

Status: Alex R (Done)

---

Story: As Caryl I want hints and instructions at the start of the game so I know how to play

Estimated time: 2hrs

Acceptance criteria 1: Provide background information on the theme of the game

Acceptance criteria 2: Present easily understandable controls for both wheelchair and controller use

Acceptance criteria 3: Art style fits with the game

Status: Alex S (Done)


Story: As Caryl I want health bars that give me an indication of my characters current health

Estimated time: 1hr

Acceptance criteria 1: Separate health bars for when the player/AIs are infected or not

Acceptance criteria 2: Art style fits with the game

Status: Alex S (Done)


As Caryl I want to be able to save my high-score so that I can show it off to my friends

Estimated time: 4 hours 

Acceptance Criteria 1: The high-score gets saved into a separate file.

Status: Alex R

 
As Tess I what to have a start option or a 5 second count down so that the game doesn't start straight away 
  
Estimated time: 2 hours

Acceptance Criteria: There's a short delay so that the player has time to settle before the game starts      

Status: Alex R


Story: As Caryl I want a diverse amount of power-ups to collect in game

Estimated Time: 4 hours

Acceptance Criteria 1: At least 7 power-ups in game, that does different effects
Acceptance Criteria 2: At least 7 power-ups in game, that does different models
Acceptance Criteria 3: One of the 7 powers up is Hyper-mode

Status: Connor

---

User Story: As Carol I want the game's levels to have random generation so that the gameplay experience is not identical each time.  

Tasks:  
  	Task 1: Bedroom Generation  
*    		Assessment Criteria 1: The obstacles should generate in random positions around the room.  
*    		Assessment Criteria 2: The obstacles should be generated in positions that make sense in the room relative to one another.  
*     		Assessment Criteria 3: The player(s) should generate in the level in free positions.  
*     		Assessment Criteria 4: The AI should also generate in the level in free positions.  
*     		Estimated Time: 4hrs  
*     		Status: Accepted  
  
Task 2: Living Room Generation  
*    		Assessment Criteria 1: The obstacles should generate in random positions around the room.  
*     		Assessment Criteria 2: The obstacles should be generated in positions that make sense in the room relative to one another.  
*     		Assessment Criteria 3: The player(s) should generate in the level in free positions.  
*    		Assessment Criteria 4: The AI should also generate in the level in free positions.  
* Estimated Time: 4hrs
*     		Status: Pending  
  
Task 3: Kitchen Generation  
*    		Assessment Criteria 1: The obstacles should generate in random positions around the room.  
*     		Assessment Criteria 2: The obstacles should be generated in positions that make sense in the room relative to one another.  
*     		Assessment Criteria 3: The player(s) should generate in the level in free positions.  
*     		Assessment Criteria 4: The AI should also generate in the level in free positions.  
*     		Estimated Time: 4hrs  
*     		Status: Pending  
  
Task 4: Garden Generation  
*		Assessment Criteria 1: The obstacles should generate in random positions around the room.  
*     		Assessment Criteria 2: The obstacles should be generated in positions that make sense in the room relative to one another.  
*     		Assessment Criteria 3: The player(s) should generate in the level in free positions.  
*     		Assessment Criteria 4: The AI should also generate in the level in free positions.  
*     		Estimated Time: 4hrs  
*     		Status: Pending  

---




As Tess I would like working local co-optional feature so that I can play with my son

Estimated Time: 4 hours

Acceptance Criteria 1: Include a working co-optional feature within the game 
Acceptance Criteria 2: 2nd Player is controlled by the 2nd controller  

Status: Alex R (done)

* Task 1: Update function to allow for the game to detect if another controller is plugged in
  
   * Estimated Time: 2 hours

   * Acceptance Criteria: game to detects if another controller is plugged in

* Task 2: Only spawn and have the co-optional feature if another controller has been detected

   * Estimated Time: 2 hours

   * Acceptance Criteria 1: The game spawns 2nd player if controller has been detected
   * Acceptance Criteria 2:  Player 2 is only controlled by the  The 2nd controller
    
   * Status: To do


As Johnathan I want the AI to have separate health bars to indicate who's the biggest threat

Estimated Time: 4 hours

Acceptance Criteria 1: Have working health script
Acceptance Criteria 2: Health bars are shown
Acceptance Criteria 3: Fits within screen
Acceptance Criteria 4: Acceptable UI 

Status: Connor

As the developer I want the project updated so that the game work when everything gets pulled into one
Estimated Time: 4 hours 

Acceptance Criteria 1: merge the work so far within github
Acceptance Criteria 2: the game still works after merging

status: Connor


As Tess I what to have a screen that pops up for a limited time so that I can be informed of the controls
Estimated Time: 4 hours 


Acceptance Criteria 1: a menu pops up for a limited time

status: Tom



Story: As Jonathan I want overlays that display important information such as health, score and time so that I can easily see vital statistics at all times

Estimated time: 1 hour

Acceptance criteria 1: Overlay is big enough that information is clearly displayed, and small enough that it doesn’t cover a massive portion of the screen
Acceptance criteria 2: Fits with the aesthetic of the game
Acceptance criteria 3: Determine the most appropriate font to use across the game

status: Alex s

Story: As Caryl I want an attractive and inviting splash screen as it will make the game appear more professional

Estimated time: 1 hour
Acceptance criteria 1: Splash screen fits with the theme of the game
Acceptance criteria 2: Features an appropriate logo

status: Alex s

Story: As Caryl I want the wide range of powerups to aesthetically fit with the rest of the game

Estimated time: 2 hours

Acceptance criteria 1: All powerups are roughly the same size
Acceptance criteria 2: All powerups are visually appropriate
Acceptance criteria 3: Add new powerups and select the best choices from original ones

status: Alex s
  