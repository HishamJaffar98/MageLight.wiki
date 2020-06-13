# Welcome to the MageLight wiki!
***
MageLight is a lane defense game that uses the concepts of strategic buffs and debuffs and pins wizards against the rampant beasts of MageLight (*which is also the name of the world the game is set in*).

# Game Design Document
***
## Mantra
An auto lane defense game that borrows minor concepts of buffs and debuffs used in RTS games. 

## Genre
- Lane Defense
- Strategy

## Theme
- Magic
- Overall light-heartedness

## Player Experience
- Strategic thinking
- Progressive Learning

## Mechanics Summary
Players will place different wizard/witch defenders to defend their base against the attackers. Certain wizard types will be super effective against certain monsters. 

## Features
1. Defenders
   - 6 Types of Defenders
     - Basic Wizard (***No Special Ability***)
     - Alchemist (***Resource spawner***)
     - Knight (***Very high defense. Acts as a wall to block enemies***)
     - Fire Wizard (***Has the ability to cause burn on ice-based enemy types***)
     - Ice Wizard (***Has the ability to cause Freeze on fire-based enemy types***)
     - Time Archer (***Slows down a certain type of enemy***)
   - Defender Placement
   - Animation (Idle, Attack, Hit Feedback)
   - Cost
   - Damage Per Second
   - Health
2. Attackers
   - 6 types of Defenders
     - Slow-paced DPS enemy (***A high damage, slow-speed DPS enemy***)
     - Fast-paced DPS enemy (***A low damage, high-speed DPS enemy***)
     - Immune against wall enemy (***Ignores the knight***) 
     - Flying-type enemy (***Cannot be attacked until slowed down using the time archer***)
     - Fire-type enemy (***Has a chance to cause burn on any attacker in the playing field which leads to loss of 30 health per second along with base damage caused by fire-type enemy***) 
     - Ice-type enemy (***Has a chance to cause freeze on any attacker in the playing field which leads to lose of 15 health per second along with base damage caused by the ice-type enemy and slows the enemy down***) 
   - Animation (Move, Attack, Special maneuver (***invisibility, fly***), burn, freeze, projectile, resource spawn for Alchemist)

3. Buffs and Debuffs
   - Fire wizard X Ice-type enemy = +25 damage against enemy
   - Ice wizard X Fire-type enemy = +15 damage against enemy
   - Time archer X Flying-type enemy = Slows them down and allows other defenders to finish the enemy off.
   - Immune against wall enemy X Knight = Ignores defense and goes past them 
   - Fire-type enemy X Any defender = Chance to cause burn (***+30 additional damage caused per shot***)
   - Ice-type enemy X Any defender =  Chance to cause freeze (***+15 additional damage caused per shot and slows down the defender as well***)
   - Flying-type enemy(***when flying***) X Any defender (***other than time-archer***) = Immune against all defenses if flying
   - Flying-type enemy(***When slowed down***) X Any defender =  Takes normal damage

4. UI
   - Base Points
   - Resource counter
   - Level Countdown timer
   - Defender bar (***To select defender to place***)
   - Defender Stats

5. Waves
   - Randomized Enemy types per Wave. 
   - Randomized Spawn time using Enemy Spawner
   - Each lane has a Specific enemy Spawner

6. Music
   - Special Song unlocks at the end of the game.

## Assets Used
1. Animations
   1. 




