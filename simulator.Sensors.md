## Classes

<dl>
<dt><a href="#SensorError">SensorError</a></dt>
<dd></dd>
<dt><a href="#Sensor">Sensor</a></dt>
<dd></dd>
<dt><a href="#SensorCollection">SensorCollection</a></dt>
<dd></dd>
</dl>

<a name="SensorError"></a>

## SensorError
**Kind**: global class  
<a name="new_SensorError_new"></a>

### new SensorError(message)
Custom error type for sensors.


| Param |
| --- |
| message | 

<a name="Sensor"></a>

## Sensor
**Kind**: global class  

* [Sensor](#Sensor)
    * [new Sensor(payload)](#new_Sensor_new)
    * [.schedule(callback)](#Sensor+schedule)
    * [.json()](#Sensor+json) ⇒ <code>Object</code>

<a name="new_Sensor_new"></a>

### new Sensor(payload)
Creates the sensor from a user payload.


| Param | Description |
| --- | --- |
| payload | The user payload. |

<a name="Sensor+schedule"></a>

### sensor.schedule(callback)
Sets a timer to simulate this sensor.

**Kind**: instance method of <code>[Sensor](#Sensor)</code>  

| Param | Description |
| --- | --- |
| callback | The simulator's callback. |

<a name="Sensor+json"></a>

### sensor.json() ⇒ <code>Object</code>
Returns the sensor as a JSON payload for announcements.

**Kind**: instance method of <code>[Sensor](#Sensor)</code>  
<a name="SensorCollection"></a>

## SensorCollection
**Kind**: global class  

* [SensorCollection](#SensorCollection)
    * [new SensorCollection()](#new_SensorCollection_new)
    * [.add(payload, callback)](#SensorCollection+add)
    * [.remove(payload)](#SensorCollection+remove)
    * [.json()](#SensorCollection+json) ⇒ <code>Array</code>

<a name="new_SensorCollection_new"></a>

### new SensorCollection()
Creates an empty sensors collection.

<a name="SensorCollection+add"></a>

### sensorCollection.add(payload, callback)
Adds a payload to the collection and sets a callback for simulation scheduling (timer).

**Kind**: instance method of <code>[SensorCollection](#SensorCollection)</code>  

| Param |
| --- |
| payload | 
| callback | 

<a name="SensorCollection+remove"></a>

### sensorCollection.remove(payload)
Removes a sensor based on a payload.

**Kind**: instance method of <code>[SensorCollection](#SensorCollection)</code>  

| Param | Description |
| --- | --- |
| payload | A user payload with a name attribute. |

<a name="SensorCollection+json"></a>

### sensorCollection.json() ⇒ <code>Array</code>
Creates a JSON payload for the entire collection.

**Kind**: instance method of <code>[SensorCollection](#SensorCollection)</code>  
**Returns**: <code>Array</code> - The JSON payload.  
