## Classes

<dl>
<dt><a href="#TypeError">TypeError</a></dt>
<dd></dd>
<dt><a href="#SensorDataType">SensorDataType</a></dt>
<dd></dd>
</dl>

<a name="TypeError"></a>

## TypeError
**Kind**: global class  
<a name="new_TypeError_new"></a>

### new TypeError(message)
Custom error type for typing.


| Param |
| --- |
| message | 

<a name="SensorDataType"></a>

## SensorDataType
**Kind**: global class  

* [SensorDataType](#SensorDataType)
    * [new SensorDataType(params)](#new_SensorDataType_new)
    * _instance_
        * [.value()](#SensorDataType+value) ⇒ <code>\*</code>
        * [.json()](#SensorDataType+json) ⇒ <code>Object</code>
    * _static_
        * [.id()](#SensorDataType.id) ⇒ <code>string</code>

<a name="new_SensorDataType_new"></a>

### new SensorDataType(params)
Base constructor for all data types.


| Param | Description |
| --- | --- |
| params | A JSON payload containing the type's parameters. |

<a name="SensorDataType+value"></a>

### sensorDataType.value() ⇒ <code>\*</code>
**Kind**: instance method of <code>[SensorDataType](#SensorDataType)</code>  
**Returns**: <code>\*</code> - A random value for the type.  
<a name="SensorDataType+json"></a>

### sensorDataType.json() ⇒ <code>Object</code>
**Kind**: instance method of <code>[SensorDataType](#SensorDataType)</code>  
**Returns**: <code>Object</code> - The type as a JSON payload.  
<a name="SensorDataType.id"></a>

### SensorDataType.id() ⇒ <code>string</code>
**Kind**: static method of <code>[SensorDataType](#SensorDataType)</code>  
**Returns**: <code>string</code> - A string type identifier.  
