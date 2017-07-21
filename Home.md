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
You are an egg trapped in a mysterious world in which day and night switches randomly, and with this switch your friends become your enemies and vice versa. The goal of my game is to survive as long as you can while dodging the obstacles and enemies and making friends. 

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
* Option(pause) Screen: a start over button, music/sound effect on and off selection, return to main menu button. 
* (After MPV) Main Menu: background, start button, view high score, (collection). 
* (After after MPV) A collection screen where information about all of the npcs and obstacles (and items) are stored. 
//loss

#### Controls/Input
Two buttons on the bottom of the screen: shoot(bottom left) and jump(bottom right), when tapped, player will perform the respective actions. //how it moves

#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
  * Player??
  * friend
  * enemy 
// plus all scenes that have corresponding classes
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
* enemies


#### Week 1
_planing your game_
* [goals for the week]

#### Week 2
_finishing a playable build_
* [goals for the week, should be finishing a playable game][Basically make the game without the switching]
* Set up initial game screen: add player sprite, background
* Set up the physics
* Add player mechanics: jump button and shoot button
* Add score(1 second = 1 point)
* Implement the scrolling ground
* Add one type of obstacles and set up the correction interaction.
* Add one friend and one enemy and set up the correct interaction with player.
* Add spawning of obstacles. //
* Add spawning of friends and enemies. //

#### Week 3 //MVP ++ Main menu
* [goals for the week]
* Add the switching from day to night(in regular time interval)
* Add in the random switching
* Add in the switching BETWEEN day and night 

#### Week 4 // friends / enemies + karma. polish. Ship??
* [goals for the week, should be finishing all core gameplay]
* 

#### Week 5 // polish polish polish
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)
