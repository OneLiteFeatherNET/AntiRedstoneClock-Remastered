---
description: "Confirm that redstone is behind your server lag with spark, then find, report or stop the clocks AntiRedstoneClock-Remastered detects."
---

# Find and stop redstone lag on your server

Confirm that redstone is the cause of the lag, find the clocks behind it, and decide what
happens to each one.

**Before you start:** you need operator rights on the server and the
[spark](https://spark.lucko.me/) profiler. Paper 1.21 and newer ship spark built in; on older
versions install it as a plugin. This plugin does not profile anything.

1. Confirm that the lag is redstone. While the lag is happening, start a profile:

   ```
   /spark profiler start
   ```

   Let it run for a few minutes, then stop it. spark shows the result:

   ```
   /spark profiler stop
   ```

   Look at what takes the most time. Redstone is the likely cause when components such as
   pistons, hoppers, observers, repeaters or redstone dust appear high in the profile, or when
   block updates do. If none of them do, the lag has another cause. Stop here and read the
   closing note below.

2. Install the plugin and let it watch your world. The
   [detection tutorial](../tutorial/detect-your-first-clock.md) walks through the installation
   and shows how to check that a clock is detected in a world the plugin watches. Let the plugin
   run on the server while players are online, so it sees the redstone that causes the lag.

3. List the blocks the plugin is watching:

   ```
   /arcm display
   ```

   The command pages through the blocks currently under observation, and `/arcm display 2`
   opens the next page. Detected clocks are also reported through the notifications you have
   set up, for example [notify staff in game](notify-staff-in-game.md) or
   [send alerts to Discord](send-alerts-to-discord.md). Go to the coordinates you find and
   compare them with the profile.

4. Decide what happens to each detected clock. Pick the option that fits the build:

   - Report clocks and leave the blocks in place:
     [Report clocks without breaking them](report-clocks-without-breaking-them.md).
   - Allow clocks in one farm or district and keep detecting everywhere else:
     [Allow redstone clocks in a region](allow-redstone-clocks-in-a-region.md).
   - Stop the plugin from touching a whole world:
     [Exclude a world from detection](exclude-a-world-from-detection.md).
   - Catch slow clocks, or leave fast farms alone:
     [Tune how quickly a clock is detected](tune-how-quickly-a-clock-is-detected.md).

## Check it worked

Run the spark profile again under similar load, and compare it with the first one. The
redstone entries should be smaller, or gone if the clocks were removed.

## If the profile does not point at redstone

This plugin will not fix the lag. It removes or reports redstone clocks and nothing else, so a
server whose lag comes from entities, chunks or plugins keeps that lag. See
[Scope and non-goals](../explanation/scope-and-non-goals.md).
