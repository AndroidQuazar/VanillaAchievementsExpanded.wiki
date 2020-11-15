**If a tracker has "Inherits from..." in the title, it means you can use whatever fields are provided in the "Parent" tracker.**

## AnimalBondedTracker  
**Fields**  
`kindDef` the PawnKindDef of the animal being bonded.  
`count` the number of animals that need to bond in order to unlock the achievement.  

**Additional Notes**  
If no `kindDef` is specified, any animal being bonded will count  

## BuildingTracker
**Fields**  
`def` the ThingDef building being built.  
`madeFrom` the stuff ThingDef it is being made from.  
`count` the number of times it needs to be built in order to unlock this achievement.  

**Additional Notes**  
If no `def` is specified, any building will count.  
If no `madeFrom` is specified, any stuff will count (including buildings with no stuff)

## ShipBuildingTracker (Inherits from BuildingTracker)
_No fields required for this tracker, and no fields from BuildingTracker will be used or checked._

**AdditionalNotes**  
This tracker is solely made to track the completion of building an end game Ship so there is probably no reason to use this as it is already included in an achievement provided by this mod.  

## DevModeTracker
**Fields**  
`value` the value DevMode is being set to

**Additional Notes**  
This tracker is only for tracking if devMode has been toggled on / off, which this mod already does.

## HediffDeathTracker
**Fields**  
`def` the HediffDef that caused the pawn's death.  
`count` the number of times a pawn needs to die under this specific hediff in order for it to unlock this achievement.

**Additional Notes**  
If no `def` is specified, it will count for all HediffDefs.

## HediffTracker
**Fields**  
`def` the HediffDef applied to a pawn.  
`count` the number of times the HediffDef will need to be applied for this achievement to be unlocked.

**Additional Notes**  
If no `def` is specified, any HediffDef will be counted.  

## MultiHediffTracker (Inherits HediffTracker)
**Fields**  
`defs` the HediffDefs being tracked.  
count -> There is no count field, however `defs` is a dictionary meaning it takes in 2 inputs. The second input is the count.

eg.
```xml
<defs>
    <li>
        <key>WoundInfection</key>
        <value>3</value>
    </li>
</defs>
```
This would translate to "Have a pawn gain WoundInfection 3 times"

**Additional Notes**  
HediffTracker fields are there, but are not applicable for this tracker. It won't throw an error if you include them but they won't be checked / counted.

## ImmunityHediffTracker
**Fields**  
`def` the HediffDef being checked while gaining immunity.  
`count` the severity of the hediff needed upon gaining immunity for this achievement to be unlocked.

**Additional Notes**  
If no `def` is specified, any hediff will count.

## IncidentTracker
**Fields**  
`def` the IncidentDef being tracked.  
`count` the number of times this Incident must trigger in order for this achievement to be unlocked.  

**Additional Notes**  
If no `def` is specified, any Incident will count

## IncidentSeasonalTracker (inherits IncidentTracker)
**Fields**  
`allowedSeasons` the Seasons this incident must occur in for it to be counted.

_Inherited Fields_  
`def` the IncidentDef being tracked.  
`count` the number of times this Incident must trigger in order for this achievement to be unlocked. 

**Additional Notes**  
If no `def` is specified, any Incident will count.

## ItemTracker
**Fields**  
`def` the ThingDef of the item being tracked.  
`count` the number of this item you need in your colony for this achievement to be unlocked.

**Additional Notes**  
`def` is required. This tracker is checked every 2000 ticks to track item counts in the colony.

## ItemCraftTracker
**Fields**  
`def` the ThingDef of the item being crafted.  
`madeFrom` the ThingDef of the Stuff of the `def`.  
`quality` the minimum Quality of the item being crafted.  
`count` the number of times this item needs to be crafted in order for this achievement to be unlocked.  

**Additional Notes**  
If no `def` is specified, any item will count.  
If no `madeFrom` is specified, any (or if none present) stuff will count.  
If no `Quality` is specified, any will count. Qualities that are higher than what you put will also count.

## KillTracker
**Fields**  
`kindDef` the PawnKindDef of the pawn being killed.  
`raceDef` the ThingDef (race) of the pawn being killed.  
`factionDefs` the factions the pawn being killed must belong to in order to count.  
`instigatorFactionDefs` the factions the instigator (pawn / object doing the killing) must belong to in order to count.  
`count` the number of kills given the other checks are true in order for this achievement to count.  

**Additional Notes**  
`kindDef` and `raceDef` are interchangeable. Use whichever one is more appropriate.  
If no `kindDef` is specified, it will then check `raceDef`.  
If no `raceDef` is specified and no `kindDef` was specified either, all kills will count given faction fields match.  
If no `factionDefs` are specified, all factions will count.  
If no `instigatorFactionDefs` are specified, kills from any faction will count. (Not recommended, raiders will bloat the count).  

## BondedAnimalOnFireTracker (Inherits from KillTracker)
_Inherited Fields_
`kindDef` the PawnKindDef of the pawn being killed.  
`raceDef` the ThingDef (race) of the pawn being killed.  
`factionDefs` the factions the pawn being killed must belong to in order to count.  
`instigatorFactionDefs` the factions the instigator (pawn / object doing the killing) must belong to in order to count.  
`count` the number of kills given the other checks are true in order for this achievement to count.  

**Additional Notes**  
Same functionality as KillTracker except the pawn being killed must have a bond and also be on fire.  
No additional fields included.  

## MentalBreakTracker
**Fields**  
`def` the MentalBreakDef being triggered by a pawn.   
`count` the number of times a Mental Break must occur in order for this achievement to unlock.  
`consecutive` the number of pawns that need to be under this Mental Break in order for this achievement to unlock.  

**Additional Notes**  
If no `def` is included, it will count all Mental Breaks.  
`count` and `consecutive` are not mutually exclusive. You can have a card like: "Have 3 pawns HidingInRoom 5 times total."   

## MoodTracker
**Fields**  
`mood` the MoodRating being compared.  Options: Below, Equal, Above.  
`average` the average of the colony being tracked.  

**Additional Notes**  
Use `mood` to determine whether you want to track having _less than, equal to, or greater than_ the `average`.   
`mood` is not optional and must be included in order for this Tracker to work properly.  

## QuestTracker
**Fields**  
`def` the QuestScriptDef being tracked.  
`outcome` the Quest outcome required in order for this to be counted. Options: Unknown, Success, Fail, InvalidPreAcceptance.  
`count` the number of times the quest will need to occur in order for this achievement to unlock.  

**Additional Notes**  
If `def` is null, any QuestScriptDef will be counted.  
`outcome` is not optional and must be included. It must also match directly to the quest's outcome in order to be counted.  

## RaceDefTracker and KindDefTracker
`raceDefs` the ThingDefs (race of the Pawn) being tracked. (Exclusive to RaceDefTracker)
`kindDefs` the PawnKindDefs being tracked.  (Exclusive to KindDefTracker)
`requireAll` (true / false) whether all PawnKindDefs in `kindDefs` are required or if only one in the Dictionary must be satisfied for this achievement to be unlocked.  

**Additional Notes**  
`raceDefs` is not optional and must be included if using RaceDefTracker. `raceDefs` is a Dictionary and has 2 entries.
`kindDefs` is not optional and must be included if using KindDeftracker. `kindDefs` is a Dictionary and has 2 entries.
These trackers are similar in nature and just track a Pawn joining the colony in 2 different ways. Some pawns have multiple PawnKinds
and thus it is easier to track the race (like humans).

