# 1. Background

This feature is about avoiding e.g. a browser reload if a socket against QIX Engine is interrupted, or if the programmer wants to manually suspend an enigma.js socket for some time, and resume it again later. From the object API point of view, existing APIs fetched from enigma.js should be possible to continue being used, and will get a `changed` event triggered on them once the session is resumed.

# 2. General implementation

To start using this feature, the end-user needs to set `suspendOnClose` to `true` in the configuration.

## 2.1. Configuration

Two new configuration options:

* `config.session.suspendOnClose`: If `true`, a session `suspended` event will be triggered instead of session `closed`.
* `config.session.ttl`: A value in seconds that QIX Engine should keep the session alive after socket disconnect (only works if QIX Engine supports it).

## 2.2. Events

Two new events are introduced on the session object:

* `suspended`: Triggered when a session is first suspended. A data object with additional information is passed into the event handler (e.g. who initiated the suspension)
* `resumed`: Triggered when a session is first resumed

## 2.3. New APIs

Two new APIs on the session object:

* `suspend()`: Manually suspend a session, all requests into the session RPC instance should be on hold until session is resumed.
* `resume([onlyIfAttached])`: Resumes a session, optionally instruct to only allow resuming sessions that was re-attached (i.e. new QIX Engine sessions will not be allowed). 

## 2.4. Example: Retry on network disconnect

```js
enigma.getService('qix', {
  appId: 'foo',
  session: {
    ttl: 5,
    suspendOnClose: true
  }
}).then((qix) => {
  const app = qix.app;
  app.session.on('suspended', (data) => {
    console.log(`We got disconnected from socket, initiated by: ${data.iniator}`);
    if (data.iniator === 'network') {
      // try to resume once if we got disconnected because of network, if that fails,
      // give up and close the client-side session:
      app.session.resume().catch(() => app.session.close());
    } else {
      // close session directly if it was any other iniator:
      app.session.close();
    }
  });
  app.session.on('resumed', () => console.log('We are connected again \o/'));
  app.session.on('closed', () => console.log('Session is closed, it seems like we gave up'));
});
```

## 2.5. Example: Manual suspend/resume

```js
enigma.getService('qix', {
  appId: 'foo',
  session: {
    ttl: 30,
    suspendOnClose: true
  }
}).then((qix) => {
  qix.app.session.suspend().then(() => {
    // we are now disconnected
    setTimeout(() => {
      qix.app.session.resume().then(() => {
        // we are now connected again
      }).catch(() => app.session.close());
      // reconnect after 20 seconds:
    }, 20000);
  });
});
```

# 3. Implementation details

## 3.1. Implement `session.suspend()`

* Should close the RPC websocket
* Should keep all caches related to the session
* All requests triggered during suspend should be queued up (i.e. wait for a new socket)

## 3.2. Implement `session.resume([onlyIfAttached])`

* Should open and attach a new RPC websocket
* Should wait for the `notification:OnConnected` event, and based on that do:
  * if `params.qSessionState` is `SESSION_CREATED`, check `onlyIfAttached` first before continuing
  * if `SESSION_CREATED`: do `OpenDoc`, if `SESSION_ATTACHED` do `GetActiveDoc`
  * Iterate over object API cache, and do `GetObject` when `.type === 'GenericObject'` etc., updating all `.handle` refs
    * Using `Object.keys(schema.structs)`, strip them of any `Generic` prefix, and compare them to 
      `Object.keys(schema.structs.Doc)`'s `Get<structName>` methods, we can find the _get_ method for the given object API type
    * Types `Field` and `GenericVariable` is unsupported (should be considered "failed to get handle", see below)
  * Once an object API is updated, trigger `changed` event on it
    * if we fail to get a handle, assume the object no longer exist (trigger `closed` event)
* If there is no `OnConnected` notification in X seconds, timeout and reject the `resume()` promise with "timeout"

## 3.3 Adjust `session.close()`

* Triggering this method should never trigger the suspend/resume logic (becomes infinite loop if so)