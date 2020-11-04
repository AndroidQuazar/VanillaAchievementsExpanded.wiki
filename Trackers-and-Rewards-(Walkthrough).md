**This part requires at least some knowledge of C#**

Adding your own Trackers takes this mod up to a whole new level. You can track whatever you want allowing you to come up with wacky and new achievements to match your mod. There is a lot going on behind the scenes and it can be a bit overwhelming if you're not great with inheritance.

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

Alternatively you can override `AttachToLongTick` which will call the anonymous method every 2000 ticks (or long tick). This is useful for cards that need to be checked periodically, rather than checking on some event trigger.

The other part you need to know about is the `Trigger` method, which you will call in either your patch method or in `AttachToLongTick`. This is consistent for all Trackers and will be where you add your logic for whether the card it belongs to should be unlocked or not.

## Parameters in Trigger event
The additional Tracker classes add a parameter who's type you can specify. 
For example:
