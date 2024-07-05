# HA websocket server
HA websocket implementation acts as a server and expects a client to send an authentication message with an access_token configured on HA (in the user section)
```json
{
  "type": "auth",
  "access_token": "XXX"
}
```
The the client can send any message : request API or subscription request to a given event type

To expose an API through websocket (callable by the remote), you just have to declare the message type
```python
@websocket_api.require_admin
@websocket_api.websocket_command({vol.Required("type"): "uc/info"})
@callback
def ws_info(hass: HomeAssistant, connection: websocket_api.ActiveConnection, msg: dict) -> None:
    connection.send_result(
        msg["id"],
        {
            "config": hass.config.as_dict()
        },
    )
```
To send data to the remote, this is the same approach : define another message type like above except that we add the following code
```python
    @callback
    def forward_event(data: dict[any, any]) -> None:
        """Forward event to websocket subscription."""
        connection.send_event(
            msg["id"],
            data,
        )

    connection.subscriptions[msg["id"]] = coordinator.listen_event(
        action=forward_event,
        name="Entity update",
    )
    connection.send_result(msg["id"])
```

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

Pro

 + Easiest scenario
 + Only necessary data will be streamed/notified to the remote by the HA component
 + Works on all HA setups and "HA core" compatible

Cons

 - Maintain the HA integration on remote core
 - New features will require a firmware update

## Minimal integration on remote side with proxy integration
In this scenario, the HA integration will act like a proxy from HA custom component, except the initial setup flow to find and configure the HA instance (but the other setup flows will be handled by the HA component), the list of available or subscribed entities. Nothing will be stored on remote side except the HA token

Pro

 + Minimal work and logic on remote side
 + Updates are handled on custom component
 + Works on all HA setups and "HA core" compatible

Cons

 - Still something running on the remote
 - Some work to do...

## External integration on HA side
In this scenario, the HA integration will raise websocket clients that will connect to each (configured) remotes

Pro

 + Less work than previous scenario : ucapi already handles the client messages although some adaptations should be done
 + Nothing to develop on remote side

Cons

 - Blocking to integrate HA core (spawn ws clients on another port) ? 
 - Can we spawn as many ws clients as configured remotes while using the same port ?

