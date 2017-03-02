## Classes

<dl>
<dt><a href="#Client">Client</a></dt>
<dd><p>Client object made to catch values on subscribed sensors.</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#defaultParams">defaultParams</a> : <code>Object</code></dt>
<dd><p>Default usernames when not specified to constructor</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#onMessage">onMessage(topic, payload)</a></dt>
<dd><p>Callback method fired when a message comes from a subscribed topic.
If a callback function exists for the topic, the function fires it.</p>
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
<dt><a href="#onClose">onClose()</a></dt>
<dd><p>Emitted when the client is closed</p>
</dd>
</dl>

<a name="Client"></a>

## Client
Client object made to catch values on subscribed sensors.

**Kind**: global class  

* [Client](#Client)
    * [new Client(url, args)](#new_Client_new)
    * [.subscribe(topic, callback)](#Client+subscribe)
    * [.unsubscribe(topic)](#Client+unsubscribe)
    * [.getTopics()](#Client+getTopics) ⇒ <code>Array</code>
    * [.on(event, callback)](#Client+on)

<a name="new_Client_new"></a>

### new Client(url, args)
A basic-privilege client.


| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | The URL of our custom broker |
| args | <code>Object</code> | Parameters to our client. Modify topics only if your custom broker is using different topic names :                      - username (default : anonymous)                      - password (default : anonymous)                      - sensorTopic {string} (default : sensor)                      - sensorStartTopic {string} (default : start)                      - sensorStopTopic {string} (default: stop)                      - sensorAnnounceTopic {string} (default : announce)                      - valueTopic {string} (default : value) |

<a name="Client+subscribe"></a>

### client.subscribe(topic, callback)
Subcribes to a topic under `value`.

**Kind**: instance method of <code>[Client](#Client)</code>  

| Param | Type | Description |
| --- | --- | --- |
| topic | <code>string</code> | The name of the topic under `value`. |
| callback | <code>function</code> | The fired function when a message comes from this topic |

<a name="Client+unsubscribe"></a>

### client.unsubscribe(topic)
Unsubscribes from this topic

**Kind**: instance method of <code>[Client](#Client)</code>  

| Param | Type | Description |
| --- | --- | --- |
| topic | <code>string</code> | The topic to unsubcribe to |

<a name="Client+getTopics"></a>

### client.getTopics() ⇒ <code>Array</code>
Returns the array of the sensors on the simulator. It's refreshed every 5 seconds.

**Kind**: instance method of <code>[Client](#Client)</code>  
**Returns**: <code>Array</code> - An array of objects with this structure :
                 - name {string} The name of the topic
                 - type {Object} Sensor specifications :
                     - id {string} Type of generated random value
                     - min {integer} The lowest bound of simulated value
                     - max {integer} The highest bound of simulated value
                 - frequency {integer} Number of values generated in a second  
<a name="Client+on"></a>

### client.on(event, callback)
Specifies callback on message received from the broker

**Kind**: instance method of <code>[Client](#Client)</code>  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>string</code> | Type of event to catch |
| callback | <code>function</code> | Callback when event happens |

<a name="defaultParams"></a>

## defaultParams : <code>Object</code>
Default usernames when not specified to constructor

**Kind**: global constant  
<a name="onMessage"></a>

## onMessage(topic, payload)
Callback method fired when a message comes from a subscribed topic.
If a callback function exists for the topic, the function fires it.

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
<a name="onClose"></a>

## onClose()
Emitted when the client is closed

**Kind**: global function  
