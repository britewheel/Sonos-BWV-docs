# Sonos-BWV

**There is nothing to set up.** The plugin finds every Sonos speaker on your network by itself
and adds one node per room under the **Sonos** node.

- New speaker? Press **Refresh Speakers and Favorites** on the Sonos node, or wait. The plugin checks every
  10 minutes on its own.
- Renamed a room in the Sonos app? Nothing breaks. Speakers are tracked by their permanent
  Sonos ID, so programs keep working.
- Added a Sonos favorite? Press **Refresh Speakers and Favorites** (or wait up to 10 minutes) and it appears in the **Play Favorite** list. Close and
  reopen the Admin Console to see updated lists.

### If a button or program does nothing

Open the **Sonos** node. **Last Problem** and **Problem Speaker** say what went wrong and where, and **Speakers Not Responding** says how
many rooms can't be reached. Then try the same command on the room's node directly: if that works, check
the program; if the Sonos app can't control the room either, the speaker is off or off the network.

### Only if speakers are not found

If your Sonos speakers are on a different network or subnet from this controller, enter the IP
address of any one speaker below, and the plugin will find the rest from it.

| Key | Value |
|---|---|
| `speaker_ips` | `192.168.1.50` (several allowed, separated by commas) |
