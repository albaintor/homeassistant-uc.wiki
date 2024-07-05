# HA websocket server
HA websocket implementation acts as a server and expects a client to send an authentication message with an access_token configured on HA (in the user section)
```json
{
  "type": "auth",
  "access_token": "XXX"
}
```
The the client can send any message : request API or subscription request to a given event type

# UC websockets
The integration driver acts like a websocket client that will send an authentication message (without any credentials) to the remote when the driver starts.
This message has to be sent to EACH (configured) remotes when the driver starts : problem is that HA runs as ws server not ws client so the HA websocket server cannot be used as an external driver, at least not directly 
Message when driver starts
```json
{"kind": "resp", "req_id": 0, "code": 200, "msg": "authentication", "msg_data": {}}
```

# Integration scenarios
## Replace existing websocket messages by customs
In this scenario, the HA integration remains as implemented, except that we replace all the standard requests and subscriptions by custom ones that will be handled by the custom HA component.
+ Easiest scenario
+ Only necessary data will be streamed/notified to the remote by the HA component
+ Works on all HA setups and "HA core" compatible
- Maintain the HA integration on remote core
- New features will require a firmware update

## Minimal integration on remote side with proxy integration
In this scenario, the HA integration will act like a proxy from HA custom component, except the initial setup flow to find and configure the HA instance (but the other setup flows will be handled by the HA component), the list of available or subscribed entities. Nothing will be stored on remote side except the HA token
+ Minimal work and logic on remote side
+ Updates are handled on custom component
+ Works on all HA setups and "HA core" compatible
- Still something running on the remote
- Some work to do...

## External integration on HA side
In this scenario, the HA integration will raise websocket clients that will connect to each (configured) remotes

+ Less work than previous scenario : ucapi already handles the client messages although some adaptations should be done
+ Nothing to develop on remote side
- Blocking to integrate HA core (spawn ws clients on another port) ? 
- Can we spawn as many ws clients as configured remotes while using the same port ?

