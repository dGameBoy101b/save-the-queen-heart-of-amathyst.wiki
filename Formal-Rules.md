# Objectives

1. Rescue your queen from the enemy castle ([[Codex#page-1]])
2. Escort your queen back to your castle ([[Codex#page-1]])
3. Destroy the enemy castle ([[Codex#page-2]])

# Setup

## Starting Army

Both players start with 21 units in their castle of the following composition. ([[Codex#page-1]])

| Quantity | Unit |
| --- | --- |
| 10 | Soldiers |
| 3 | Mages |
| 3 | Horse Riders |
| 3 | Archers |
| 2 | Healers |

## Deciding First Turn

To decide who gets the first turn both players may each roll a six sided die and the player with the highest result goes first. Ties should be rerolled until a clear victor is decided. ([[Formal-Rules#first-turn-roll-off]])

# On Your Turn
On your turn each of your units may:
- take an action (usually an attack)
- and/or move ([[Chapter-2-Ehlly-vs-Dahlia-Game#part-4]], [[Chapter-2-Ehlly-vs-Dahlia-Game#part-7]])

# Promotion

If able, units promote when they accumulate 20 proficiency points. ([[Codex#page-1]])  
When units promote, their health is restored to their new maximum. ([[Codex#page-3]])  
Each unit gains proficiency points through the following triggers:

- +1 for every turn spent outside the castle ([[Codex#page-1]])
- +2 for each killed enemy unit ([[Codex#page-2]])

# Movement

When a unit moves, it may move a number of squares ([[Chapter-2-Ehlly-vs-Dahlia-Game#part-4]]) up to it's speed. ([[Formal-Rules#movement-speed]])  
Each step must be to an orthogonally adjacent unoccupied square. ([[Formal-Rules#movement-restrictions]])  
Some terrain types cost an extra square of movement to step into. ([[Codex#page-2]])  
Other terrain types cannot be stepped into at all. ([[Formal-Rules#castle-walls]])

# Attacks

When a unit attacks an opposing unit, players roll a six sided dice each. ([[Codex#page-2]])  
The player who rolls the highest, deals damage to the opposing unit. ([[Codex#page-2]])  
If players roll the same number, no damage is dealt to either player's unit. ([[Formal-Rules#Dice-Roll-Ties]])

- +2 to all damage dealt or healed if ally queen has been rescued ([[Codex#page-2]])

# Health

Every unit has maximum health as detailed in its stat block.
Attacks from enemy units will reduce this health.
Heals from ally units with restore this health.
When a unit is reduced to 0 health, it is permanently removed from play. ([[Codex#page-2]])

# Units
## Soldier

Health: 15 ([[Codex#page-3]])  
Speed: ?  
Promotes to [General](#general) ([[Codex#page-2]])

**Melee Attack**  
Range: 1?  
Damage: 3 ([[Codex#page-3]])

## General

Health: 23 ([[Codex#page-3]])  
Speed: ?

**Melee Attack**  
Range: 1?  
Damage: 5 ([[Codex#page-3]])

## Mage

Health: 9 ([[Codex#page-3]])  
Speed: ?  
Promotes to [Grandmaster](#grandmaster) ([[Codex#page-2]])

**Ranged Attack**  
Range: ?  
Damage: 3 ([[Codex#page-3]])  
+2 Damage to [Horse Rider](#horse-rider) and [Royal Knight](#royal-knight) ([[Codex#page-3]])

## Grandmaster

Health: 15 ([[Codex#page-3]])  
Speed: ?

**Ranged Attack**  
Range: ?  
Damage: 5 ([[Codex#page-3]])  
+2 Damage to [Horse Rider](#horse-rider) and [Royal Knight](#royal-knight) ([[Codex#page-3]])

## Horse Rider

Health: 10 ([[Codex#page-3]])  
Speed: ?  
Promotes to [Royal Knight](#royal-knight) ([[Codex#page-2]])

**Melee Attack**  
Range: 1?  
Damage: 3 ([[Codex#page-3]])  
+2 Damage to [Archer](#archer) and [Sniper](#sniper) ([[Codex#page-3]])

## Royal Knight

Health: 17 ([[Codex#page-3]])  
Speed: ?

**Melee Attack**  
Range: 1?  
Damage: 5 ([[Codex#page-3]])  
+2 Damage to [Archer](#archer) and [Sniper](#sniper) ([[Codex#page-3]])

## Archer

Health: 10 ([[Codex#page-3]])  
Speed: ?  
Promotes to [Sniper](#sniper) ([[Codex#page-2]])

**Ranged Attack**  
Range: ?  
Damage: 3 ([[Codex#page-3]])  
+2 Damage to [Mage](#mage) and [Grandmaster](#grandmaster) ([[Codex#page-3]])

## Sniper

Health: 15 ([[Codex#page-3]])  
Speed: ?

**Ranged Attack**  
Range: ?  
Damage: 5 ([[Codex#page-3]])  
+2 Damage to [Mage](#mage) and [Grandmaster](#grandmaster) ([[Codex#page-3]])

## Healer

Health: 5 ([[Codex#page-3]])  
Speed: ?  
Promotes to [Doctor](#doctor) ([[Codex#page-2]])

**Ranged Heal**  
Range: ?  
Heal: 3 ([[Codex#page-3]])

## Doctor

Health: 8 ([[Codex#page-3]])  
Speed: ?

**Ranged Heal**  
Range: ?  
Heal: 5 ([[Codex#page-3]])

# Assumptions

## First Turn Roll Off

Making the decision of who gets the first turn a luck competition using dice makes it fair and primes players on how to decide the victor in battles with the exception of handling ties since neither player could considered the initiator of this contest.

## Movement Speed

Without a maximum movement range a number of core strategic challenges are trivialised:
- manoeuvring around enemy units
- escorting the queen back to your castle once rescued
- positioning units in advantageous locations to launch an attack
So there must be a limit to the distance any unit can move for the sake of balance.

## Movement Restrictions

Stepping to adjacent unoccupied squares is a pretty standard constraint for grid based movement.
Diagonal steps are disallowed to make defensive lines more effective at blocking enemy movements and thus encouraging players to either engage in direct battle to take down these defensive line or attempt to flank around them.

Moving through ally units may be allowed in future iterations if rearranging unit formations becomes too costly of an endeavour due to the existing occupancy restriction. However, units can never be allowed to end their movement in the same square as that would create too many complications around selecting units and the capacity of each square.

## Castle Walls

When Dahlia barricades all her units in her castle in chapter 2 ([[Chapter-2-Ehlly-vs-Dahlia-Game#part-8]]), Ehlly reveals that only mages and archers can attack units on opposite sides of the castle's walls ([[Chapter-2-Ehlly-vs-Dahlia-Game#part-9]]) since those units have ranged attacks ([[Chapter-2-Ehlly-vs-Dahlia-Game#part-10]]). This implies that melee (i.e. non-ranged) attacks cannot penetrate the castle walls and, by extension, units cannot move past castle walls either to get in melee range.

## Dice Roll Ties 

No tie breaker is explicitly mentioned, however [[Codex#page-2]] only mentions when one dice roll beats another, thus implying that nothing happens when the rolls are equal.