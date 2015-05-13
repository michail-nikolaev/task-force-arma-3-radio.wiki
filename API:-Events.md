Use the following calls:
<ul>
  <li><code><a href="/michail-nikolaev/task-force-arma-3-radio/wiki/API:-Functions#TFAR_fnc_addEventHandler">TFAR_fnc_AddEventHandler</a></code> – to add an event handler</li>
  <li><code><a href="/michail-nikolaev/task-force-arma-3-radio/wiki/API:-Functions#TFAR_fnc_removeEventHandler">TFAR_fnc_removeEventHandler</a></code> – to remove it.</li>
</ul>

<blockquote><strong>Examples</strong><sub><pre><code>[MyID, EventName, Code, Object] call TFAR_fnc_addEventHandler;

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
["MyID", "OnSpeak", objNull] call TFAR_fnc_removeEventHandler</code></pre></sub></blockquote>

<table border="1">
  <caption>Current list of all available events within TFAR</caption>
  <thead>
    <tr>
      <th scope="col" align="left" width="45%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Event</th>
      <th scope="col" align="left" width="55%">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Parameters</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnSpeak">OnSpeak</a></code>
            <br>Whenever the local player is detected as speaking by TFAR.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>BOOLEAN</kbd> – is speaking.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnTangent">OnTangent</a></code>
            <br>When the local player uses a radio.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>STRING</kbd> / <kbd>ARRAY</kbd> – former if SW radio class, latter if LR.</li>
          <li><kbd>NUMBER</kbd> – <kbd>0</kbd> for SW, <kbd>1</kbd> for LR, <kbd>2</kbd> for underwater transceiver.</li>
          <li><kbd>BOOLEAN</kbd> – additional channel key.</li>
          <li><kbd>BOOLEAN</kbd> – button down.</li>
        </ol>
      </td>
    </tr>
<tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnBeforeTangent">OnBeforeTangent</a></code>
            <br>Before the local player uses a radio.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>STRING</kbd> / <kbd>ARRAY</kbd> – former if SW radio class, latter if LR.</li>
          <li><kbd>NUMBER</kbd> – <kbd>0</kbd> for SW, <kbd>1</kbd> for LR, <kbd>2</kbd> for underwater transceiver.</li>
          <li><kbd>BOOLEAN</kbd> – additional channel key.</li>
          <li><kbd>BOOLEAN</kbd> – button down.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnSpeakVolume">OnSpeakVolume</a></code>
            <br>When the local player changes their speaking volume.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>NUMBER</kbd> – speaking distance in meters.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnRadiosReceived">OnRadiosReceived</a></code>
            <br>When the local player receives new radios.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>ARRAY</kbd> – all of the radios received by this unit.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnRadioOwnerSet">OnRadioOwnerSet</a></code>
            <br>When the local player gets assigned as SW radio owner.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>STRING</kbd> – ID of SW radio.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnLRChange">OnLRChange</a></code>
            <br>When the local player switches their LR radio.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>ARRAY</kbd> – new LR radio.</li>
          <li><kbd>ARRAY</kbd> – old LR radio.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnSWChange">OnSWChange</a></code>
            <br>When the local player switches their SW radio.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>STRING</kbd> – new SW radio.</li>
          <li><kbd>STRING</kbd> – old SW radio.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnLRchannelSet">OnLRchannelSet</a></code>
            <br>When the local player changes the LR channel.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>OBJECT</kbd> – LR radio object.</li>
          <li><kbd>STRING</kbd> – LR radio qualifier.</li>
          <li><kbd>NUMBER</kbd> – channel.</li>
          <li><kbd>BOOLEAN</kbd> – additional channel.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnSWchannelSet">OnSWchannelSet</a></code>
            <br>When the local player changes the SW channel.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>STRING</kbd> – SW radio.</li>
          <li><kbd>NUMBER</kbd> – channel.</li>
          <li><kbd>BOOLEAN</kbd> – additional channel.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnLRstereoSet">OnLRstereoSet</a></code>
            <br>When the local player changes the LR stereo setting.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>OBJECT</kbd> – LR radio object.</li>
          <li><kbd>STRING</kbd> – LR radio qualifier.</li>
          <li><kbd>NUMBER</kbd> – stereo setting.</li>
          <li><kbd>BOOLEAN</kbd> – additional channel.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnSWstereoSet">OnSWstereoSet</a></code>
            <br>When the local player changes the SW stereo setting.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>STRING</kbd> – SW radio.</li>
          <li><kbd>NUMBER</kbd> – stereo setting.</li>
          <li><kbd>BOOLEAN</kbd> – additional channel.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnLRvolumeSet">OnLRvolumeSet</a></code>
            <br>When the local player sets the radio volume for LR radio.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>OBJECT</kbd> – LR radio.</li>
          <li><kbd>STRING</kbd> – radio qualifier.</li>
          <li><kbd>NUMBER</kbd> – volume.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td valign="top">
        <ul>
          <li>
            <code><a name="OnSWvolumeSet">OnSWvolumeSet</a></code>
            <br>When the local player sets the radio volume for SW radio.
          </li>
        </ul>
      </td>
      <td valign="top">
        <ol start="0">
          <li><kbd>OBJECT</kbd> – unit.</li>
          <li><kbd>STRING</kbd> – SW radio.</li>
          <li><kbd>NUMBER</kbd> – volume.</li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>