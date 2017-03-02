## Classes

<dl>
<dt><a href="#SensorsSimulator">SensorsSimulator</a></dt>
<dd><p>Represents the simulator itself: opens an MQTT connection and provides
callbacks for the sensors/start and sensors/stop topics.</p>
</dd>
<dt><a href="#SensorsSimulator">SensorsSimulator</a></dt>
<dd></dd>
</dl>

<a name="SensorsSimulator"></a>

## SensorsSimulator
Represents the simulator itself: opens an MQTT connection and provides
callbacks for the sensors/start and sensors/stop topics.

**Kind**: global class  

* [SensorsSimulator](#SensorsSimulator)
    * [new SensorsSimulator(uri, username, password, announce_freq, retry_freq, topics)](#new_SensorsSimulator_new)
    * [.dispatch(topic, message)](#SensorsSimulator+dispatch)
    * [.announce()](#SensorsSimulator+announce)
    * [.request_handler(payload, op)](#SensorsSimulator+request_handler)
    * [.start_sensor(payload)](#SensorsSimulator+start_sensor)
    * [.stop_sensor(payload)](#SensorsSimulator+stop_sensor)
    * [.simulate(sensor)](#SensorsSimulator+simulate)

<a name="new_SensorsSimulator_new"></a>

### new SensorsSimulator(uri, username, password, announce_freq, retry_freq, topics)
Creates the simulator.


| Param | Description |
| --- | --- |
| uri | The broker's URI. |
| username | The username for simulator privileges. |
| password | The associated password. |
| announce_freq | The announcement frequency. |
| retry_freq | The connection retry interval. |
| topics | The topic names to use (see app.js). |

<a name="SensorsSimulator+dispatch"></a>

### sensorsSimulator.dispatch(topic, message)
Handles all MQTT messages and calls the appropriate callbacks.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  

| Param | Description |
| --- | --- |
| topic | The topic on which the message was broadcast. |
| message | The message's payload. |

<a name="SensorsSimulator+announce"></a>

### sensorsSimulator.announce()
Announces the list of sensors regularly.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  
<a name="SensorsSimulator+request_handler"></a>

### sensorsSimulator.request_handler(payload, op)
Wrapper around all requests: handles tokens and error relaying.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  

| Param | Description |
| --- | --- |
| payload | The payload passed in the request. |
| op | The actual operation to execute. |

<a name="SensorsSimulator+start_sensor"></a>

### sensorsSimulator.start_sensor(payload)
Handles the creation of a new sensor.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  

| Param | Description |
| --- | --- |
| payload | A description of the new sensor. |

<a name="SensorsSimulator+stop_sensor"></a>

### sensorsSimulator.stop_sensor(payload)
Handles the deletion of an existing sensor.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  

| Param | Description |
| --- | --- |
| payload | An identified for the sensor. |

<a name="SensorsSimulator+simulate"></a>

### sensorsSimulator.simulate(sensor)
Simulates a sensor once. This function is scheduled using setInterval.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  

| Param | Description |
| --- | --- |
| sensor | The sensor to be simulated. |

<a name="SensorsSimulator"></a>

## SensorsSimulator
**Kind**: global class  

* [SensorsSimulator](#SensorsSimulator)
    * [new SensorsSimulator(uri, username, password, announce_freq, retry_freq, topics)](#new_SensorsSimulator_new)
    * [.dispatch(topic, message)](#SensorsSimulator+dispatch)
    * [.announce()](#SensorsSimulator+announce)
    * [.request_handler(payload, op)](#SensorsSimulator+request_handler)
    * [.start_sensor(payload)](#SensorsSimulator+start_sensor)
    * [.stop_sensor(payload)](#SensorsSimulator+stop_sensor)
    * [.simulate(sensor)](#SensorsSimulator+simulate)

<a name="new_SensorsSimulator_new"></a>

### new SensorsSimulator(uri, username, password, announce_freq, retry_freq, topics)
Creates the simulator.


| Param | Description |
| --- | --- |
| uri | The broker's URI. |
| username | The username for simulator privileges. |
| password | The associated password. |
| announce_freq | The announcement frequency. |
| retry_freq | The connection retry interval. |
| topics | The topic names to use (see app.js). |

<a name="SensorsSimulator+dispatch"></a>

### sensorsSimulator.dispatch(topic, message)
Handles all MQTT messages and calls the appropriate callbacks.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  

| Param | Description |
| --- | --- |
| topic | The topic on which the message was broadcast. |
| message | The message's payload. |

<a name="SensorsSimulator+announce"></a>

### sensorsSimulator.announce()
Announces the list of sensors regularly.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  
<a name="SensorsSimulator+request_handler"></a>

### sensorsSimulator.request_handler(payload, op)
Wrapper around all requests: handles tokens and error relaying.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  

| Param | Description |
| --- | --- |
| payload | The payload passed in the request. |
| op | The actual operation to execute. |

<a name="SensorsSimulator+start_sensor"></a>

### sensorsSimulator.start_sensor(payload)
Handles the creation of a new sensor.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  

| Param | Description |
| --- | --- |
| payload | A description of the new sensor. |

<a name="SensorsSimulator+stop_sensor"></a>

### sensorsSimulator.stop_sensor(payload)
Handles the deletion of an existing sensor.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  

| Param | Description |
| --- | --- |
| payload | An identified for the sensor. |

<a name="SensorsSimulator+simulate"></a>

### sensorsSimulator.simulate(sensor)
Simulates a sensor once. This function is scheduled using setInterval.

**Kind**: instance method of <code>[SensorsSimulator](#SensorsSimulator)</code>  

| Param | Description |
| --- | --- |
| sensor | The sensor to be simulated. |

