# OCPP 1.6 configuration keys in OCPP 2.0.1

OCPP 1.6 has flat configuration keys. OCPP 2.0.1 replaces them with a component and a variable, read with `GetVariables` and changed with `SetVariables`.

| OCPP 1.6 key | OCPP 2.0.1 component and variable |
|---|---|
| HeartbeatInterval | OCPPCommCtrlr.HeartbeatInterval |
| WebSocketPingInterval | OCPPCommCtrlr.WebSocketPingInterval |
| ConnectionTimeOut | TxCtrlr.EVConnectionTimeOut |
| MeterValueSampleInterval | SampledDataCtrlr.TxUpdatedInterval |
| MeterValuesSampledData | SampledDataCtrlr.TxUpdatedMeasurands |
| StopTxnSampledData | SampledDataCtrlr.TxEndedMeasurands |
| ClockAlignedDataInterval | AlignedDataCtrlr.Interval |
| MeterValuesAlignedData | AlignedDataCtrlr.Measurands |
| AuthorizeRemoteTxRequests | AuthCtrlr.AuthorizeRemoteStart |
| LocalAuthorizeOffline | AuthCtrlr.LocalAuthorizeOffline |
| LocalPreAuthorize | AuthCtrlr.LocalPreAuthorize |
| AuthorizationCacheEnabled | AuthCacheCtrlr.Enabled |
| LocalAuthListEnabled | LocalAuthListCtrlr.Enabled |
| AllowOfflineTxForUnknownId | AuthCtrlr.OfflineTxForUnknownIdEnabled |
| StopTransactionOnInvalidId | TxCtrlr.StopTxOnInvalidId |
| StopTransactionOnEVSideDisconnect | TxCtrlr.StopTxOnEVSideDisconnect |
| UnlockConnectorOnEVSideDisconnect | OCPPCommCtrlr.UnlockOnEVSideDisconnect |
| ChargeProfileMaxStackLevel | SmartChargingCtrlr.ProfileStackLevel |
| ChargingScheduleAllowedChargingRateUnit | SmartChargingCtrlr.RateUnit |
| SecurityProfile | SecurityCtrlr.SecurityProfile |
| AuthorizationKey | SecurityCtrlr.BasicAuthPassword |
