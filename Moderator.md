## Classes

<dl>
<dt><a href="#Moderator">Moderator</a></dt>
<dd><p>Client object for sensors-creating privileged user.</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#defaultParams">defaultParams</a> : <code>Object</code></dt>
<dd><p>Default usernames when not specified to constructor</p>
</dd>
<dt><a href="#defaultTypePayload">defaultTypePayload</a> : <code>Object</code></dt>
<dd><p>Default values for required parameters when a new sensor is created</p>
</dd>
<dt><a href="#defaultCallback">defaultCallback</a> : <code>Object</code></dt>
<dd><p>Default callbacks when not specified to operations</p>
</dd>
<dt><a href="#Types">Types</a> : <code>Object</code></dt>
<dd><p>Sensor types</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#onMessage">onMessage(topic, payload)</a></dt>
<dd><p>Callback method fired to redirect validation tokens.</p>
</dd>
<dt><a href="#onError">onError(error)</a></dt>
<dd><p>Callback method fired when the client cannot connect or when a parsing error occurs.</p>
</dd>
<dt><a href="#onConnect">onConnect(connack)</a></dt>
<dd><p>Emitted on successful (re)connection</p>
</dd>
<dt><a href="#onReconnect">onReconnect()</a></dt>
<dd><p>Emitted when a reconnect starts.</p>
</dd>
<dt><a href="#onOffline">onOffline()</a></dt>
<dd><p>Emitted when the client goes offline.</p>
</dd>
</dl>

<a name="Moderator"></a>

## Moderator
Client object for sensors-creating privileged user.

**Kind**: global class  

* [Moderator](#Moderator)
    * [new Moderator(url, args)](#new_Moderator_new)
    * [.createSensor(payload, callback)](#Moderator+createSensor)
    * [.deleteSensor(sensorName, callback)](#Moderator+deleteSensor)
    * [.on(event, callback)](#Moderator+on)

<a name="new_Moderator_new"></a>

### new Moderator(url, args)
A sensors-creating-privileged client.


| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | The URL of our custom broker |
| args | <code>Object</code> | Parameters to our client.                      - username (default : anonymous)                      - password (default : anonymous) |

<a name="Moderator+createSensor"></a>

### moderator.createSensor(payload, callback)
Send a payload to the broker in order to begin the simulation of a new sensor.

**Kind**: instance method of <code>[Moderator](#Moderator)</code>  

| Param | Type | Description |
| --- | --- | --- |
| payload | <code>object</code> | Parameters for the sensor creation :                         - name : The name of the topic where the sensor will send the value                         - type : The sensor type (see Types),                         - min : The minimum value if type is RAND_INT (Default : 0)                         - max : The maximum value if type is RAND_INT (Default : 100)                         - unit : The unit of the Temperature if type is ROOM_TEMPERATURE (Default : 'C')                         - interval : Number of values by second.                         - token : "fkFIfjrk5fR" |
| callback | <code>Object</code> | Object including the callbacks on error and success or the operation.                          Should including onSuccess and onError attributes. |

<a name="Moderator+deleteSensor"></a>

### moderator.deleteSensor(sensorName, callback)
Deletes the sensor in parameter.

**Kind**: instance method of <code>[Moderator](#Moderator)</code>  

| Param | Type | Description |
| --- | --- | --- |
| sensorName |  | The sensor to delete |
| callback | <code>Object</code> | Object including the callbacks on error and success or the operation.                          Should include onSuccess and onError attributes. |

<a name="Moderator+on"></a>

### moderator.on(event, callback)
Specifies callback on message received from the broker

**Kind**: instance method of <code>[Moderator](#Moderator)</code>  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>string</code> | Type of event to catch |
| callback | <code>function</code> | Callback when event happens |

<a name="defaultParams"></a>

## defaultParams : <code>Object</code>
Default usernames when not specified to constructor

**Kind**: global constant  
<a name="defaultTypePayload"></a>

## defaultTypePayload : <code>Object</code>
Default values for required parameters when a new sensor is created

**Kind**: global constant  
<a name="defaultCallback"></a>

## defaultCallback : <code>Object</code>
Default callbacks when not specified to operations

**Kind**: global constant  
<a name="Types"></a>

## Types : <code>Object</code>
Sensor types

**Kind**: global constant  
<a name="onMessage"></a>

## onMessage(topic, payload)
Callback method fired to redirect validation tokens.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| topic | <code>string</code> | The topic of incoming message |
| payload | <code>ArrayBuffer</code> | Incoming data |

<a name="onError"></a>

## onError(error)
Callback method fired when the client cannot connect or when a parsing error occurs.

**Kind**: global function  

| Param | Description |
| --- | --- |
| error | The emitted error |

<a name="onConnect"></a>

## onConnect(connack)
Emitted on successful (re)connection

**Kind**: global function  

| Param | Description |
| --- | --- |
| connack | Received connack packet. |

<a name="onReconnect"></a>

## onReconnect()
Emitted when a reconnect starts.

**Kind**: global function  
<a name="onOffline"></a>

## onOffline()
Emitted when the client goes offline.

**Kind**: global function  
