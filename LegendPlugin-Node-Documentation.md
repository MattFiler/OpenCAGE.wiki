This page details available nodes within LegendPlugin for modding Alien: Isolation behaviour trees. Some nodes roles are presumed and may have slight variations when actually used. Certain nodes are "built for purpose" and will crash the game if used incorrectly - be aware of this when modding! The reset button is your friend.

## Actions
Actions (under the category NodeGroupActions) are terminating nodes that perform certain logic within the behaviour tree. They end a branch and cannot lead to other nodes.

### AFFECTED BY FLAMETHROWER
* **Intended character:** Alien
* **Description:** Creates a flamethrower reaction for use outside of vents.
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### AFFECTED BY FLAMETHROWER IN VENT
* **Indended character:** Alien
* **Description:** Creates a flamethrower reaction for use in vents.
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### ASSERT
* **Intended character:** N/A
* **Description:** Throws an assertion within the code to terminate an action. Would have been used for debugging invalid logical operations such as failing to pathfind during development.
* **Options:** Assertion information.
### BACKSTAGE ALIEN RESPONSE
* **Intended character:** Human NPC
* **Description:** Triggers a response to hearing the alien backstage. This should be used after notifying the squad of the backstage alien discovery.
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### BACKSTAGE AREA SWEEP
* **Intended character:** Alien
* **Description:** Forces the alien to perform a sweep of the backstage area.
* **Options:** Sweep with/without killtraps (vent grabs), shutdown speed request (graceful/expedient/critical).
### BREAK OUT
* **Intended character:** Alien
* **Description:** Performs a breakout action, part of the hit-and-run mechanic when an alien knocks the player down after being flamed. 
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### BROKEN COVER
* **Intended character:** Human NPC
* **Description:** Breaks the entity out of cover.
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### CHANGE COVER
* **Intended character:** Human NPC
* **Description:** Changes the entity's current cover if another valid cover location is available (this condition should be checked first).
* **Options:** N/A
### DEAD
* **Intended character:** Any
* **Description:** Performs the death action for the current entity.
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### DEBUG MENU - LINK ITEM
* **Intended character:** N/A
* **Description:** Adds an item to the debug menu system, was utilised during development for toggling entity behaviours at runtime. Debug menu is no longer functional.
* **Options:** Text to display in the menu (also used to identify it to the conditional operator).
### DESPAWN
* **Intended character:** Any
* **Description:** Despawns the current entity if executed.
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### DONE SYSTEMATIC SEARCH
* **Intended character:** Human NPC / Android
* **Description:** Alerts other systems that the entity has finished its systematic search operation.
* **Options:** N/A
### EXPIRE TIMER
* **Intended character:** Any
* **Description:** Sets a specified logic timer as expired.
* **Options:** The timer to expire.
### FAIL
* **Intended character:** Any
* **Description:** Returns a fail from the branch's current operation. The opposite of the SUCCESS node.
* **Options:** N/A
### FORCE IDLE
* **Intended character:** Any
* **Description:** Forces the entity to go into its idle state.
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### GET OUT OF THE WAY
* **Intended character:** Human NPC / Android
* **Description:** Tries to move the entity out of the way of action.
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### HIT TARGET AND RUN
* **Intended character:** 
* **Description:** 
* **Options:** 
### IDLE
* **Intended character:** 
* **Description:** 
* **Options:** 
### IDLE IN COVER
* **Intended character:** 
* **Description:** 
* **Options:** 
### IDLE TIME
* **Intended character:** 
* **Description:** 
* **Options:** 
### IDLE TIME FACING SUSPICIOUS ITEM
* **Intended character:** 
* **Description:** 
* **Options:** 
### IDLE TIME FACING TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### IDLE TIME FACING TARGET OUTSIDE COMBAT AREA
* **Intended character:** 
* **Description:** 
* **Options:** 
### IDLE TIME FACING TARGET'S MOST RECENT SENSED POSITION
* **Intended character:** 
* **Description:** 
* **Options:** 
### LISTENING IN CONVERSATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### MAKE AGGRESSIVE
* **Intended character:** 
* **Description:** 
* **Options:** 
### MELEE ATTACK
* **Intended character:** 
* **Description:** 
* **Options:** 
### MOVE IN DIRECTION
* **Intended character:** 
* **Description:** 
* **Options:** 
### MOVE THROUGH TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### MOVE TO ATTACK TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### MOE TO BACKSTAGE VIA VENT CLOSEST TO ALIEN
* **Intended character:** 
* **Description:** 
* **Options:** 
### MOVE TO CONVERSATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### MOVE TO COVER
* **Intended character:** 
* **Description:** 
* **Options:** 
### MOVE TO FRONTSTAGE VIA VENT CLOSEST TO PLAYER
* **Intended character:** Alien
* **Description:** Moves the alien back to the frontstage area from backstage, using a valid vent that is the closest to the player.
* **Options:** Shutdown speed request time (graceful/expedient/critical), the reason to lock the selected vent (prevents other aliens using it).
### MOVE TO MOST RECENT SENSED POSITION
* **Intended character:** 
* **Description:** 
* **Options:** 
### MOVE TO NEAREST STANDING POINT TO TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### MOVE TO OBJECTIVE
* **Intended character:** 
* **Description:** 
* **Options:** 
### MOVE TO TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### MOVE WITH GAMEPAD
* **Intended character:** Any
* **Description:** Allows programmer control of an NPC via a gamepad. Seems to be disabled in the shipping build.
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### NOTIFY SQUAD
* **Intended character:** 
* **Description:** 
* **Options:** 
### PERFORM AMBUSH
* **Intended character:** 
* **Description:** 
* **Options:** 
### PERFORM ROLE
* **Intended character:** 
* **Description:** 
* **Options:** 
### PLAY ANIMATION TREE AND FACE TARGET
* **Intended character:** Any
* **Description:** Plays an animation tree while facing target. This is a functionality which was seemingly intended to be implemented further but reworked during development as only stun uses this functionality in the final game.
* **Options:** Animation callback, animation tree, and shutdown speed request time (graceful/expedient/critical).
### PLAYER CONTROLLER
* **Intended character:** Player
* **Description:** This places the player controller on the entity with this behaviour tree. Should only be given to the player, as that's who the camera is attached to.
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### PRIMARY DAMAGE CONTROL RESPONSE
* **Intended character:** 
* **Description:** 
* **Options:** 
### RANGED AIM
* **Intended character:** 
* **Description:** 
* **Options:** 
### RANGED SHOOT
* **Intended character:** 
* **Description:** 
* **Options:** 
### REQUEST COVER
* **Intended character:** 
* **Description:** 
* **Options:**
### SCRIPT
* **Intended character:** Any
* **Description:** Perform the entity's active script if one exists (conditional node should be used to check this first).
* **Options:** Shutdown speed request time (graceful/expedient/critical).
### SET FRAME FLAG
* **Intended character:** 
* **Description:** 
* **Options:** 
### SET GAUGE AMOUNT
* **Intended character:** 
* **Description:** 
* **Options:** 
### SET LOGIC CHARACTER FLAGS
* **Intended character:** 
* **Description:** 
* **Options:** 
### SET WITHDRAW STATE
* **Intended character:** 
* **Description:** 
* **Options:** 
### SPEAKING IN CONVERSATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### START TIMER
* **Intended character:** 
* **Description:** 
* **Options:** 
### START TIMER (RANDOM)
* **Intended character:** 
* **Description:** 
* **Options:** 
### SUCCESS
* **Intended character:** Any
* **Description:** Returns a success from the current branch's execution. The opposite of the FAIL node.
* **Options:** N/A
### SUSPECT TARGET RESPONSE
* **Intended character:** 
* **Description:** 
* **Options:** 
### SUSPEND
* **Intended character:** 
* **Description:** 
* **Options:** 
### SUSPICIOUS ITEM DONE STAGE
* **Intended character:** 
* **Description:** 
* **Options:** 
### SUSPICIOUS ITEM MOVE TO
* **Intended character:** 
* **Description:** 
* **Options:** 
### SUSPICIOUS ITEM REACTION
* **Intended character:** 
* **Description:** 
* **Options:** 
### SWITCH TO NEXT TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### THREAT AWARE
* **Intended character:** 
* **Description:** 
* **Options:** 
### THREAT ESCALATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### TRIGGER SOUND
* **Intended character:** 
* **Description:** 
* **Options:** 
### WEAPON EQUIP
* **Intended character:** 
* **Description:** 
* **Options:** 


