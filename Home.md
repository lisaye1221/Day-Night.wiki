Welcome to the Day-Night wiki!


## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
You are an egg trapped in a mysterious world in which day and night switches randomly, and with this switch your friends become your enemies and vice versa. The goal of this game is to survive as long as you can while dodging the obstacles and enemies and making friends. 

#### Gameplay Mechanics
The core loop is: (play <-> high score). It is an infinite scroller, single player game. 

#### Level Design
How it will become more difficult over time: as the game proceeds, the density of friends/enemies will increase, giving you less time to respond to the change.

[Back to top ^](#)

---

### Technical

#### Scenes
* Game Scene: *player, npcs, *obstacles, background, score, karma bar, etc. 
* High Score Screen: contains your high scores. 
* Game Over Scene
* Option(pause) Screen: a start over button, music/sound effect on and off selection, return to main menu button. 
* (After MVP) Main Menu: background, start button, view high score, (collection). 
* (After after MVP) A collection screen where information about all of the npcs and obstacles (and items) are stored. 


#### Controls/Input
Two buttons on the bottom of the screen: shoot(bottom left) and jump(bottom right), when tapped, player will perform the respective actions. Player will be automatically running across the screen.
How you will die: touch an enemy OR be pushed off the screen to the left by an obstacle.

#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
  * Player??
  * friend
  * enemy 
  * All scenes that have corresponding classes
  * SKS // scene files
  * Player
  * One for every species


[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

A MVP would include these features: 
* You will be able to control the player in an infinite scroller world, receiving score based on real time
** World will randomly change between day and night in a given amount of time. With this change comes the change between friends and enemies. 
* Obstacles interaction will be implemented. 
* Karma bar will be implemented.
* enemies and friends


#### Week 1
_planing your game_
* [goals for the week]
* game design document

#### Week 2 [7/24-7/28]
_finishing a playable build_
* [goals for the week, should be finishing a playable game][Basically make the game without the switching]
* [TOTAL AVAILABLE TIME] = 30 hours(1800 min)
* ~~Set up initial game screen: add player sprite, background, ground (40 min)~~
* ~~Set up the physics (40 min)~~
* ~~Add score(1 second = 1 point) (30 min)~~
* ~~Add player mechanics(180 min): 
  *jump button (60min)
  *shoot button (120 min)~~
* ~~Implement the scrolling ground(90 min)~~
* ~~Add the running to the player(90 min)~~
* ~~Add one friend and one enemy and set up the correct interaction with player. (360 min)~~
   * Make npc walk across the screen towards the left automatically (40 min)
   * Set up reaction when contacted and when shot (140 min)
   * karma bar 
* ~~Add one type of obstacles and set up the correction interaction. (130 min)~~
* ~~Add spawning of obstacles. (120 min)~~
* ~~Add spawning of friends and enemies. (120 min)~~
* ~~Basic Animation(60 min): *player running~~
* ~~Add in a game over scene or a restart button when player dies (60 min)~~
* TOTAL ESTIMATED TIME = 22 HR 

#### Week 3 [7/31-8/4] //MVP ++ Main menu
* [goals for the week]
* [TOTAL AVAILABLE TIME] = 30 hours(1800 min)
* ~~Add in the assets~~[3hr(180min)]
* ~~Add the switching from day to night in regular time intervals. [8hr(480 min)]~~
   * ~~Background change~~
   * ~~Ground change~~
* ~~Add in the random switching: timer [5hr(300 min)]~~
* ~~Add in the switching BETWEEN day and night (450 min)~~
* ~~Implement incremental addition of npcs(60min)~~
* TOTAL ESTIMATED TIME: 28 HR (1680 min) 

#### Week 4 [8/7-8/11] // [friends / enemies + karma. polish. Ship??]
* [goals for the week, should be finishing all core gameplay]
* [TOTAL AVAILABLE TIME] = 30 hours(1800 min)
* ~~Implement the change between friends and enemies [13HR(780min)]~~
* ~~Add in the karma bar art~~
* ~~Add in character animations~~
* ~~Add in the rest of the npcs and obstacles and control the spawning[9HR(540min)]~~
* ~~Add in Main Menu: Play Button, High Score Button (30 min)~~



#### Week 5 [8/14-8/18] // polish polish polish
_starting the polish_
* [goals for the week] 
* Polish, debug, check over stuff [no idea how long this is going to take]
* ship
* ~~Game Over Screen (180 min)~~
* ~~Pause Screen (300 min)~~
* [EXTRA FEATURE TIME]


#### Week 6 [8/21-8/25]
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]
* polish
* items


[Back to top ^](#)
