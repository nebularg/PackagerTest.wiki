
# Plugin Prototype



Functions | Description
--- | ---
[IsBossModule ()](#isbossmodule-) | Returns nil
[UnitName (unit[, trimServer])](#unitname-unit-trimserver) | Get the full name of a unit.
[GetRaidList ()](#getraidlist-) | Get raid group unit tokens.
[GetPartyList ()](#getpartylist-) | Get party unit tokens.
[UpdateGUI ()](#updategui-) | Force the options panel to update.

# Functions

### IsBossModule ()

Returns nil


**Returns:**

 -  nil

---

### UnitName (unit[, trimServer])

Get the full name of a unit.

**Parameters:**

 - `unit`: [string]  unit token or name
 - `trimServer`: [bool]  append * instead of the server name
(_optional_)

**Returns:**

 -  unit name with the server appended

---

### GetRaidList ()

Get raid group unit tokens.


**Returns:**

 -  indexed table of raid unit tokens

---

### GetPartyList ()

Get party unit tokens.


**Returns:**

 -  indexed table of party unit tokens

---

### UpdateGUI ()

Force the options panel to update.


---


Last Updated 2016-04-05 22:05:58