***


## Conditions
Conditions (under the category NodeGroupConditions) are decision nodes which switch a branch's path depending on a certain logical condition.

### ALIEN CAN PERFORM ACTION
* **Intended character:** Alien
* **Description:** Returns true if the specified action can be performed, false if not.
* **Options:** The "alien action" to check.
### ALLOWED TO ATTACK TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### ALLOWED TO PURSUE TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### ALLOWED TO SEARCH
* **Intended character:** 
* **Description:** 
* **Options:** 
### ANGLE FROM TARGET AGAINST TARGET'S CAMERA 'DIRN' LESS THAN
* **Intended character:** 
* **Description:** 
* **Options:** 
### ANGLE NPC TO TARGET'S AIM LESS THAN
* **Intended character:** 
* **Description:** 
* **Options:** 
### ANGLE TO TARGET LESS THAN
* **Intended character:** 
* **Description:** 
* **Options:** 
### ANOTHER ALIEN IS ATTACKING THIS TARGET
* **Intended character:** Alien
* **Description:** Returns true if another alien is already attacking the entity's target (shouldn't let multiple aliens attack one target).
* **Options:** N/A
### CAN BE CONTROLLED BY GAMEPAD
* **Intended character:** Any
* **Description:** Checks to see if the entity can be controlled via gamepad - seems like this would've been toggled in the now disabled debug menu.
* **Options:** N/A
### CAN BREAK OUT
* **Intended character:** 
* **Description:** 
* **Options:** 
### CONVERSATION INTERRUPTED
* **Intended character:** 
* **Description:** 
* **Options:** 
### CONVERSATION INTERRUPTED BY PLAYER
* **Intended character:** 
* **Description:** 
* **Options:** 
### CURRENT WEAPON IS EQUIPPED
* **Intended character:** 
* **Description:** 
* **Options:** 
### CURRENT WEAPON NEEDS RELOADING
* **Intended character:** 
* **Description:** 
* **Options:** 
### DEBUG MENU CHECK
* **Intended character:** N/A
* **Description:** Checks to see if an options is enabled/disabled in the now disabled debug menu.
* **Options:** The menu text of the debug menu option.
### EVENT A OCCURRED AFTER EVENT B
* **Intended character:** 
* **Description:** 
* **Options:** 
### FINISHED MOVING AFTER SUSPICION
* **Intended character:** 
* **Description:** 
* **Options:** 
### FINISHED MOVING AFTER SUSPICION IN SET TIME
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS ALERTNESS STATE
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS AMBUSH POINT
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS ANY SENSE BEEN ABOVE THRESHOLD
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS ANY SENSE BEEN ABOVE THRESHOLD WITHIN A TIME
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS KILLTRAP
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS MOTIVATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS OBJECTIVE
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS SCRIPT
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS TOKEN
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS VALID COVER TO CHANGE TO
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS VALID PRIMARY TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS VALID ROUTE TO NEARBY TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS VALID ROUTE TO TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS VALID SECONDARY TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS VENT CLOSE TO ALIEN
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS VENT CLOSE TO PLAYER
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS WEAPON
* **Intended character:** 
* **Description:** 
* **Options:** 
### IN CONVERSATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### IN POSITION FOR CONVERSATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS ANY SENSE ACTIVATION ABOVE THRESHOLD
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS BACKSTAGE
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS BRANCH ACTIVE
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS CHARACTER CLASS
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS CORPSE TRAP
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS COVER EXPOSED
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS CURRENT COVER VALID
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS DEAD
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS ENEMY OF TARGET
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS FRAME FLAG SET
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS GAUGE AMOUNT ABOVE
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS IN COMBAT AREA
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS IN COVER
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS IN CRAWL SPACE
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS IN TARGETS WEAPON RANGE
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS IN VENT
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS PART OF NPC GROUP
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS PERFORMING ROLE OR COULD PERFORM ROLE
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS REQUESTING COVER
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS SENSE ACTIVATION ABOVE
* **Intended character:** 
* **Description:** 
* **Options:** 
### IS TARGET IN DEEP CROUCH
* **Intended character:** 
* **Description:** 
* **Options:** 
### LAST TIME SEARCHED WITHIN TIME
* **Intended character:** 
* **Description:** 
* **Options:** 
### LAST TIME SENSED WITHIN THRESHOLD
* **Intended character:** 
* **Description:** 
* **Options:** 
### LAST TIME SQUAD NOTIFIED IN THRESHOLD
* **Intended character:** 
* **Description:** 
* **Options:** 
### LAST TIME TARGET SHOT AT US WITHIN TIME
* **Intended character:** 
* **Description:** 
* **Options:** 
### LAST TIME WAS ABLE TO SHOOT TARGET WAS WITHIN
* **Intended character:** 
* **Description:** 
* **Options:** 
### LISTENING IN CONVERSATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### LOGIC CHARACTER FLAGS
* **Intended character:** 
* **Description:** 
* **Options:** 
### MELEE ATTACK AVAILABLE
* **Intended character:** 
* **Description:** 
* **Options:** 
### MELEE ATTACK AVAILABLE OR IS ATTACKING
* **Intended character:** 
* **Description:** 
* **Options:** 
### NEEDS TO GET OUT OF THE WAY
* **Intended character:** 
* **Description:** 
* **Options:** 
### OBJECTIVE IS IN COMBAT AREA
* **Intended character:** 
* **Description:** 
* **Options:** 
### OBJECTIVE IS WITHIN DISTANCE
* **Intended character:** 
* **Description:** 
* **Options:** 
### PLAYER IS IN EXPLOITABLE AREA
* **Intended character:** 
* **Description:** 
* **Options:** 
### PLAYER JOINED CONVERSATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### RANGE TEST FOR SCRIPTED WITHDRAWAL
* **Intended character:** 
* **Description:** 
* **Options:** 
### REQUIRES PRIMARY DAMAGE CONTROL RESPONSE
* **Intended character:** 
* **Description:** 
* **Options:** 
### SCRIPTED WITHDRAWAL REQUESTED
* **Intended character:** 
* **Description:** 
* **Options:** 
### SEARCHED MOST RECENT SENSED POSITION
* **Intended character:** 
* **Description:** 
* **Options:** 
### SHOULD FOLLOW
* **Intended character:** 
* **Description:** 
* **Options:** 
### SHOULD PROCESS SUSPICIOUS ITEM
* **Intended character:** 
* **Description:** 
* **Options:** 
### SHOULD SUSPEND
* **Intended character:** 
* **Description:** 
* **Options:** 
### SHOULD USE COVER
* **Intended character:** 
* **Description:** 
* **Options:** 
### SOMEONE JOINED CONVERSATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### SQUAD DOING ESCALATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### SQUAD DOING SUSPICIOUS WARNING
* **Intended character:** 
* **Description:** 
* **Options:** 
### SUSPICIOUS ITEM - FIRST GROUP MEMBER
* **Intended character:** 
* **Description:** 
* **Options:** 
### SUSPICIOUS ITEM - GROUP ALLOWED TO PROGRESS
* **Intended character:** 
* **Description:** 
* **Options:** 
### SUSPICIOUS ITEM - GROUP MEMBERS ROUTING TO
* **Intended character:** 
* **Description:** 
* **Options:** 
### SUSPICIOUS ITEM - IS WITHIN DISTANCE
* **Intended character:** 
* **Description:** 
* **Options:** 
### SUSPICIOUS ITEM - SHOULD DO STAGE
* **Intended character:** 
* **Description:** 
* **Options:** 
### SUSPICIOUS ITEM - TREE PRIORITY IS
* **Intended character:** 
* **Description:** 
* **Options:** 
### WAIT FOR GROUP ROUTING
* **Intended character:** 
* **Description:** 
* **Options:** 
### TALKING IN CONVERSATION
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET IS ONLY ACCESSIBLE BY CROUCHING
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET IS PLAYER
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET IS TARGETING ME
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET IS WITHIN AGGRAVATION RADIUS
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET IS WITHIN DISTANCE
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET IS WITHIN DISTANCE THRESHOLD
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET IS WITHIN DISTANCE UNOBSCURED
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET IS WITHIN ROUTING DISTANCE
* **Intended character:** Any
* **Description:** Returns true if the entity's target is within a specified distance (calculated by pathed route), false if not.
* **Options:** The distance to check.
### TARGET LOGIC CHARACTER FLAGS
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET NEAREST STAND POINT IS WITHIN DISTANCE
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET SENSED THROUGH GLASS
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET'S WEAPON HAS AMMO
* **Intended character:** 
* **Description:** 
* **Options:** 
### TARGET'S WEAPON HAS PROPERTY
* **Intended character:** 
* **Description:** 
* **Options:** 
### TIMER EXPIRED
* **Intended character:** 
* **Description:** 
* **Options:** 
### HAS SENSE THRESHOLD LAST INCREASE ACTIVATION ABOVE
* **Intended character:** 
* **Description:** 
* **Options:** 
### WITHDRAW STATE
* **Intended character:** 
* **Description:** 
* **Options:** 


***


## Decorators
wip

### blah
desc
### blah
desc

## Selectors
wip

### blah
desc
### blah
desc

## Sequences
wip

### blah
desc
### blah
desc