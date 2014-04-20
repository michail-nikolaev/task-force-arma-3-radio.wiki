### API variables with description

| Variable| Default value | Description | 
| --- | --- | -------- |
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
| `player setVariable ["tf_voiceVolume", 0.6]` | `1.0` | Volume level (gain) of direct speech (not affect the distance). Works like [fadeSound](https://community.bistudio.com/wiki/fadeSound). |
| `player setVariable ["tf_unable_to_use_radio", true]` | `false` | in case of `true` player is unable to use radio. |
| `player setVariable ["tf_globalVolume", 0.4]` | `1.0` | Global volume for radio and speech. Works like [fadeSound](https://community.bistudio.com/wiki/fadeSound). |
| `player setVariable ["tf_receivingDistanceMultiplicator", 2]` | `1.0` | Used for multiplication of distance from transmitter to receiver (player). |
|  `player setVariable ["tf_sendingDistanceMultiplicator", 0.5]` | `1.0` | Used for multiplication of transmitting range for player. |
|  _класс_ _фракции_`_backpack_tf_faction_radio` |  | Переопределяет рацию дальней связи для фракции. Для того, чтобы получить класс фракции следует воспользоваться командой [faction](https://community.bistudio.com/wiki/faction). |
|  _класс_ _фракции_`_personal_tf_faction_radio` |  | Переопределяет персональную рацию командира для фракции. Для того, чтобы получить класс фракции следует воспользоваться командой [faction](https://community.bistudio.com/wiki/faction). |
|  _класс_ _фракции_`_rifleman_tf_faction_radio` |  | Переопределяет личную рацию бойца для фракции. Для того, чтобы получить класс фракции следует воспользоваться командой [faction](https://community.bistudio.com/wiki/faction). |