Dictionary example for `kindDefs`, same logic applies to `raceDefs`.
```xml
<kindDefs>
    <li>
        <key>Pig</key>
        <value>5</value>
    </li>
    <li>
        <key>Goose</key>
        <value>5</value>
    </lie>
</kindDefs>
```
This translates to "Have 5 Pigs and/or 5 Geese."  
If `requireAll` is set to true, all PawnKindDefs specified must reach their count in order for this achievement to be unlocked. 
> "Have 5 Pigs and 5 Geese" 
If `requireAll` is set to false, any PawnKindDef reaching their count will unlock this achievement.  
> "Have 5 Pigs or 5 Geese."

## RecordEventTracker
**Fields**  
`def` the RecordDef being tracked.  
`count` the count the RecordDef value must be equal or greater than.  
`total` (true / false) counts RecordDef values across the entire colony and not just a single pawn.  

**Additional Notes**  
`def` is not optional and must be included.  
This tracker is for tracking RecordDefs that are event based. These are records that increment and count the number of times something has happened.

## RecordTimeTracker  
**Fields**  
`def` the RecordDef being tracked.  
`count` the count the RecordDef value must be equal or greater than.  
`total` (true / false) counts RecordDef values across the entire colony and not just a single pawn.  

**Additional Notes**  
`def` is not optional and must be included.  
This tracker is for tracking RecordDefs that are time based. These are records that increment over the duration of the game such as time spent playing on your colony or the amount of time a pawn has spent in bed.  

## ResearchTracker  
**Fields**  
`def` the ResearchProjectDef being tracked upon the finishing of a project.  
`tech` the TechLevel of all projects that must be finished in order for this achievement to unlock.  
`coreModsOnly` (true / false) whether ResearchProjectDefs being checked for total TechLevel unlocked need to be Vanilla or require ResearchProjectDefs from mods.  

**Additional Notes**  
If `def` is not included, any ResearchProjectDef will count.  
If `tech` is included, it will only unlock when all ResearchProjectDefs of that TechLevel have been unlocked.  
If `coreModsOnly` is set to true, it will only care if **Vanilla** (base game and Royalty DLC) ResearchProjectDefs are completely unlocked. This only applies to complete TechLevel unlocking.  

I do not recommend including both `def` and `tech` as the achievement can become unobtainable if a player unlocks all ResearchProjectDefs of that TechLevel but didn't unlock the ResearchProjectDef specified by `def` last. You should only use one or the other.  

## SettlementDefeatTracker
**Fields**  
`def` the FactionDef the Settlement being destroyed needs to be in order to be counted.  
`count` the total number of settlements defeated in order for this achievement to be unlocked.  

**Additional Notes**  
If `def` is not included it will count any settlement being destroyed.  

## SkillTracker
**Fields**  
`def` the SkillDef being tracked.  
`level` the level the SkillDef needs to be in order to be counted.  
`count` the number of times the SkillDef needs to reach `level` in order for this achievement to be unlocked. (Defaults to 1)  

**Additional Notes**  
If `def` is not included any SkillDef will count.  

## TimeTracker
**Fields**  
`ticksPassed` the number of ticks that need to pass in order for this achievement to be unlocked.  
`gameTime` (true / false) whether to count ticks while the game is paused (gameTime = false) or only count ticks while playing and game state is unpaused (gameTime = true).  

**Additional Notes**  
`gameTime` defaults to true.  
This tracker is solely for tracking time played. How you want to track that time is up to you.  

## TraderTracker  
**Fields**  
`def` the ThingDef needed to be traded in order to count.  
`count` the amount of ThingDefs needed to be traded in order for this achievement to unlock.  
`worth` the total networth of the items being traded during this transation for this achievement to unlock.  
`singleTransaction` (true / false) require `count` and `worth` to be satisfied in a single transaction.  

**Additional Notes**  
If no `def` is included, everything traded will count.  
`count` default is 1.  
`worth` is optional.  

## WealthTracker
**Fields**  
`count` total wealth accumulated by the Colony in order for this achievement to unlock.  

**Additional Notes**  
This tracker counts wealth across the entire colony, meaning it will unlock if one Map of the player satisfies the condition.  