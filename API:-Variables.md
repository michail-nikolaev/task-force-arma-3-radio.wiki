<table border="1">
  <caption>List of variables and their descriptions</caption>
  <thead>
    <tr>
      <th scope="col" align="left" width="62%">Variable</th>
      <th scope="col" align="left" width="10%">Locality</th>
      <th scope="col" align="right" width="28%">Defaults to</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <code>tf_no_auto_long_range_radio</code>
        <ul>
          <li>
            Disables automatic distribution of backpack radios to group leaders. May be overwritten at server-level through <code>userconfig</code>.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"> <a href="CBA-Settings">CBA</a> </td>
      <td align="right" valign="top">
        <code>false</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_give_personal_radio_to_regular_soldier</code>
        <ul>
          <li>
            Enables distribution of commander radios to squadmates.
          </li>
        </ul>
      </td>
	  	  <td align="left" valign="top"><a href="CBA-Settings">CBA</a></td>
      <td align="right" valign="top">
        <code>false</code>
      </td>
    </tr>
	
	    <tr>
      <td valign="top">
        <code>TF_give_microdagr_to_soldier</code>
        <ul>
          <li>
            Determines whether or not <a href="//www.rockwellcollins.com/sitecore/content/Data/Products/Navigation_and_Guidance/GPS_Devices/Micro_Defense_Advanced_GPS_Receiver-_MicroDAGR.aspx">MicroDAGR</a> is issued.
          </li>
        </ul>
      </td>
	  	  <td align="left" valign="top"><a href="CBA-Settings">CBA</a></td>
      <td align="right" valign="top">
        <code>true</code>
      </td>
    </tr>
	
	
	  <tr>
      <td valign="top">
        <code>tf_same_sw_frequencies_for_side</code>
        <ul>
          <li>
            Generates identical short range radio settings for the entire faction.
          </li>
        </ul>
      </td>
	  	  <td align="left" valign="top"><a href="CBA-Settings">CBA</a></td>
      <td align="right" valign="top">
        <code>false</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>tf_same_lr_frequencies_for_side</code>
        <ul>
          <li>
            Generates identical long range radio settings for the entire faction.
          </li>
        </ul>
      </td>
	  	  <td align="left" valign="top"><a href="CBA-Settings">CBA</a></td>
      <td align="right" valign="top">
        <code>true</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TFAR_defaultFrequencies_sr_west</code>
        <ul>
          <li>
            Sets the default frequencies for BLUFOR Short-Range Radios. Also sets <code>tf_same_sw_frequencies_for_side = true;</code>.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><a href="CBA-Settings">CBA</a></td>
      <td align="right" valign="top">
        <code></code><br>
        <sup>Random value.</sup>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TFAR_defaultFrequencies_sr_east</code>
        <ul>
          <li>
             Sets the default frequencies for OPFOR Short-Range Radios. Also sets <code>tf_same_sw_frequencies_for_side = true;</code>.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><a href="CBA-Settings">CBA</a></td>
      <td align="right" valign="top">
        <code></code><br>
        <sup>Random value.</sup>
      </td>
    </tr>
	
	
	
	
	
	
	
    <tr>
      <td valign="top">
        <code>tf_west_radio_code</code>
        <ul>
          <li>
            Encryption code for BLUFOR side.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>_bluefor</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>tf_east_radio_code</code>
        <ul>
          <li>
            Encryption code for OPFOR side.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>_opfor</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>tf_guer_radio_code</code>
        <ul>
          <li>
            Encryption code for Independent side.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>_independent</code><br>
        <sup>If allied to one of the sides, that side's value is used instead.</sup>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>tf_radio_channel_name</code>
        <ul>
          <li>
            The name of <abbr title="TeamSpeak">TS</abbr> channel in "serious" mode.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>TaskForceRadio</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>tf_radio_channel_password</code>
        <ul>
          <li>
            The password of TS channel in "serious" mode.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>123</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultWestBackpack</code>
        <ul>
          <li>
            Long range radio class for BLUFOR side — may be overwritten for a specific faction.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_rt1523g</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultEastBackpack</code>
        <ul>
          <li>
            Long range radio class for OPFOR side — may be overwritten for a specific faction.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_mr3000</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultGuerBackpack</code>
        <ul>
          <li>
            Long range radio class for Independent side — may be overwritten for a specific faction.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_anprc155</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultWestPersonalRadio</code>
        <ul>
          <li>
            Commander radio class for BLUFOR side — may be overwritten for a specific faction.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_anprc152</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultEastPersonalRadio</code>
        <ul>
          <li>
            Commander radio class for OPFOR side — may be overwritten for a specific faction.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_fadak</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultGuerPersonalRadio</code>
        <ul>
          <li>
            Commander radio class for Independent side — may be overwritten for a specific faction.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_anprc148jem</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultWestRiflemanRadio</code>
        <ul>
          <li>
            Squadmate radio class for BLUFOR side — may be overwritten for a specific faction.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_rf7800str</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultEastRiflemanRadio</code>
        <ul>
          <li>
            Squadmate radio class for OPFOR side — may be overwritten for a specific faction.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_pnr1000a</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultGuerRiflemanRadio</code>
        <ul>
          <li>
            Squadmate radio class for Independent side — may be overwritten for a specific faction.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_anprc154</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultWestAirborneRadio</code>
        <ul>
          <li>
            Airborne radio class for BLUFOR side — may be overwritten for a vehicle.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_anarc210</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultEastAirborneRadio</code>
        <ul>
          <li>
            Airborne radio class for OPFOR side — may be overwritten for a vehicle.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_mr6000l</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_defaultGuerAirborneRadio</code>
        <ul>
          <li>
            Airborne radio class for Independent side — may be overwritten for a vehicle.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>tf_anarc164</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_terrain_interception_coefficient</code>
        <ul>
          <li>
            A coefficient defining the level of radio signal interruption caused by terrain.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>7.0</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_max_voice_volume</code>
        <ul>
          <li>
            The maximum distance that direct speech travels. When using values over <code>60</code> — this should be used together with <code>TFAR_fnc_setVoiceVolume</code> function. Values under <code>60</code> — limit the propagation distance of player's speech to a specified radius.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>60</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>player setVariable ["tf_voiceVolume", 0.6, true]</code>
        <ul>
          <li>
            The volume (gain level) of direct speech — does not affect the propagation distance. Works similar to <code><a href="//community.bistudio.com/wiki/fadeSound">fadeSound</a></code>.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>1.0</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>player setVariable ["tf_unable_to_use_radio", true]</code>
        <ul>
          <li>
            If <code>true</code> — player is unable to use radio.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>false</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>player setVariable ["tf_globalVolume", 0.4]</code>
        <ul>
          <li>
            Global volume for radio and speech. Works similar to <code>fadeSound</code>.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>1.0</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>player setVariable ["tf_receivingDistanceMultiplicator", 2]</code>
        <ul>
          <li>
            A multiplier for increasing, or lowering the distance from transmitter to receiver (player).
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>1.0</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>player setVariable ["tf_sendingDistanceMultiplicator", 0.5]</code>
        <ul>
          <li>
            A multiplier for increasing or lowering the range of transmission.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>1.0</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ins>faction class</ins><code>_backpack_tf_faction_radio</code>
        <ul>
          <li>
            Overwrites the long range radio class for a faction. To get "faction class" — use the <code><a href="//community.bistudio.com/wiki/faction">faction</a></code> command.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code></code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ins>faction class</ins><code>_personal_tf_faction_radio</code>
        <ul>
          <li>
            Overwrites the commander radio class for a faction. To get "faction class" — use the <code>faction</code> command.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code></code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ins>faction class</ins><code>_rifleman_tf_faction_radio</code>
        <ul>
          <li>
            Overwrites the squadmate radio class for a faction. To get "faction class" — use the <code>faction</code> command.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code></code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ins>faction class</ins><code>_airborne_tf_faction_radio</code>
        <ul>
          <li>
            Overwrites the airborne radio class for a faction. To get "faction class" — use the <code>faction</code> command.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code></code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TFAR_defaultFrequencies_sr_independent</code>
        <ul>
          <li>
           Sets the default frequencies for Independent Short-Range Radios. Also sets <code>tf_same_sw_frequencies_for_side = true;</code>.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Server</code></td>
      <td align="right" valign="top">
        <code></code><br>
        <sup>Random value.</sup>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TFAR_defaultFrequencies_lr_west</code>
        <ul>
          <li>
             Sets the default frequencies for BLUFOR Long-Range Radios. Also sets <code>tf_same_sw_frequencies_for_side = true;</code>.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Server</code></td>
      <td align="right" valign="top">
        <code></code><br>
        <sup>Random value.</sup>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TFAR_defaultFrequencies_lr_east</code>
        <ul>
          <li>
             Sets the default frequencies for OPFOR Long-Range Radios. Also sets <code>tf_same_sw_frequencies_for_side = true;</code>.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Server</code></td>
      <td align="right" valign="top">
        <code></code><br>
        <sup>Random value.</sup>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TFAR_defaultFrequencies_lr_independent</code>
        <ul>
          <li>
             Sets the default frequencies for Independent Long-Range Radios. Also sets <code>tf_same_lr_frequencies_for_side = true;</code>.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Server</code></td>
      <td align="right" valign="top">
        <code></code><br>
        <sup>Random value.</sup>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>(group player) getVariable ["tf_sw_frequency"]</code>
        <ul>
          <li>
            Stores the settings of short range radios for a group. Read this value only after a call (once) to <code>TFAR_fnc_processGroupFrequencySettings</code>.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code></code><br>
        <sup>Random value.</sup>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>(group player) getVariable ["tf_lr_frequency"]</code>
        <ul>
          <li>
            Stores the settings of long range radios for a group. Read this value only after a call (once) to <code>TFAR_fnc_processGroupFrequencySettings</code>.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code></code><br>
        <sup>Random value.</sup>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>_vehicle setVariable ["tf_side", _value, true]</code>
        <ul>
          <li>
            Forces side designation of a vehicle, and as a consequence, also the type of radios used.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>west/east/guer</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>_vehicle setVariable ["tf_hasRadio", true, true]</code>
        <ul>
          <li>
            Forces the presence of a vehicle-mounted radio.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Global</code></td>
      <td align="right" valign="top">
        <code></code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>_vehicle setVariable ["tf_isolatedAmount", 0.5, true]</code>
        <ul>
          <li>
            Sets the level of isolation for a vehicle. With values over <code>0.5</code> — it will be impossible to hear any outside speech from inside the vehicle (and vice versa).
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Global</code></td>
      <td align="right" valign="top">
        <code>0.0</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>_vehicle setVariable ["tf_range", 50000, true]</code>
        <ul>
          <li>
            Sets the maximum range of transmission for a vehicle-mounted radio.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Global</code></td>
      <td align="right" valign="top">
        <code>30000</code>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>_vehicle setVariable ["TF_RadioType", "tf_mr6000l", true]</code>
        <ul>
          <li>
            Sets the type of a vehicle-mounted radio. Must be a radio from long range class.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Global</code></td>
      <td align="right" valign="top">
        <code></code><br>
        <sup>Long range radio of a faction.</sup>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <code>TF_speakerDistance</code>
        <ul>
          <li>
            The propagation distance of sound from radio speakers.
          </li>
        </ul>
      </td>
	  <td align="left" valign="top"><code>Client</code></td>
      <td align="right" valign="top">
        <code>20</code>
      </td>
    </tr>
  </tbody>
</table>
