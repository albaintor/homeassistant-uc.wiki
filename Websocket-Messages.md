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

TBC