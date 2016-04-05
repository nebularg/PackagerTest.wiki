
Functions | Summary
------------ | -------------
[boss:GetLocale ()](#bossgetlocale-) | Get the current localization strings.
[boss:RegisterEnableMob (...)](#bossregisterenablemob-) | Register the module to enable on mob id.
[boss:RegisterEnableYell (...)](#bossregisterenableyell-) | Register the module to enable on mob yell.
[boss:Emote (func, ...)](#bossemote-func-) | Register a callback for CHAT\_MSG\_RAID\_BOSS\_EMOTE that matches text.
[boss:Yell (func, ...)](#bossyell-func-) | Register a callback for CHAT\_MSG\_MONSTER\_YELL that matches text.
[boss:Log (event, func, ...)](#bosslog-event-func-) | Register a callback for a COMBAT\_LOG\_EVENT.
[boss:RemoveLog (event, ...)](#bossremovelog-event-) | Remove a callback for a COMBAT\_LOG\_EVENT.
[boss:Death (func, ...)](#bossdeath-func-) | Register a callback for the UNIT\_DIED event.
[boss:RegisterUnitEvent (event, func, ...)](#bossregisterunitevent-event-func-) | Register a callback for a UNIT\_\* event for the specified units.
[boss:UnregisterUnitEvent (event, ...)](#bossunregisterunitevent-event-) | Unregister a callback for unit bound events.
[boss:StartWipeCheck ()](#bossstartwipecheck-) | Start checking for a wipe.
[boss:StopWipeCheck ()](#bossstopwipecheck-) | Stop checking for a wipe.
[boss:CheckForEncounterEngage (noEngage)](#bosscheckforencounterengage-noengage) | Update module engage status from querying boss units.
[boss:CheckBossStatus ()](#bosscheckbossstatus-) | Query boss units to update engage status.
[boss:GetUnitIdByGUID (id)](#bossgetunitidbyguid-id) | Check targets for a mob.
[boss:GetUnitTarget (func, tankCheckExpiry, guid)](#bossgetunittarget-func-tankcheckexpiry-guid) | Register a callback to get the first non-tank target of a mob.
[boss:CheckForEngage ()](#bosscheckforengage-) | Start a repeating timer checking if your group is in combat with a boss.
[boss:CheckForWipe ()](#bosscheckforwipe-) | Start a repeating timer checking if your group has left combat with a boss.
[boss:GetBossTarget (func, tankCheckExpiry, guid)](#bossgetbosstarget-func-tankcheckexpiry-guid) | Register a callback to get the first non-tank target of a boss.
[boss:Difficulty ()](#bossdifficulty-) | Get the current instance difficulty.
[boss:LFR ()](#bosslfr-) | Check if in a Looking for Raid instance.
[boss:Normal ()](#bossnormal-) | Check if in a Normal difficulty instance.
[boss:Easy ()](#bosseasy-) | Check if in a Looking for Raid or Normal difficulty instance.
[boss:Heroic ()](#bossheroic-) | Check if in a Heroic difficulty instance.
[boss:Mythic ()](#bossmythic-) | Check if in a Mythic difficulty instance.
[boss:MobId (guid)](#bossmobid-guid) | Get the mob id from a GUID.
[boss:SpellName (spellId)](#bossspellname-spellid) | Get a localized spell name from a spell id.
[boss:Me (guid)](#bossme-guid) | Check if a GUID is you.
[boss:UnitName (unit)](#bossunitname-unit) | Get the full name of a unit.
[boss:Range (player[, otherPlayer="player"])](#bossrange-player-otherplayerplayer) | Get the distance between two group members.
[boss:Solo ()](#bosssolo-) | Check if you are alone in an instance.
[boss:IterateGroup ()](#bossiterategroup-) | Iterate over your group.
[boss:Melee ()](#bossmelee-) | Check if your assigned role is TANK or MELEE.
[boss:Ranged ()](#bossranged-) | Check if your assigned role is HEALER or RANGED.
[boss:Tank ([unit="player"])](#bosstank-unitplayer) | Check if a unit is a MAINTANK or has an assigned role of TANK.
[boss:Healer ([unit="player"])](#bosshealer-unitplayer) | Check if a unit has an assigned role of HEALER.
[boss:Damager ([unit="player"])](#bossdamager-unitplayer) | Check if a unit has an assigned role of DAMAGER.
[boss:Dispeller (dispelType[, isOffensive[, key]])](#bossdispeller-dispeltype-isoffensive-key) | Check if you can dispel.
[boss:Interrupter ([guid])](#bossinterrupter-guid) | Check if you can interrupt.
[boss:CheckOption (key, flag)](#bosscheckoption-key-flag) | Check if an option has a flag set.
[boss:CloseAltPower ([key])](#bossclosealtpower-key) | Close the &quot;Alternate Power&quot; display.
[boss:CloseProximity ([key])](#bosscloseproximity-key) | Close the proximity display.
[boss:DelayedMessage (key, delay, color[, text[, icon[, sound]]])](#bossdelayedmessage-key-delay-color-text-icon-sound) | Schedule a delayed message.
[boss:Message (key, color[, sound[, text[, icon]]])](#bossmessage-key-color-sound-text-icon) | Display a colored message.
[boss:RangeMessage (key[, color[, sound[, text[, icon]]]])](#bossrangemessage-key-color-sound-text-icon) | Display a range warning message.
[boss:NewTargetList ()](#bossnewtargetlist-) | Get a table that colors player names based on class.
[boss:ColorName (player)](#bosscolorname-player) | Color a player name based on class.
[boss:StackMessage (key, player, stack, color[, sound[, text[, icon]]])](#bossstackmessage-key-player-stack-color-sound-text-icon) | Display a buff/debuff stack warning message.
[boss:TargetMessage (key, player, color[, sound[, text[, icon[, alwaysPlaySound]]]])](#bosstargetmessage-key-player-color-sound-text-icon-alwaysplaysound) | Display a target message.
[boss:CDBar (key, length[, text[, icon]])](#bosscdbar-key-length-text-icon) | Display a cooldown bar.
[boss:TargetBar (key, length, player[, text[, icon]])](#bosstargetbar-key-length-player-text-icon) | Display a target bar.
[boss:StopBar (text[, player])](#bossstopbar-text-player) | Stop a bar.
[boss:PauseBar (key[, text])](#bosspausebar-key-text) | Pause a bar.
[boss:ResumeBar (key[, text])](#bossresumebar-key-text) | Resume a paused bar.
[boss:BarTimeLeft (text)](#bossbartimeleft-text) | Get the time left for a running bar.
[boss:SecondaryIcon (key[, player])](#bosssecondaryicon-key-player) | Set the secondary (cross by default) raid target icon.
[boss:Say (key, msg[, directPrint])](#bosssay-key-msg-directprint) | Send a message in SAY.
[boss:PlaySound (key, sound)](#bossplaysound-key-sound) | Play a sound.
[boss:Sync (...)](#bosssync-) | Send an addon sync to other players.
[boss:AddSyncListener (sync[, throttle=5])](#bossaddsynclistener-sync-throttle5) | Register for a sync message
[boss:Berserk (seconds[, noEngageMessage[, customBoss[, customBerserk[, customFinalMessage]]]])](#bossberserk-seconds-noengagemessage-customboss-customberserk-customfinalmessage) | Start a &quot;berserk&quot; bar and optionally show an engage message.

## Functions

### boss:GetLocale ()

Get the current localization strings.


**Returns:**

 -  keyed table of localized strings

---

### boss:RegisterEnableMob (...)

Register the module to enable on mob id.

**Parameters:**

 - `...` :  Any number of mob ids

---

### boss:RegisterEnableYell (...)

Register the module to enable on mob yell.

**Parameters:**

 - `...` :  Any number of strings

---

### boss:Emote (func, ...)

Register a callback for CHAT\_MSG\_RAID\_BOSS\_EMOTE that matches text.

**Parameters:**

 - `func` :  callback function, passed (module, message, sender, language, channel, target, [standard CHAT\_MSG args]...)
 - `...` :  any number of strings to match

---

### boss:Yell (func, ...)

Register a callback for CHAT\_MSG\_MONSTER\_YELL that matches text.

**Parameters:**

 - `func` :  callback function, passed (module, message, sender, language, channel, target, [standard CHAT\_MSG args]...)
 - `...` :  any number of strings to match

---

### boss:Log (event, func, ...)

Register a callback for a COMBAT\_LOG\_EVENT.

**Parameters:**

 - `event` :  COMBAT\_LOG\_EVENT to fire for
 - `func` :  callback function, passed a keyed table (sourceGUID, sourceName, sourceFlags, sourceRaidFlags, destGUID, destName, destFlags, destRaidFlags, spellId, spellName, extraSpellId, extraSpellName, amount)
 - `...` :  any number of spell ids

---

### boss:RemoveLog (event, ...)

Remove a callback for a COMBAT\_LOG\_EVENT.

**Parameters:**

 - `event` :  COMBAT\_LOG\_EVENT to register for
 - `...` :  any number of spell ids

---

### boss:Death (func, ...)

Register a callback for the UNIT\_DIED event.

**Parameters:**

 - `func` :  callback function, passed a keyed table (mobId, destGUID, destName, destFlags, destRaidFlags)
 - `...` :  any number of mob ids

---

### boss:RegisterUnitEvent (event, func, ...)

Register a callback for a UNIT\_\* event for the specified units.

**Parameters:**

 - `event` :  the event to register for
 - `func` :  callback function, passed (unit, eventargs...)
 - `...` :  Any number of unit tokens

---

### boss:UnregisterUnitEvent (event, ...)

Unregister a callback for unit bound events.

**Parameters:**

 - `event` :  the event register for
 - `...` :  Any number of unit tokens

---

### boss:StartWipeCheck ()

Start checking for a wipe.
 Starts a repeating timer checking IsEncounterInProgress().


---

### boss:StopWipeCheck ()

Stop checking for a wipe.
 Stops the repeating timer checking IsEncounterInProgress() if running.


---

### boss:CheckForEncounterEngage (noEngage)

Update module engage status from querying boss units.
 Engages modules if boss1-boss5 matches an registered enabled mob,
 disables the module if set as engaged but has no boss match.

**Parameters:**

 - `noEngage` :  if set to &quot;NoEngage&quot;, the module is prevented from engaging if enabling during a boss fight (after a DC)

---

### boss:CheckBossStatus ()

Query boss units to update engage status.


---

### boss:GetUnitIdByGUID (id)

Check targets for a mob.
 Checks through boss units, your target and target of target, mouseover
 and mouseover target, focus and focustarget, and group member targets.

**Parameters:**

 - `id` :  GUID or mob id

**Returns:**

 -  unit id if found or nil

---

### boss:GetUnitTarget (func, tankCheckExpiry, guid)

Register a callback to get the first non-tank target of a mob.

**Parameters:**

 - `func` :  callback function, passed (module, playerName, playerGUID, timeElapsed)
 - `tankCheckExpiry` :  seconds to wait before returning the tank (max 0.8)
 - `guid` :  GUID of the mob to get the target of

---

### boss:CheckForEngage ()

Start a repeating timer checking if your group is in combat with a boss.


---

### boss:CheckForWipe ()

Start a repeating timer checking if your group has left combat with a boss.


---

### boss:GetBossTarget (func, tankCheckExpiry, guid)

Register a callback to get the first non-tank target of a boss.

**Parameters:**

 - `func` :  callback function, passed (module, playerName, playerGUID, timeElapsed)
 - `tankCheckExpiry` :  seconds to wait before returning the tank (max 0.8)
 - `guid` :  GUID of the mob to get the target of

---

### boss:Difficulty ()

Get the current instance difficulty.


**Returns:**

 -  difficulty id

---

### boss:LFR ()

Check if in a Looking for Raid instance.


**Returns:**

 -  boolean

---

### boss:Normal ()

Check if in a Normal difficulty instance.


**Returns:**

 -  boolean

---

### boss:Easy ()

Check if in a Looking for Raid or Normal difficulty instance.


**Returns:**

 -  boolean

---

### boss:Heroic ()

Check if in a Heroic difficulty instance.


**Returns:**

 -  boolean

---

### boss:Mythic ()

Check if in a Mythic difficulty instance.


**Returns:**

 -  boolean

---

### boss:MobId (guid)

Get the mob id from a GUID.

**Parameters:**

 - `guid` :  GUID of an mob or npc

**Returns:**

 -  mob id

---

### boss:SpellName (spellId)

Get a localized spell name from a spell id.

**Parameters:**

 - `spellId` :

**Returns:**

 -  spell name

---

### boss:Me (guid)

Check if a GUID is you.

**Parameters:**

 - `guid` :  player GUID

**Returns:**

 -  boolean

---

### boss:UnitName (unit)

Get the full name of a unit.

**Parameters:**

 - `unit` :  unit token or name

**Returns:**

 -  unit name with the server appended

---

### boss:Range (player[, otherPlayer="player"])

Get the distance between two group members.

**Parameters:**

 - `player` :  the first player to check
 - `otherPlayer` :  second player to check
(*default*: "player")

**Returns:**

 -  distance

---

### boss:Solo ()

Check if you are alone in an instance.


**Returns:**

 -  boolean

---

### boss:IterateGroup ()

Iterate over your group.
 Uses &quot;party&quot; or &quot;raid&quot; tokens depending on your group type.


**Returns:**

 -  iterator

---

### boss:Melee ()

Check if your assigned role is TANK or MELEE.


**Returns:**

 -  boolean

---

### boss:Ranged ()

Check if your assigned role is HEALER or RANGED.


**Returns:**

 -  boolean

---

### boss:Tank ([unit="player"])

Check if a unit is a MAINTANK or has an assigned role of TANK.

**Parameters:**

 - `unit` :  unit to check
(*default*: "player")

**Returns:**

 -  boolean

---

### boss:Healer ([unit="player"])

Check if a unit has an assigned role of HEALER.

**Parameters:**

 - `unit` :  unit to check
(*default*: "player")

**Returns:**

 -  boolean

---

### boss:Damager ([unit="player"])

Check if a unit has an assigned role of DAMAGER.

**Parameters:**

 - `unit` :  unit to check
(*default*: "player")

**Returns:**

 -  boolean

---

### boss:Dispeller (dispelType[, isOffensive[, key]])

Check if you can dispel.

**Parameters:**

 - `dispelType` :  dispel type (enrage, mage, disease, poison, curse)
 - `isOffensive` :  true if dispelling an enemy, nil if dispelling a friend
(_optional_)
 - `key` :  module option key to check
(_optional_)

**Returns:**

 -  boolean

---

### boss:Interrupter ([guid])

Check if you can interrupt.

**Parameters:**

 - `guid` :  if not nil, will check if your target GUID or focus GUID matches
(_optional_)

**Returns:**

 -  boolean

---

### boss:CheckOption (key, flag)

Check if an option has a flag set.

**Parameters:**

 - `key` :  the option key
 - `flag` :  the option flag

---

### boss:CloseAltPower ([key])

Close the &quot;Alternate Power&quot; display.

**Parameters:**

 - `key` :  the option key to check (&quot;altpower&quot; if nil)
(_optional_)

---

### boss:CloseProximity ([key])

Close the proximity display.

**Parameters:**

 - `key` :  the option key to check (&quot;proximity&quot; if nil)
(_optional_)

---

### boss:DelayedMessage (key, delay, color[, text[, icon[, sound]]])

Schedule a delayed message.
 The messages are keyed by their text, so scheduling the same message will
 overwrite the previous message&apos;s delay.

**Parameters:**

 - `key` :  the option key
 - `delay` :  the delay in seconds
 - `color` :  the message color category
 - `text` :  the message text (if nil, key is used)
(_optional_)
 - `icon` :  the message icon (spell id or texture name)
(_optional_)
 - `sound` :  the message sound
(_optional_)

---

### boss:Message (key, color[, sound[, text[, icon]]])

Display a colored message.

**Parameters:**

 - `key` :  the option key
 - `color` :  the message color category
 - `sound` :  the message sound
(_optional_)
 - `text` :  the message text (if nil, key is used)
(_optional_)
 - `icon` :  the message icon (spell id or texture name)
(_optional_)

---

### boss:RangeMessage (key[, color[, sound[, text[, icon]]]])

Display a range warning message.

**Parameters:**

 - `key` :  the option key
 - `color` :  the message color category
(_optional_)
 - `sound` :  the message sound
(_optional_)
 - `text` :  the message text (if nil, key is used)
(_optional_)
 - `icon` :  the message icon (spell id or texture name)
(_optional_)

---

### boss:NewTargetList ()

Get a table that colors player names based on class.


**Returns:**

 -  an empty table

---

### boss:ColorName (player)

Color a player name based on class.

**Parameters:**

 - `player` :  the player name

**Returns:**

 -  colored player name

---

### boss:StackMessage (key, player, stack, color[, sound[, text[, icon]]])

Display a buff/debuff stack warning message.

**Parameters:**

 - `key` :  the option key
 - `player` :  the player to display
 - `stack` :  the stack count
 - `color` :  the message color category
 - `sound` :  the message sound
(_optional_)
 - `text` :  the message text (if nil, key is used)
(_optional_)
 - `icon` :  the message icon (spell id or texture name)
(_optional_)

---

### boss:TargetMessage (key, player, color[, sound[, text[, icon[, alwaysPlaySound]]]])

Display a target message.

**Parameters:**

 - `key` :  the option key
 - `player` :  the player to display
 - `color` :  the message color category
 - `sound` :  the message sound
(_optional_)
 - `text` :  the message text (if nil, key is used)
(_optional_)
 - `icon` :  the message icon (spell id or texture name)
(_optional_)
 - `alwaysPlaySound` :  if true, play the sound even if player is not you
(_optional_)

---

### boss:CDBar (key, length[, text[, icon]])

Display a cooldown bar.
 Indicates an unreliable duration by prefixing the time with &quot;~&quot;

**Parameters:**

 - `key` :  the option key
 - `length` :  the bar duration in seconds
 - `text` :  the bar text (if nil, key is used)
(_optional_)
 - `icon` :  the bar icon (spell id or texture name)
(_optional_)

---

### boss:TargetBar (key, length, player[, text[, icon]])

Display a target bar.

**Parameters:**

 - `key` :  the option key
 - `length` :  the bar duration in seconds
 - `player` :  the player name to show on the bar
 - `text` :  the bar text (if nil, key is used)
(_optional_)
 - `icon` :  the bar icon (spell id or texture name)
(_optional_)

---

### boss:StopBar (text[, player])

Stop a bar.

**Parameters:**

 - `text` :  the bar text
 - `player` :  the player name if stopping a target bar
(_optional_)

---

### boss:PauseBar (key[, text])

Pause a bar.

**Parameters:**

 - `key` :  the option key
 - `text` :  the bar text
(_optional_)

---

### boss:ResumeBar (key[, text])

Resume a paused bar.

**Parameters:**

 - `key` :  the option key
 - `text` :  the bar text
(_optional_)

---

### boss:BarTimeLeft (text)

Get the time left for a running bar.

**Parameters:**

 - `text` :  the bar text

**Returns:**

 -  the remaining duration in seconds or 0

---

### boss:SecondaryIcon (key[, player])

Set the secondary (cross by default) raid target icon.

**Parameters:**

 - `key` :  the option key
 - `player` :  the player to mark (if nil, the icon is removed)
(_optional_)

---

### boss:Say (key, msg[, directPrint])

Send a message in SAY.

**Parameters:**

 - `key` :  the option key
 - `msg` :  the message to say (if nil, key is used)
 - `directPrint` :  if true, skip formatting the message
(_optional_)

---

### boss:PlaySound (key, sound)

Play a sound.

**Parameters:**

 - `key` :  the option key
 - `sound` :  the sound to play

---

### boss:Sync (...)

Send an addon sync to other players.

**Parameters:**

 - `...` :  the sync message/prefix followed by any other values you want to send

**Usage:**

````lua
self:Sync("abilityPrefix", playerName)
````

````lua
self:Sync("ability")
````

---

### boss:AddSyncListener (sync[, throttle=5])

Register for a sync message

**Parameters:**

 - `sync` :  the sync message/prefix
 - `throttle` :  the time in seconds to throttle the sync
(*default*: 5)

---

### boss:Berserk (seconds[, noEngageMessage[, customBoss[, customBerserk[, customFinalMessage]]]])

Start a &quot;berserk&quot; bar and optionally show an engage message.

**Parameters:**

 - `seconds` :  the time before the boss enrages/berserks
 - `noEngageMessage` :  if true, don&apos;t display an engage message
(_optional_)
 - `customBoss` :  set a custom boss name
(_optional_)
 - `customBerserk` :  set a custom berserk name (and icon if a spell id), defaults to &quot;Berserk&quot;
(_optional_)
 - `customFinalMessage` :  set a custom message to display when the berserk timer finishes
(_optional_)

---


Last Updated 2016-04-04 02:34:21
