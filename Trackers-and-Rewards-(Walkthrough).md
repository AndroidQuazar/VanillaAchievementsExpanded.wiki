**This part requires at least some knowledge of C#**

Adding your own Trackers takes this mod up to a whole new level. You can track whatever you want allowing you to come up with wacky and new achievements to match your mod. There is a lot going on behind the scenes and it can be a bit overwhelming if you're not great with inheritance.

## Getting Started
If you plan on adding onto Achievements Expanded with your own trackers, first you have to reference the proper assembly file. You can download or clone the repository and reference the .dll there, or you can pull Vanilla Achievements Expanded off nuget. You will need to include AchievementsExpanded.dll inside your Assemblies folder if you don't want to have a hard dependency. So make sure you turn Copy Local to true in your references. You can find this by going into your project in Visual Studio, go to References -> AchievementsExpanded -> right click and select Properties -> set Copy Local to true. If you don't, your mod will need a hard dependency on this mod.

There are multiple Tracker base classes however the variations are to allow for multiple Types used in the event trigger. (0 passed in up to 3)
I highly recommend at the very least looking at `TrackerBase` to get a better understanding of what each Tracker will implement. Each additional Tracker class just expands on how many arguments can be passed into `Trigger`, and that class is well documented.

## Tracker Basics
Each tracker will either need a harmony patch specified or an `AttachToLongTick` Func.

**Implementing harmony patch in Tracker:**  
You could do this separate to the Tracker but it was just a lot easier for me to handle it this way.
`MethodHook` is the original method to be patched, `PatchMethod` is your method the harmony patch will point to, and `PatchType` is the harmony patch type that will be applied. For example...

```csharp
public override MethodInfo MethodHook => AccessTools.Method(typeof(MentalBreaker), nameof(MentalBreaker.TryDoRandomMoodCausedMentalBreak));
public override MethodInfo PatchMethod => AccessTools.Method(typeof(AchievementHarmony), nameof(AchievementHarmony.MentalBreakTriggered));
public override PatchType PatchType => PatchType.Transpiler;
```

You don't _have_ to override PatchType as it defaults to PatchType.Postfix, but if you'd like to use Prefix, Transpiler, Finalizer, or Reverse then you'll need to specify that.

Alternatively you can override `AttachToLongTick` which will be called every 2000 ticks (or long tick). This is useful for cards that need to be checked periodically, rather than checking on some event trigger.

The other part you need to know about is the `Trigger` method, which you will call in either your patch method or in `AttachToLongTick`. This is consistent for all Trackers and will be where you add your logic for whether the card it belongs to should be unlocked or not.

## Parameters in Trigger event
The additional Tracker classes add a parameter who's type you can specify. 
For example:

If you wanted to have 2 parameters passed in to your Trigger event called from whatever patched method you make, you could do something like this

```csharp
public class KillTracker : Tracker2<Pawn, DamageInfo?>
```

where Tracker = 1 parameter, Tracker2 = 2 parameters, and Tracker3 = 3 parameters. Doing it this way just allows me to force you the modder to specifically have the `Trigger` method as a certain way, so I know what you (and I) will be calling in other parts of the project.

## How it Works
So as far as the Tracker goes the general line of events is:
- You put a patch on some method that would otherwise indicate an event is happening that is relevant to the Tracker.
- That method from vanilla rimworld gets called (like Pawn.Kill for the KillTracker)
- You call all Tracker triggers relevant to that patch:  
### Postfix from KillTracker 
```csharp
public static void KillPawn(DamageInfo? dinfo, Pawn __instance, Hediff exactCulprit = null)
{
       foreach(var card in AchievementPointManager.GetCards<KillTracker>())
       {
              if ((card.tracker as KillTracker).Trigger(__instance, dinfo))
              {
                     card.UnlockCard();
              }
       }
}
```
- You then check inside your `Trigger` event and determine whether the card should unlock. For example in the KillTracker I have a counter that increments if the `PawnKindDef` or `ThingDef` (race) matches what was inputted on the achievement card (defined in AchievementDef remember?), the faction list is empty or contains the faction of the pawn being killed, the instigator faction list is empty or contains the faction of the instigator (what's killing this pawn). If these are satisfied it will count up. When the total count matches the count inputted into the achievement card, that card will unlock.

And that's it. The trackers can seem intimidating but it's a very simple process and once you get your first one down the rest are easy. The same process is true for AttachToLongTick other than that you'll just call Trigger (or whatever other method you wanna call I suppose) which means you'll just check some condition or stat every 2000 ticks. Useful for say tracking total items in the colony, wealth, time, etc.

## Performance
It's important you follow the same pattern of what I wrote for the Trackers unless you know what you're doing, otherwise you could easily ruin performance. The AchievementCards and associated Trackers are generated and stored in a very specific way so that performance is optimal. I put documentation in for many of the classes so feel free to take a look to see what is available. AchievementHarmony is a good place to start for examples of PatchMethods.


**If you have additional questions or need help because I didn't explain it well enough, drop by the Vanilla Expanded, RimWorld, or Starflight Creative discord server and ping me. I hang out in those 3 and am open to any questions.**