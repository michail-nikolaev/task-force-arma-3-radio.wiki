Listed here are all of the events currently available within TFAR.

Use the <code><a href="/michail-nikolaev/task-force-arma-3-radio/wiki/API:-Functions#TFAR_fnc_addEventHandler">TFAR_fnc_AddEventHandler</a></code> call to add an event handler, and <code><a href="/michail-nikolaev/task-force-arma-3-radio/wiki/API:-Functions#TFAR_fnc_removeEventHandler">TFAR_fnc_removeEventHandler</a></code> to remove it.

<blockquote><strong>Examples</strong><pre><code>[MyID, EventName, Code, Object] call TFAR_fnc_addEventHandler;

// binding to the player object:
["MyID", "OnSpeak", {
   hint format ["%1 %2 speaking", _this select 0, if(_this select 1)then{"is"}else{"isn't"}];
}, Player] call TFAR_fnc_addEventHandler;

// binding to the mission namespace and not the player object in particular:
["MyID", "OnSpeak", {
   hint format ["%1 %2 speaking", _this select 0, if(_this select 1)then{"is"}else{"isn't"}];
}, ObjNull] call TFAR_fnc_addEventHandler;

// removing event handler that was bound to the player:
["MyID", "OnSpeak", player] call TFAR_fnc_removeEventHandler

// removing event handler that was bound to the mission namespace:
["MyID", "OnSpeak", objNull] call TFAR_fnc_removeEventHandler</code></pre></blockquote>

| Event Name | Description | Parameters | 
| --- | --- | --- |
| `OnSpeak` | Whenever the local player is detected as speaking by TFAR. | 0: OBJECT - unit. 1: BOOLEAN - Is speaking |
| `OnTangent` | When the local player uses a radio | 0: OBJECT - unit. 1: STRING/ARRAY - String if SW radio for classname, ARRAY if LR radio. 2: NUMBER - 0 = SW, 1 = LR, 2 = Underwater radio. 3: BOOLEAN - Additional channel key. 4: BOOLEAN - Button down. |
| `OnSpeakVolume` | When the local player changes their speaking volume | 0: OBJECT - unit. 1: NUMBER - Speaking distance in metres. |
| `OnRadiosReceived` | When the local player receives new radios. | 0: OBJECT - unit. 1: ARRAY - All the radios received by the unit. |
| `OnLRChange` | When the local player switches their LR radio. | 0: OBJECT - unit. 1: ARRAY - New LR radio. 2: ARRAY - Old LR radio. |
| `OnSWChange` | When the local player switches their SW radio. | 0: OBJECT - unit. 1: STRING - New SW radio. 2: STRING - Old SW Radio. |
| `OnLRchannelSet` | When the local player changes the LR channel | 0: OBJECT - unit. 1: OBJECT - LR Radio object. 2: STRING - LR radio qualifier. 3: NUMBER - Channel. 4: BOOLEAN - Additional channel. |
| `OnLRstereoSet` | When the local player changes the LR stereo setting | 0: OBJECT - unit. 1: OBJECT - LR Radio object. 2: STRING - LR radio qualifier. 3: NUMBER - Stereo setting. 4: BOOLEAN - Additional channel. |
| `OnSWchannelSet` | When the local player changes the SW channel | 0: OBJECT - unit. 1: String - SW Radio. 2: NUMBER - Channel. 3: BOOLEAN - Additional channel. |
| `OnSWstereoSet` | When the local player changes the SW stereo setting | 0: OBJECT - unit. 1: STRING - SW Radio. 2: NUMBER - Stereo setting. 3: BOOLEAN - Additional channel. |
| `OnRadioOwnerSet` | When the local player gets assigned as SW radio owner | 0: OBJECT - unit. 1: STRING - SW Radio ID. |
| `OnSWvolumeSet` | When the local player sets the radio volume for SW radio | 0: OBJECT - unit. 1: STRING - SW Radio ID. 2: NUMBER - Volume. |
| `OnLRvolumeSet` | When the local player sets the radio volume for LR radio | 0: OBJECT - unit. 1: OBJECT - LR Radio. 2: STRING - Radio qualifier. 3: NUMBER - Volume. |