### API variables with description

| Variable| Default value | Description | 
| --- | --- | --- |
| `tf_no_auto_long_range_radio` | `false` | Disables automatic backpack radio assigning for group leaders. May be overwritten at server level in userconfig.|
| `TF_give_personal_radio_to_regular_soldier` | `false` | Enables assigning of personal radios to soldiers (instead of rifleman radio). |
| `tf_west_radio_code` | `_bluefor` | Encryption code of BLUEFOR. |
| `tf_east_radio_code` | `_opfor` | Encryption code of OPFOR. |
| `tf_guer_radio_code` | `_independent` (in case if they are friendly to some side - they use it's code). |  Encryption code INDEPENDENT. |
| `tf_radio_channel_name` | `TaskForceRadio` | TS channel name for "serious" mode. |
| `tf_radio_channel_password` | `123` | TS channel password for "serious" mode. |
| `TF_defaultWestBackpack` | `tf_rt1523g` | Long range radio class for BLUEFOR (may be overwritten for concrete faction). |
| `TF_defaultEastBackpack` | `tf_mr3000` | Long range radio class for OPFOR (may be overwritten for concrete faction). |
| `TF_defaultGuerBackpack` | `tf_anprc155` | Long range radio class for INDEPENDENT (may be overwritten for concrete faction). |
| `TF_defaultWestPersonalRadio` | `tf_anprc152` | Personal radio class for BLUEFOR (may be overwritten for concrete faction). |
| `TF_defaultEastPersonalRadio` | `tf_fadak` | Personal radio class for OPFOR (may be overwritten for concrete faction). |
| `TF_defaultGuerPersonalRadio` | `tf_anprc148jem` | Personal radio class for INDEPENDENT (may be overwritten for concrete faction). |
| `TF_defaultWestRiflemanRadio` | `tf_rf7800str` | Rifleman radio class for BLUEFOR (may be overwritten for concrete faction). |
| `TF_defaultEastRiflemanRadio` | `tf_pnr1000a` | Rifleman radio class for OPFOR (may be overwritten for concrete faction). |
| `TF_defaultGuerRiflemanRadio` | `tf_anprc154` | Rifleman radio class for INDEPENDENT (may be overwritten for concrete faction). |
| `TF_defaultWestAirborneRadio` | `tf_anarc210` | Airborne radio class for BLUEFOR (may be overwritten for concrete faction). |
| `TF_defaultEastAirborneRadio` | `tf_mr6000l` | Airborne radio class for OPFOR (may be overwritten for concrete faction). |
| `TF_defaultGuerAirborneRadio` | `tf_anarc164` | Airborne radio class for INDEPENDENT (may be overwritten for concrete faction). |
| `TF_terrain_interception_coefficient` | `7.0` | Coefficient defines how terrain intercepts radio signal. |
| `TF_max_voice_volume` | `60` | Maximum distance of direct speak. For values more than `60` should be used together with function `TFAR_fnc_setVoiceVolume`. For values less than `60` - limits speech distance for player to some radios. |
| `player setVariable ["tf_voiceVolume", 0.6, true]` | `1.0` | Volume level (gain) of direct speech (not affect the distance). Works like [fadeSound](https://community.bistudio.com/wiki/fadeSound). |
| `player setVariable ["tf_unable_to_use_radio", true]` | `false` | in case of `true` player is unable to use radio. |
| `player setVariable ["tf_globalVolume", 0.4]` | `1.0` | Global volume for radio and speech. Works like [fadeSound](https://community.bistudio.com/wiki/fadeSound). |
| `player setVariable ["tf_receivingDistanceMultiplicator", 2]` | `1.0` | Used for multiplication of distance from transmitter to receiver (player). |
|  `player setVariable ["tf_sendingDistanceMultiplicator", 0.5]` | `1.0` | Used for multiplication of transmitting range for player. |
|  _faction_ _class_`_backpack_tf_faction_radio` |  | Overwrites long range radio class for faction. To get faction class use command [faction](https://community.bistudio.com/wiki/faction). |
|  _faction_ _class_`_personal_tf_faction_radio` |  | Overwrites personal radio class for faction. To get faction class use command [faction](https://community.bistudio.com/wiki/faction). |
|  _faction_ _class_`_rifleman_tf_faction_radio` |  | Overwrites rifleman radio class for faction. To get faction class use command [faction](https://community.bistudio.com/wiki/faction). |
| `tf_same_sw_frequencies_for_side`  | `false`  | Generate equal settings of short range radios for whole 
|  _faction_ _class_`_airborne_tf_faction_radio` |  | Overwrites airborne radio class for faction. To get faction class use command [faction](https://community.bistudio.com/wiki/faction). |
side. |
| `tf_same_lr_frequencies_for_side` | `true` | Generate equal settings of long range radios for whole side. |
| `tf_freq_west` | random value | In case of set `tf_same_sw_frequencies_for_side` used as settings for BLUEFOR short range radios (use together with `TFAR_fnc_generateSwSettings`). |
| `tf_freq_east` | random value | In case of set `tf_same_sw_frequencies_for_side` used as settings for OPFOR short range radios (use together with `TFAR_fnc_generateSwSettings`). |
| `tf_freq_guer` | random value | In case of set `tf_same_sw_frequencies_for_side` used as settings for INDEPENDENT short range radios (use together with `TFAR_fnc_generateSwSettings`). |
| `tf_freq_west_lr` | random value | In case of set `tf_same_lr_frequencies_for_side` used as settings for BLUEFOR long range radios (use together with `TFAR_fnc_generateLrSettings`). |
| `tf_freq_east_lr` | random value | In case of set `tf_same_lr_frequencies_for_side` used as settings for OPFOR long range radios (use together with `TFAR_fnc_generateLrSettings`). |
| `tf_freq_guer_lr` | random value | In case of set `tf_same_lr_frequencies_for_side` used as settings for INDEPENDENT long range radios (use together with `TFAR_fnc_generateLrSettings`). |
| `(group player) getVariable ["tf_sw_frequency"]` | random value | Stores settings of short range radios for a group. Read value after call (once) to `TFAR_fnc_processGroupFrequencySettings`. |
| `(group player) getVariable ["tf_lr_frequency"]` | random value | Stores settings of long range radios for a group. Read value after call (once) to `TFAR_fnc_processGroupFrequencySettings`. |
| `_vehicle setVariable ["tf_side", _value, true]` | `west`,`east` или `guer`  | Forces side of vehicle. |
| `_vehicle setVariable ["tf_hasRadio", true, true]` | | Forces if vehicle has inbuilt radio. |
| `_vehicle setVariable ["tf_isolatedAmount", 0.5, true]` | 0.0 | Set level of isolation for vehicle. In case of value more than `0.5` it is impossible to hear outside speech inside the vehicle. |
| `_vehicle setVariable ["tf_range", 50000, true]`  | `30000` | Set maximum transmitting distance for vehicle. |
| `_vehicle setVariable ["TF_RadioType", "tf_mr6000l", true]` | long range radio of side | Set radio type in vehicle. It is required to use long range radio class |
| `TF_speakerDistance` | 20 | Distance for radios speaker sound |
| `TF_give_microdagr_to_soldier` | `true` | Give MicroDAGR to soldier or not |
