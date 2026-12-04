# Voice mutes

Install LuckPerms and the Bukkit build of [Simple Voice Chat 2.6.x](https://modrepo.de/minecraft/voicechat/wiki/downloads), then restart Paper.

```text
/vcmute PlayerName 30m spam
/vcmute PlayerName perm Inappropriate audio
/vccheck PlayerName
/vcunmute PlayerName Appeal accepted
```

Run one mute example at a time. BetterPunish keeps one active voice mute per player. Use an active `VOICE_MUTE-…` ID in place of a player name when removing a specific record. Offline players are supported when their name is known to Bukkit, BetterPunish or LuckPerms. Tab completion suggests known names, active removal IDs, durations and reason keys.

The mute blocks outgoing audio in proximity and group chat. Players keep their listening and text-chat access. The restriction persists across reconnects and server restarts, and a temporary mute clears automatically. Players receive one message when a mute starts, on join while it remains active, and if it expires while they are online.

## Staff access

`betterpunish.vcmute`, `betterpunish.vcunmute` and `betterpunish.vccheck` default to operators. Grant the individual command permissions to other moderators. Staff with `betterpunish.staff` and `betterpunish.vccheck` receive voice moderation alerts. Grant `betterpunish.vcmute.bypass` to protect players from new voice mutes. The existing `betterpunish.offend.exempt` and `tggpunish.offend.exempt` nodes also protect targets.

In-game moderators must have a higher LuckPerms group weight than targets with a positive weight. BetterPunish uses the highest applicable inherited group weight and the server's static LuckPerms context for offline targets. Staff cannot apply or remove their own voice mute. Changing an active voice mute duration requires both `betterpunish.edit` and `betterpunish.vcmute`.

## History and configuration

Open **Voice Mutes** in `/punishgui`, or run `/punishgui voicemutes`. Use the usual details, proofs and edit actions. Voice mute removal in the dashboard uses the same checks as `/vcunmute`.

The shipped `config.yml` includes the following reason keys. Staff can also enter a custom reason.

```yaml
voice-chat:
  reasons:
    spam: "Voice Chat Spam"
    hate-speech: "Hate Speech"
    harassment: "Harassment/Trolling"
    inappropriate-audio: "Inappropriate Audio"
    excessive-noise: "Excessive Noise"
    other: "Other Voice Chat Abuse"
```

Customize the MiniMessage templates under `voice-chat.messages` and the dashboard labels under `voice-chat.gui`. Missing or blank message templates and a missing reason list use the shipped defaults. Run `/punishreload` after editing configuration. Discord delivery uses `events.voice_mute`, `events.unvoice_mute` and `events.expire` in [discord.yml](../integrations/discord-webhooks.md).

Punishments are recorded in the existing local history. LuckPerms applies a session-only `voicechat.speak` deny, and BetterPunish checks the punishment when Simple Voice Chat receives microphone packets. The session override clears without changing existing permissions. For optional Supabase storage, see [the schema and event types](../integrations/supabase.md).
