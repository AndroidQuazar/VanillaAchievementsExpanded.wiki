# Modding with Vanilla Achievements Expanded  
If you are looking to add your own achievements for some mod you made, it's a pretty simple process. 

First, **if you want to make Achievements for your mod without a hard dependency**, you can either...

Download off nuget or grab the .dll off master branch and include it in your Assemblies folder. I'll be sure to message you guys if there are any serious updates so you can update in time as well. This is so you don't have broken references if a player loads your mod without Vanilla Achievements Expanded. 

Or you can use PatchOperations to add the achievement defs only if AchievementsExpanded is loaded as well. 

Just make sure you let your users know that this mod should be loaded before your mod if they do decide to use Achievements Expanded. If you do not have the .dll in your mod and you don't use PatchOperations to add the defs conditionally, your users will have to have Vanilla Achievements Expanded in the mod list.

There is really only 1 restriction you as a modder will have and that is your knowledge of C#. If you don't know C# and only wish to make additional achievements via XML, you will be restricted to the various Trackers and reward categories I have made. If you do know C# or are willing to learn, then you are free to create whatever trackers and rewards you'd like. Both are listed down below.


## XML

The XML side of things is very straight forward, all you need is an AchievementDef. This will generate the appropriate AchievementCard on start up.

```xml
<AchievementsExpanded.AchievementDef>
	<defName></defName>
	<label></label>
	<description></description>
		
	<tracker Class=""></tracker>
	
	<texPath></texPath>
	<points></points>
</AchievementsExpanded.AchievementDef>
```

This is what the general AchievementDef looks like. It has your generic def, label, and description that accompanies every RimWorld Def, as well as 3 additional fields that you must include.

### tracker
This one right here is by far the most important one. Without this, your save won't even load up. The game needs to know what Tracker you are using, and what that class is. For a list of Trackers you can use, either look at the source code under _Source/AchievementsExpanded/AchievementsExpanded/Tracker_, look at some examples in the various xml files of the AchievementDefs provided from this mod, or read the list [here](https://github.com/AndroidQuazar/VanillaAchievementsExpanded/wiki/Available-Trackers-for-XML). 

Each tracker will have its own fields to fill out. This is because each tracker is looking at different things to determine whether it will unlock, count up, or do nothing, so it helps to at least understand a little C# if you want to take a deeper look on what fields you can opt out of, and what that will do to determining if it will unlock. For example on some trackers if you don't put in a def it will count up / unlock for _any_ def. 

### texPath
Texture path of icon that will be displayed on the AchievementCard. Pretty straight forward.

### points
Total points awarded should the player unlock this card

There are 2 optional fields you can specify as well, if you choose to deviate away from the default.

### bgtexPath
Background texture path, defaults to the vanilla gizmo background (blue box with slight shine)

### tab
AchievementTab your achievement will go under. More information about achievement tabs below.

**Your AchievementDef should look something like this:**
```xml
<AchievementsExpanded.AchievementDef>
	<defName>theArchitect</defName>
	<label>The Architect</label>
	<description>Build 1000 Walls</description>
	
	<tracker Class="AchievementsExpanded.BuildingTracker">
		<def>Wall</def>
		<count>1000</count>
	</tracker>
	
	<texPath>Achievements/TheArchitect</texPath>
	<points>10</points>
</AchievementsExpanded.AchievementDef>
```

### AchievementTab
Sort of like a new ResearchTabDef, except this is much more straight forward. Just create an AchievementTabDef with a unique defName and a good label (will be displayed on the tab). That's it. It will look something like this:
```xml
<AchievementsExpanded.AchievementTabDef>
	<defName>Main</defName>
	<label>Main</label>
</AchievementsExpanded.AchievementTabDef>
```
I recommend creating your own AchievementTab if you plan to add a lot of achievements, or if you have multiple mods you want categorized under a specific tab.

[Trackers and Rewards C# Walkthrough](https://github.com/AndroidQuazar/VanillaAchievementsExpanded/wiki/Trackers-and-Rewards-(Walkthrough))