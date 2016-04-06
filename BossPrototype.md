
# Boss Prototype



Core module functionality  | Description
--- | ---
[IsBossModule ()](#isbossmodule-) | Returns true
[Sync (...)](#sync-) | Send an addon sync to other players.
[AddSyncListener (sync[, throttle=5])](#addsynclistener-sync-throttle5) | Register for a sync message

Localization  | Description
--- | ---
[GetLocale ()](#getlocale-) | Get the current localization strings.

Enable triggers  | Description
--- | ---
[RegisterEnableMob (...)](#registerenablemob-) | Register the module to enable on mob id.
[RegisterEnableYell (...)](#registerenableyell-) | Register the module to enable on mob yell.

Combat log related code  | Description
--- | ---
[Emote (func, ...)](#emote-func-) | Register a callback for CHAT_MSG_RAID_BOSS_EMOTE that matches text.
[Yell (func, ...)](#yell-func-) | Register a callback for CHAT_MSG_MONSTER_YELL that matches text.
[Log (event, func, ...)](#log-event-func-) | Register a callback for a COMBAT_LOG_EVENT.
[RemoveLog (event, ...)](#removelog-event-) | Remove a callback for a COMBAT_LOG_EVENT.
[Death (func, ...)](#death-func-) | Register a callback for the UNIT_DIED event.

Unit-specific event update management  | Description
--- | ---
[RegisterUnitEvent (event, func, ...)](#registerunitevent-event-func-) | Register a callback for a UNIT_* event for the specified units.
[UnregisterUnitEvent (event, ...)](#unregisterunitevent-event-) | Unregister a callback for unit bound events.

Engage / wipe checking + unit scanning  | Description
--- | ---
[StartWipeCheck ()](#startwipecheck-) | Start checking for a wipe.
[StopWipeCheck ()](#stopwipecheck-) | Stop checking for a wipe.
[CheckForEncounterEngage (noEngage)](#checkforencounterengage-noengage) | Update module engage status from querying boss units.
[CheckBossStatus ()](#checkbossstatus-) | Query boss units to update engage status.
[GetUnitIdByGUID (id)](#getunitidbyguid-id) | Check targets for a mob.
[GetUnitTarget (func, tankCheckExpiry, guid)](#getunittarget-func-tankcheckexpiry-guid) | Register a callback to get the first non-tank target of a mob.
[CheckForEngage ()](#checkforengage-) | Start a repeating timer checking if your group is in combat with a boss.
[CheckForWipe ()](#checkforwipe-) | Start a repeating timer checking if your group has left combat with a boss.
[GetBossTarget (func, tankCheckExpiry, guid)](#getbosstarget-func-tankcheckexpiry-guid) | Register a callback to get the first non-tank target of a boss.

Misc utility functions  | Description
--- | ---
[Difficulty ()](#difficulty-) | Get the current instance difficulty.
[LFR ()](#lfr-) | Check if in a Looking for Raid instance.
[Normal ()](#normal-) | Check if in a Normal difficulty instance.
[Easy ()](#easy-) | Check if in a Looking for Raid or Normal difficulty instance.
[Heroic ()](#heroic-) | Check if in a Heroic difficulty instance.
[Mythic ()](#mythic-) | Check if in a Mythic difficulty instance.
[MobId (guid)](#mobid-guid) | Get the mob id from a GUID.
[SpellName (spellId)](#spellname-spellid) | Get a localized spell name from a spell id.
[Me (guid)](#me-guid) | Check if a GUID is you.
[UnitName (unit)](#unitname-unit) | Get the full name of a unit.
[Range (player[, otherPlayer="player"])](#range-player-otherplayerplayer) | Get the distance between two group members.
[Solo ()](#solo-) | Check if you are alone in an instance.

Group checking  | Description
--- | ---
[IterateGroup ()](#iterategroup-) | Iterate over your group.

Role checking  | Description
--- | ---
[Melee ()](#melee-) | Check if your assigned role is TANK or MELEE.
[Ranged ()](#ranged-) | Check if your assigned role is HEALER or RANGED.
[Tank ([unit="player"])](#tank-unitplayer) | Check if a unit is a MAINTANK or has an assigned role of TANK.
[Healer ([unit="player"])](#healer-unitplayer) | Check if a unit has an assigned role of HEALER.
[Damager ([unit="player"])](#damager-unitplayer) | Check if a unit has an assigned role of DAMAGER.
[Dispeller (dispelType[, isOffensive[, key]])](#dispeller-dispeltype-isoffensive-key) | Check if you can dispel.
[Interrupter ([guid])](#interrupter-guid) | Check if you can interrupt.

Boss module APIs for messages, bars, icons, etc  | Description
--- | ---
[CheckOption (key, flag)](#checkoption-key-flag) | Check if an option has a flag set.
[CloseAltPower ([key])](#closealtpower-key) | Close the &quot;Alternate Power&quot; display.
[CloseProximity ([key])](#closeproximity-key) | Close the proximity display.
[DelayedMessage (key, delay, color[, text[, icon[, sound]]])](#delayedmessage-key-delay-color-text-icon-sound) | Schedule a delayed message.
[Message (key, color[, sound[, text[, icon]]])](#message-key-color-sound-text-icon) | Display a colored message.
[RangeMessage (key[, color[, sound[, text[, icon]]]])](#rangemessage-key-color-sound-text-icon) | Display a range warning message.
[NewTargetList ()](#newtargetlist-) | Get a table that colors player names based on class.
[ColorName (player)](#colorname-player) | Color a player name based on class.
[StackMessage (key, player, stack, color[, sound[, text[, icon]]])](#stackmessage-key-player-stack-color-sound-text-icon) | Display a buff/debuff stack warning message.
[TargetMessage (key, player, color[, sound[, text[, icon[, alwaysPlaySound]]]])](#targetmessage-key-player-color-sound-text-icon-alwaysplaysound) | Display a target message.
[CDBar (key, length[, text[, icon]])](#cdbar-key-length-text-icon) | Display a cooldown bar.
[TargetBar (key, length, player[, text[, icon]])](#targetbar-key-length-player-text-icon) | Display a target bar.
[StopBar (text[, player])](#stopbar-text-player) | Stop a bar.
[PauseBar (key[, text])](#pausebar-key-text) | Pause a bar.
[ResumeBar (key[, text])](#resumebar-key-text) | Resume a paused bar.
[BarTimeLeft (text)](#bartimeleft-text) | Get the time left for a running bar.
[SecondaryIcon (key[, player])](#secondaryicon-key-player) | Set the secondary (cross by default) raid target icon.
[Say (key, msg[, directPrint])](#say-key-msg-directprint) | Send a message in SAY.
[PlaySound (key, sound)](#playsound-key-sound) | Play a sound.
[Berserk (seconds[, noEngageMessage[, customBoss[, customBerserk[, customFinalMessage]]]])](#berserk-seconds-noengagemessage-customboss-customberserk-customfinalmessage) | Start a &quot;berserk&quot; bar and show an engage message.

# Core module functionality

### IsBossModule ()

Returns true


**Returns:**

 -  true

---

### Sync (...)

Send an addon sync to other players.

**Parameters:**

 - `...`:  the sync message/prefix followed by any other values you want to send

**Usage:**

````lua
self:Sync("abilityPrefix", playerName)
````

````lua
self:Sync("ability")
````

---

### AddSyncListener (sync[, throttle=5])

Register for a sync message

**Parameters:**

 - `sync`: [string]  the sync message/prefix
 - `throttle`: [number]  the time in seconds to throttle the sync
(*default*: 5)

---

# Localization

### GetLocale ()

Get the current localization strings.


**Returns:**

 -  keyed table of localized strings

---

# Enable triggers

### RegisterEnableMob (...)

Register the module to enable on mob id.

**Parameters:**

 - `...`:  Any number of mob ids

---

### RegisterEnableYell (...)

Register the module to enable on mob yell.

**Parameters:**

 - `...`:  Any number of strings

---

# Combat log related code

### Emote (func, ...)

Register a callback for CHAT_MSG_RAID_BOSS_EMOTE that matches text.

**Parameters:**

 - `func`:  callback function, passed (module, message, sender, language, channel, target, [standard CHAT_MSG args]...)
 - `...`:  any number of strings to match

---

### Yell (func, ...)

Register a callback for CHAT_MSG_MONSTER_YELL that matches text.

**Parameters:**

 - `func`:  callback function, passed (module, message, sender, language, channel, target, [standard CHAT_MSG args]...)
 - `...`:  any number of strings to match

---

### Log (event, func, ...)

Register a callback for a COMBAT_LOG_EVENT.

**Parameters:**

 - `event`:  COMBAT_LOG_EVENT to fire for
 - `func`:  callback function, passed a keyed table (sourceGUID, sourceName, sourceFlags, sourceRaidFlags, destGUID, destName, destFlags, destRaidFlags, spellId, spellName, extraSpellId, extraSpellName, amount)
 - `...`:  any number of spell ids

---

### RemoveLog (event, ...)

Remove a callback for a COMBAT_LOG_EVENT.

**Parameters:**

 - `event`:  COMBAT_LOG_EVENT to register for
 - `...`:  any number of spell ids

---

### Death (func, ...)

Register a callback for the UNIT_DIED event.

**Parameters:**

 - `func`:  callback function, passed a keyed table (mobId, destGUID, destName, destFlags, destRaidFlags)
 - `...`:  any number of mob ids

---

# Unit-specific event update management

### RegisterUnitEvent (event, func, ...)

Register a callback for a UNIT_* event for the specified units.

**Parameters:**

 - `event`:  the event to register for
 - `func`:  callback function, passed (unit, eventargs...)
 - `...`:  Any number of unit tokens

---

### UnregisterUnitEvent (event, ...)

Unregister a callback for unit bound events.

**Parameters:**

 - `event`:  the event register for
 - `...`:  Any number of unit tokens

---

# Engage / wipe checking + unit scanning

### StartWipeCheck ()

Start checking for a wipe.
 Starts a repeating timer checking IsEncounterInProgress().


---

### StopWipeCheck ()

Stop checking for a wipe.
 Stops the repeating timer checking IsEncounterInProgress() if running.


---

### CheckForEncounterEngage (noEngage)

Update module engage status from querying boss units.
 Engages modules if boss1-boss5 matches an registered enabled mob,
 disables the module if set as engaged but has no boss match.

**Parameters:**

 - `noEngage`:  if set to &quot;NoEngage&quot;, the module is prevented from engaging if enabling during a boss fight (after a DC)

---

### CheckBossStatus ()

Query boss units to update engage status.


**See also:**

- [CheckForEncounterEngage](#checkforencounterengage)

---

### GetUnitIdByGUID (id)

Check targets for a mob.
 Checks through boss units, your target and target of target, mouseover
 and mouseover target, focus and focustarget, and group member targets.

**Parameters:**

 - `id`:  GUID or mob id

**Returns:**

 -  unit id if found or nil

---

### GetUnitTarget (func, tankCheckExpiry, guid)

Register a callback to get the first non-tank target of a mob.

**Parameters:**

 - `func`:  callback function, passed (module, playerName, playerGUID, timeElapsed)
 - `tankCheckExpiry`:  seconds to wait before returning the tank (max 0.8)
 - `guid`:  GUID of the mob to get the target of

---

### CheckForEngage ()

Start a repeating timer checking if your group is in combat with a boss.


---

### CheckForWipe ()

Start a repeating timer checking if your group has left combat with a boss.


---

### GetBossTarget (func, tankCheckExpiry, guid)

Register a callback to get the first non-tank target of a boss.

**Parameters:**

 - `func`:  callback function, passed (module, playerName, playerGUID, timeElapsed)
 - `tankCheckExpiry`:  seconds to wait before returning the tank (max 0.8)
 - `guid`:  GUID of the mob to get the target of

---

# Misc utility functions

### Difficulty ()

Get the current instance difficulty.


**Returns:**

 -  difficulty id

---

### LFR ()

Check if in a Looking for Raid instance.


**Returns:**

 -  boolean

---

### Normal ()

Check if in a Normal difficulty instance.


**Returns:**

 -  boolean

---

### Easy ()

Check if in a Looking for Raid or Normal difficulty instance.


**Returns:**

 -  boolean

---

### Heroic ()

Check if in a Heroic difficulty instance.


**Returns:**

 -  boolean

---

### Mythic ()

Check if in a Mythic difficulty instance.


**Returns:**

 -  boolean

---

### MobId (guid)

Get the mob id from a GUID.

**Parameters:**

 - `guid`:  GUID of an mob or npc

**Returns:**

 -  mob id

---

### SpellName (spellId)

Get a localized spell name from a spell id.

**Parameters:**

 - `spellId`:

**Returns:**

 -  spell name

---

### Me (guid)

Check if a GUID is you.

**Parameters:**

 - `guid`:  player GUID

**Returns:**

 -  boolean

---

### UnitName (unit)

Get the full name of a unit.

**Parameters:**

 - `unit`:  unit token or name

**Returns:**

 -  unit name with the server appended

---

### Range (player[, otherPlayer="player"])

Get the distance between two group members.

**Parameters:**

 - `player`:  the first player to check
 - `otherPlayer`:  second player to check
(*default*: "player")

**Returns:**

 -  distance

---

### Solo ()

Check if you are alone in an instance.


**Returns:**

 -  boolean

---

# Group checking

### IterateGroup ()

Iterate over your group.
 Uses &quot;party&quot; or &quot;raid&quot; tokens depending on your group type.


**Returns:**

 -  iterator

---

# Role checking

### Melee ()

Check if your assigned role is TANK or MELEE.


**Returns:**

 -  boolean

---

### Ranged ()

Check if your assigned role is HEALER or RANGED.


**Returns:**

 -  boolean

---

### Tank ([unit="player"])

Check if a unit is a MAINTANK or has an assigned role of TANK.

**Parameters:**

 - `unit`:  unit to check
(*default*: "player")

**Returns:**

 -  boolean

---

### Healer ([unit="player"])

Check if a unit has an assigned role of HEALER.

**Parameters:**

 - `unit`:  unit to check
(*default*: "player")

**Returns:**

 -  boolean

---

### Damager ([unit="player"])

Check if a unit has an assigned role of DAMAGER.

**Parameters:**

 - `unit`:  unit to check
(*default*: "player")

**Returns:**

 -  boolean

---

### Dispeller (dispelType[, isOffensive[, key]])

Check if you can dispel.

**Parameters:**

 - `dispelType`:  dispel type (enrage, mage, disease, poison, curse)
 - `isOffensive`:  true if dispelling an enemy, nil if dispelling a friend
(_optional_)
 - `key`:  module option key to check
(_optional_)

**Returns:**

 -  boolean

---

### Interrupter ([guid])

Check if you can interrupt.

**Parameters:**

 - `guid`:  if not nil, will check if your target GUID or focus GUID matches
(_optional_)

**Returns:**

 -  boolean

---

# Boss module APIs for messages, bars, icons, etc

### CheckOption (key, flag)

Check if an option has a flag set.

**Parameters:**

 - `key`:  the option key
 - `flag`:  the option flag

---

### CloseAltPower ([key])

Close the &quot;Alternate Power&quot; display.

**Parameters:**

 - `key`:  the option key to check (&quot;altpower&quot; if nil)
(_optional_)

---

### CloseProximity ([key])

Close the proximity display.

**Parameters:**

 - `key`:  the option key to check (&quot;proximity&quot; if nil)
(_optional_)

---

### DelayedMessage (key, delay, color[, text[, icon[, sound]]])

Schedule a delayed message.
 The messages are keyed by their text, so scheduling the same message will
 overwrite the previous message&apos;s delay.

**Parameters:**

 - `key`:  the option key
 - `delay`:  the delay in seconds
 - `color`:  the message color category
 - `text`:  the message text (if nil, key is used)
(_optional_)
 - `icon`:  the message icon (spell id or texture name)
(_optional_)
 - `sound`:  the message sound
(_optional_)

---

### Message (key, color[, sound[, text[, icon]]])

Display a colored message.

**Parameters:**

 - `key`:  the option key
 - `color`:  the message color category
 - `sound`:  the message sound
(_optional_)
 - `text`:  the message text (if nil, key is used)
(_optional_)
 - `icon`:  the message icon (spell id or texture name)
(_optional_)

---

### RangeMessage (key[, color[, sound[, text[, icon]]]])

Display a range warning message.

**Parameters:**

 - `key`:  the option key
 - `color`:  the message color category
(_optional_)
 - `sound`:  the message sound
(_optional_)
 - `text`:  the message text (if nil, key is used)
(_optional_)
 - `icon`:  the message icon (spell id or texture name)
(_optional_)

---

### NewTargetList ()

Get a table that colors player names based on class.


**Returns:**

 -  an empty table

---

### ColorName (player)

Color a player name based on class.

**Parameters:**

 - `player`:  the player name

**Returns:**

 -  colored player name

---

### StackMessage (key, player, stack, color[, sound[, text[, icon]]])

Display a buff/debuff stack warning message.

**Parameters:**

 - `key`:  the option key
 - `player`:  the player to display
 - `stack`:  the stack count
 - `color`:  the message color category
 - `sound`:  the message sound
(_optional_)
 - `text`:  the message text (if nil, key is used)
(_optional_)
 - `icon`:  the message icon (spell id or texture name)
(_optional_)

---

### TargetMessage (key, player, color[, sound[, text[, icon[, alwaysPlaySound]]]])

Display a target message.

**Parameters:**

 - `key`:  the option key
 - `player`:  the player to display
 - `color`:  the message color category
 - `sound`:  the message sound
(_optional_)
 - `text`:  the message text (if nil, key is used)
(_optional_)
 - `icon`:  the message icon (spell id or texture name)
(_optional_)
 - `alwaysPlaySound`:  if true, play the sound even if player is not you
(_optional_)

---

### CDBar (key, length[, text[, icon]])

Display a cooldown bar.
 Indicates an unreliable duration by prefixing the time with &quot;~&quot;

**Parameters:**

 - `key`:  the option key
 - `length`:  the bar duration in seconds
 - `text`:  the bar text (if nil, key is used)
(_optional_)
 - `icon`:  the bar icon (spell id or texture name)
(_optional_)

---

### TargetBar (key, length, player[, text[, icon]])

Display a target bar.

**Parameters:**

 - `key`:  the option key
 - `length`:  the bar duration in seconds
 - `player`:  the player name to show on the bar
 - `text`:  the bar text (if nil, key is used)
(_optional_)
 - `icon`:  the bar icon (spell id or texture name)
(_optional_)

---

### StopBar (text[, player])

Stop a bar.

**Parameters:**

 - `text`:  the bar text
 - `player`:  the player name if stopping a target bar
(_optional_)

---

### PauseBar (key[, text])

Pause a bar.

**Parameters:**

 - `key`:  the option key
 - `text`:  the bar text
(_optional_)

---

### ResumeBar (key[, text])

Resume a paused bar.

**Parameters:**

 - `key`:  the option key
 - `text`:  the bar text
(_optional_)

---

### BarTimeLeft (text)

Get the time left for a running bar.

**Parameters:**

 - `text`:  the bar text

**Returns:**

 -  the remaining duration in seconds or 0

---

### SecondaryIcon (key[, player])

Set the secondary (cross by default) raid target icon.

**Parameters:**

 - `key`:  the option key
 - `player`:  the player to mark (if nil, the icon is removed)
(_optional_)

---

### Say (key, msg[, directPrint])

Send a message in SAY.

**Parameters:**

 - `key`:  the option key
 - `msg`:  the message to say (if nil, key is used)
 - `directPrint`:  if true, skip formatting the message
(_optional_)

---

### PlaySound (key, sound)

Play a sound.

**Parameters:**

 - `key`:  the option key
 - `sound`:  the sound to play

---

### Berserk (seconds[, noEngageMessage[, customBoss[, customBerserk[, customFinalMessage]]]])

Start a &quot;berserk&quot; bar and show an engage message.

**Parameters:**

 - `seconds`: [number]  the time before the boss enrages/berserks
 - `noEngageMessage`: [bool]  if true, don&apos;t display an engage message
(_optional_)
 - `customBoss`: [string]  set a custom boss name
(_optional_)
 - `customBerserk`: [string]  set a custom berserk name (and icon if a spell id), defaults to &quot;Berserk&quot;
(_optional_)
 - `customFinalMessage`: [string]  set a custom message to display when the berserk timer finishes
(_optional_)

---


Last Updated 2016-04-05 22:11:47
