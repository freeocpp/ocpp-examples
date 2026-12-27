# OCPP 1.6 JSON messages

Each file holds one request and its response, exactly as they travel over the WebSocket.

## Station to server

| Message | What it does |
|---|---|
| [BootNotification](station-to-server/BootNotification.json) | Station starts and introduces itself |
| [Heartbeat](station-to-server/Heartbeat.json) | Station is alive and asks for the time |
| [StatusNotification](station-to-server/StatusNotification.json) | Connector status or an error |
| [Authorize](station-to-server/Authorize.json) | May this card charge? |
| [StartTransaction](station-to-server/StartTransaction.json) | Charging session starts |
| [MeterValues](station-to-server/MeterValues.json) | Readings during the session |
| [StopTransaction](station-to-server/StopTransaction.json) | Charging session ends |
| [DataTransfer](station-to-server/DataTransfer.json) | Vendor message |
| [DiagnosticsStatusNotification](station-to-server/DiagnosticsStatusNotification.json) | Progress of a log upload |
| [FirmwareStatusNotification](station-to-server/FirmwareStatusNotification.json) | Progress of a firmware update |

## Server to station

| Message | What it does |
|---|---|
| [RemoteStartTransaction](server-to-station/RemoteStartTransaction.json) | Start charging remotely |
| [RemoteStopTransaction](server-to-station/RemoteStopTransaction.json) | Stop charging |
| [UnlockConnector](server-to-station/UnlockConnector.json) | Unlock connector |
| [Reset](server-to-station/Reset.json) | Restart station |
| [ChangeAvailability](server-to-station/ChangeAvailability.json) | Connector availability |
| [GetConfiguration](server-to-station/GetConfiguration.json) | Read configuration |
| [ChangeConfiguration](server-to-station/ChangeConfiguration.json) | Change setting |
| [SetChargingProfile](server-to-station/SetChargingProfile.json) | Limit power |
| [ClearChargingProfile](server-to-station/ClearChargingProfile.json) | Remove power limits |
| [GetCompositeSchedule](server-to-station/GetCompositeSchedule.json) | Check active limit |
| [TriggerMessage](server-to-station/TriggerMessage.json) | Request a message |
| [ClearCache](server-to-station/ClearCache.json) | Clear card cache |
| [GetLocalListVersion](server-to-station/GetLocalListVersion.json) | Card list version |
| [SendLocalList](server-to-station/SendLocalList.json) | Send card list |
| [ReserveNow](server-to-station/ReserveNow.json) | Reserve connector |
| [CancelReservation](server-to-station/CancelReservation.json) | Cancel reservation |
| [DataTransfer](server-to-station/DataTransfer.json) | Vendor message |
| [GetDiagnostics](server-to-station/GetDiagnostics.json) | Download station logs |
| [UpdateFirmware](server-to-station/UpdateFirmware.json) | Update firmware |
