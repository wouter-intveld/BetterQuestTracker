# BetterQuestTracker

A quest tracker for the World of Warcraft Forever beta, which runs the Retail
addon API. It replaces Blizzard's objective tracker with one that sorts your
quests nearest first and can show only those for the zone you are in.

## Install

Put this folder in `_forever_/Interface/AddOns/BetterQuestTracker` and
restart the game. A `/reload` does not pick up changes to the `.toc` file.

## What it does

- Shows your quests grouped under the zone headers from your quest log. Click
  the filter icon in the header to show only quests for your current zone, and
  again to show all. The icon is grey while all quests show, the default.
- Sorts quests by distance, nearest first. The tracker checks every 2 seconds,
  except while the mouse is over it, and only redraws when the order changes. Optionally, quests that are ready
  to turn in move to the bottom of their zone (off by default).
- Follows the checkboxes in the quest log. Uncheck a quest there and it leaves
  the tracker.
- Optionally unchecks quests that are 3 or more levels above you: those in
  your log when you turn it on or change the threshold, and new ones as you
  accept them. This is off by default; turn it on in the settings, where the
  threshold is configurable too. When you level up, or turn the option off,
  the addon checks those quests again; other characters follow at login. While the option is on, the skull icon in
  the header shows or hides those quests in the tracker; it turns grey while
  they show.
- Optionally shows the tracker only on mouseover. A keybind (in the settings
  or Key Bindings > AddOns) or `/bqt toggle` shows and hides it, and it can
  collapse by itself inside dungeons, raids and battlegrounds.
- Optionally accepts quests as soon as the quest giver offers them, and turns
  in finished ones, always or only while you hold Shift, Alt or Ctrl. When set
  to always, hold Shift to pause both, for example to reach a quest giver's
  other options. Turn-in stops when you have to pick a reward or pay gold, and
  repeatable quests are left to you. Both are off by default.
- Shows quests offered by an item or area, and quests you can hand in from
  anywhere, at the top of the list. Click one to open it, or right-click to
  dismiss it. A new one expands a collapsed tracker, and is announced in chat while the tracker is hidden or
  only shows on mouseover.
- Shows the time remaining under timed quests, counting down every second.
  The timer stays visible when you collapse the quest's objectives.
- Adds a button left of each quest that has a usable quest item. The button
  shows the item's cooldown and charges.
- Shows a tooltip on hover with the quest text, objective progress, and the
  progress of party members.
- Colours the quest level by difficulty, the same way the quest log does.
- Optionally draws a background behind the list, in a colour and opacity you
  pick.
- Lists recipes you track in the profession window below your quests, with
  each reagent as "in bags/needed", green once you carry enough. Turn it off
  in the settings.

Blizzard's tracker stays hidden while the addon is loaded. Disable the addon to
get it back.

When the durability figure (the armor icon that appears when gear is damaged)
overlaps the locked tracker, the tracker moves down below it and returns once
the figure hides. The saved position does not change.

## Mouse

On a quest:

| Click        | Action                                                   |
| ------------ | -------------------------------------------------------- |
| Left         | Set or remove the waypoint arrow                         |
| Shift + left | Remove from the tracker, or link it while typing in chat |
| Ctrl + left  | Show or close the quest details window                   |
| Right        | Quest options: waypoint, details, share, remove, abandon |
| Middle       | Collapse or expand the quest's objectives                |

Drag the quest details window to move it; it reopens where you left it.

On a zone heading, middle-click collapses or expands the whole zone.

On a recipe, left-click opens it in the profession window, shift-click
removes it from the tracker, and right-click shows the recipe options.

In the header, from left to right: the padlock unlocks the tracker, the skull
shows or hides high-level quests (only while that option is on), the filter
switches the zone filter, and the last button collapses or expands the tracker.
The padlock only shows while the mouse is over the header; the skull stays
visible while it hides high-level quests and only shows on hover while they are
showing. Left-click the rest of the header to open the settings.

With the tracker unlocked, the padlock stays lit, drag the tracker to move it,
and use the mouse wheel to scale it. The current scale shows as a percentage,
and right-click resets it to 100% without moving the tracker.

With the tracker locked, the mouse wheel scrolls the list once it is taller
than the maximum height.

## Commands

| Command           | Action                                       |
| ----------------- | -------------------------------------------- |
| `/bqt`            | Open the settings panel                      |
| `/bqt toggle`     | Show or hide the tracker                     |
| `/bqt move`       | Lock or unlock the tracker                   |
| `/bqt scale <n>`  | Set the scale, 0.5 to 2.5                    |
| `/bqt width <n>`  | Set the width, 150 to 600                    |
| `/bqt height <n>` | Set the height before scrolling, 150 to 1200 |
| `/bqt bg`         | Pick the background colour and opacity       |
| `/bqt bg reset`   | Clear the background                         |
| `/bqt zone`       | Toggle the zone filter                       |
| `/bqt sort`       | Toggle sorting by distance                   |
| `/bqt watch`      | Toggle following the quest log checkboxes    |
| `/bqt quiet`      | Mute the addon's automatic chat messages     |
| `/bqt reset`      | Reset positions, scale, width and height     |
| `/bqt perf`       | Print memory and CPU usage                   |
| `/bqt layout`     | Print tracker and durability positions       |
| `/bqt help`       | List the commands                            |

The settings panel lives under Options > AddOns > BetterQuestTracker.

## Saved data

`BetterQuestTrackerDB` holds account-wide settings: layout, filters and
collapsed zones. `BetterQuestTrackerCharDB` holds per-character data: the
quests the addon unchecked and the quests you collapsed.

## Combat

Quest item buttons use secure action buttons. The game does not let addons
move, show or hide those during combat, so the buttons keep their position
until combat ends and then realign. They still work during combat. Hide or
collapse the tracker in combat and they turn invisible, but a click on that
spot still uses the item until combat ends.

## Performance

The addon has no `OnUpdate` handlers. Quest log events are batched into one
redraw per 0.25 seconds. While a quest timer is on screen, a 1-second ticker
updates only the timer text. Memory sits around 100 to 250 KB after garbage
collection; the number in `/bqt perf` climbs between collections because the
quest log API returns new tables on every call.
