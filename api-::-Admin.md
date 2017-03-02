## Classes

<dl>
<dt><a href="#Admin">Admin</a></dt>
<dd><p>Client object for an administration usage</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#defaultParams">defaultParams</a> : <code>Object</code></dt>
<dd><p>Default usernames when not specified to constructor</p>
</dd>
<dt><a href="#Privilege">Privilege</a> : <code>Object</code></dt>
<dd><p>Privilege levels</p>
</dd>
<dt><a href="#defaultCallback">defaultCallback</a> : <code>Object</code></dt>
<dd><p>Default callbacks when not specified to operations</p>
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

<a name="Admin"></a>

## Admin
Client object for an administration usage

**Kind**: global class  

* [Admin](#Admin)
    * [new Admin(url, args)](#new_Admin_new)
    * [.createUser(username, password, privilege, callback)](#Admin+createUser)
    * [.deleteUser(username, callback)](#Admin+deleteUser)
    * [.on(event, callback)](#Admin+on)

<a name="new_Admin_new"></a>

### new Admin(url, args)
An admin-privileged client.


| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | The URL of our custom broker |
| args | <code>Object</code> | Parameters to our client.                      - username {string} (default : "anonymous")                      - password {string} (default : "anonymous")                      - adminEventTopic {string} (default : "admin") |

<a name="Admin+createUser"></a>

### admin.createUser(username, password, privilege, callback)
Sends a command to the broker to create a new user with given parameters.
We're based on TLS/HTTPS to encrypt the request.

**Kind**: instance method of <code>[Admin](#Admin)</code>  

| Param | Type | Description |
| --- | --- | --- |
| username | <code>string</code> | The desired username |
| password | <code>string</code> | The desired password |
| privilege | <code>string</code> | The desired privilege. It can be :                           - Privilege.ADMIN_USER                           - Privilege.MODERATOR                           - Privilege.USER |
| callback | <code>Object</code> | Object including the callbacks on error and success or the operation.                          Should including onSuccess and onError attributes. |

<a name="Admin+deleteUser"></a>

### admin.deleteUser(username, callback)
Sends a command to the broker to delete the user.

**Kind**: instance method of <code>[Admin](#Admin)</code>  

| Param | Type | Description |
| --- | --- | --- |
| username | <code>string</code> | The account's username to delete |
| callback | <code>Object</code> | Object including the callback on error and success or the operation.                          Should including onSuccess and onError attributes. |

<a name="Admin+on"></a>

### admin.on(event, callback)
Specifies callback on message received from the broker

**Kind**: instance method of <code>[Admin](#Admin)</code>  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>string</code> | Type of event to catch |
| callback | <code>function</code> | Callback when event happens |

<a name="defaultParams"></a>

## defaultParams : <code>Object</code>
Default usernames when not specified to constructor

**Kind**: global constant  
<a name="Privilege"></a>

## Privilege : <code>Object</code>
Privilege levels

**Kind**: global constant  
<a name="defaultCallback"></a>

## defaultCallback : <code>Object</code>
Default callbacks when not specified to operations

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
