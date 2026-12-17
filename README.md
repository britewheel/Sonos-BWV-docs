# Sonos-BWV

A Sonos plugin for Universal Devices **eisy** and **Polisy** (PG3x) that needs no setup.
Install it, and every Sonos room on your network shows up as a node, ready to use in programs.

## Install

1. In eisy-ui (or the PG3x dashboard on Polisy), open the plugin **Store** and find **Sonos-BWV**.
2. Install it on any free slot. There's nothing to configure: within a minute every Sonos room
   appears under a **Sonos** folder in the Admin Console and UD Mobile.
3. It's free for 60 days. After that, a one-time $10 license keeps it running, with free updates
   for all 1.x versions.

## What you get

**A "Sonos" parent node**
- Plugin status and number of speakers found
- **Last Problem** and **Problem Speaker**: the most recent thing that went wrong (for example
  "Nothing to play, use Play Favorite") and in which room. Cleared when a command on that room works.
- **Speakers Not Responding**: how many rooms can't be reached right now
- A heartbeat (On/Off every 10 minutes) that programs can watch
- Refresh Speakers and Favorites, Party Mode (group everything), Ungroup All, Pause All

**One node per room** (named as in the Sonos app)

| Shows | Controls |
|---|---|
| Status: Playing, Paused, Stopped, Offline | Play, Pause, Play/Pause toggle, Stop, Next, Previous |
| Volume, Muted | Volume (0-100), Volume Up/Down (5 steps), Mute, Unmute |
| Group Leader, Group Volume | Join Speaker (pick from a list), Leave Group, Group Volume |
| Play Mode, Shuffle, Repeat | Shuffle on/off, Repeat (Off, All, One), or Play Mode to set both at once |
| Sleep Timer Left (minutes) | Sleep Timer: Off, 5 to 180 minutes |
| Crossfade | Crossfade on/off |
| Now Playing, Artist | Play Favorite (your Sonos favorites, as a list) |

**Soundbars** (Arc, Beam, Ray, Playbar...) also get Night Mode, Speech Enhancement and
Switch to TV.

## Why it is reliable

- **Finds everything by itself.** It asks the network for Sonos speakers, then asks one speaker
  for the whole household, so speakers that miss the broadcast (busy WiFi, mesh networks) are
  still found. It re-checks every 10 minutes for new speakers and changed IP addresses.
- **Instant status.** Sonos tells the plugin the moment anything changes, including changes made
  in the Sonos app. Polling every 30 seconds is only a safety net.
- **Programs don't break.** Nodes are keyed by each speaker's permanent Sonos ID, not its name or
  IP address. Numbers behind the speaker and favorite lists never shift, so a program that says
  "Join Kitchen" or "Play favorite Jazz FM" keeps meaning that after speakers or favorites are
  added, removed or renamed.
- **Heals itself.** If a command can't reach a speaker (for example the router gave it a new
  IP address), the plugin finds the speaker again right away and retries the command once.
- **Grouped speakers behave.** Commands sent to a grouped speaker go to its group leader, and
  every member shows the group's playback status.

## When a button or program does nothing

1. **Look at the Sonos node.** *Last Problem* and *Problem Speaker* say what went wrong and where, and *Speakers Not
   Responding* says how many rooms can't be reached. The plugin page shows a notice naming
   them.
2. **Try the command on the room's node directly** (for example Play Favorite). If that works,
   the plugin is fine; check that the program is enabled and that its trigger runs (its *Last
   Run Time* changes when you press the button).
3. **Try the Sonos app.** If the app can't control the room either, the speaker is off or off the
   network. If only a music service's favorites fail (Last Problem: *Music service refused*),
   sign in to that service again in the Sonos app under Settings > Services.
4. **Restart the plugin** from the plugin page. If that is what fixed it, please send us the plugin
   log so we can find out why.

**Get told when Sonos stops working.** Two optional programs:

- *Sonos problem*: If `Sonos` *Speakers Not Responding* is greater than 0, then send a
  notification.
- *Sonos plugin stopped*: If `Sonos` is switched On, or is switched Off (the heartbeat), then Wait
  25 minutes and send a notification. Each heartbeat restarts the wait, so the notification is
  only sent if the plugin has gone quiet.

## Requirements

- eisy, or Polisy running PG3x
- Sonos speakers on the S2 app, on the same network as the controller
- The controller needs to receive connections from the speakers on TCP port 1400 (for live
  status). This is the default on a home network.

## Notes

- **Now Playing and Artist** are sent as display text, which needs PG3x and a current IoX. On
  older firmware these show as 0.
- After new speakers or favorites appear, close and reopen the Admin Console to see the updated
  lists.
- If speakers are on a different subnet, add the `speaker_ips` setting with the IP address of any
  one speaker. See [POLYGLOT_CONFIG.md](POLYGLOT_CONFIG.md).

## License and support

Sonos-BWV is commercial software from Brite Wheel Ventures LLC, sold through the Universal Devices
plugin store. Use is governed by the [End User License Agreement](LICENSE).

"Sonos" is a trademark of Sonos, Inc. This plugin is not developed or endorsed by Sonos.
