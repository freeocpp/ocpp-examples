# OCPP 1.6 error codes

A station reports these in `errorCode` of `StatusNotification`.

## ConnectorLockFailure

The station could not lock or unlock the plug in its socket. Without a secure lock it will not start charging, and after charging the plug may stay stuck.

**Common causes**

- the plug is not fully inserted or the cable pulls on it
- dirt, ice or a foreign object in the socket
- a worn or jammed lock actuator

**What to check**

1. Push the plug in fully, take the strain off the cable and try again.
2. Send UnlockConnector and listen for the lock moving.
3. If the error returns with different cables, the lock actuator needs servicing.

## EVCommunicationError

The station cannot communicate with the car. With AC this means the control signal in the cable (Mode 3), with DC the digital exchange between car and charger.

**Common causes**

- a damaged cable or dirty signal contacts
- software of the car and the station that do not match
- a sleeping car or scheduled charging

**What to check**

1. Unplug the car, wait a minute and plug it in again.
2. Try another car and another cable. That is the quickest way to see which side has the problem.
3. If only one car model is affected, look for firmware updates for the station and the car.

## GroundFailure

The protection detected leakage current, meaning current flowing where it should not. This is a safety error and must never be bypassed.

**Common causes**

- moisture in the socket, plug or housing
- damaged insulation of the cable or the installation
- a fault in the car

**What to check**

1. Stop charging and do not touch damaged parts.
2. Check from a distance whether the cable and socket are wet or cracked.
3. Have an electrician measure the insulation and test the protection. If only one car triggers the error, the car needs checking.

## HighTemperature

The temperature in the station exceeded the permitted limit. Stations usually reduce the power first and stop charging only after that.

**Common causes**

- direct sun and poor airflow
- clogged filters or a failed fan
- loose or burnt contacts that heat up under load

**What to check**

1. Clear the ventilation openings and check filters and fans.
2. Compare the times of the errors with temperature and sunlight.
3. If the error also appears on cool days, an electrician should check terminals and contacts.

## InternalError

A hardware or software component inside the station failed. The code alone does not say which one, so the info and vendorErrorCode fields matter most.

**Common causes**

- frozen software
- a failed or interrupted update
- a faulty module inside the station

**What to check**

1. Note the vendorErrorCode before you restart the station.
2. Send a Soft Reset and, if that does not help, a Hard one.
3. If the error returns, look for newer firmware and give the code to the manufacturer.

## LocalListConflict

The server sent a different decision for a card than the one in the station's local list. A driver may be accepted or refused contrary to what the panel shows.

**Common causes**

- the card was blocked or added on the server while the station's list is old
- a list update was sent with the wrong version
- the station used another server before

**What to check**

1. Check the list version with GetLocalListVersion.
2. Send the complete list again using SendLocalList with type Full.
3. If you do not need the list, turn it off with the LocalAuthListEnabled key.

## NoError

The station reports no error. The errorCode field is required in every StatusNotification, so NoError accompanies ordinary status changes.

**Common causes**

- an ordinary status change, for example Available to Preparing
- an earlier error has cleared and the station confirms it
- Faulted with NoError, when the manufacturer gives the cause only in its own fields

**What to check**

1. Look at the status field: Available with NoError means a healthy connector.
2. For Faulted with NoError, read info and vendorErrorCode.
3. Compare the time of NoError with the previous error. That is how long the fault lasted.

## OtherError

An error that fits none of the standard codes. The real information is in the info and vendorErrorCode fields.

**Common causes**

- a pressed emergency stop
- an open housing or an impact sensor
- a fault specific to the model

**What to check**

1. Read the vendorErrorCode and look it up in the station manual.
2. Check the emergency stop and the housing door.
3. If the manual says nothing, send the manufacturer the whole StatusNotification message.

## OverCurrentFailure

More current flowed than the protection allows, so it tripped. The cause may be in the settings, the installation or the car.

**Common causes**

- a current limit set higher than the installation allows
- a car drawing more than the station offers
- a short circuit or a damaged cable

**What to check**

1. Compare the station's current limit with the rating of the breaker in the switchboard.
2. Lower the limit with SetChargingProfile and see whether the error disappears.
3. Do not keep switching the breaker back on. Repeated trips must be checked by an electrician.

## OverVoltage

The voltage rose above the permitted level and the station paused charging to protect itself and the car.

**Common causes**

- high grid voltage, often at noon on sunny days with a lot of solar production
- a damaged or loose neutral conductor
- a surge, for example after a storm

**What to check**

1. Check the voltage of each phase in MeterValues at the time of the error.
2. If one phase is much higher than the others, switch the station off and call an electrician.
3. If the voltage rises regularly, report it to the grid operator together with the readings.

## PowerMeterFailure

The station cannot read its energy meter. Charging sometimes continues, but billing for such a session is unreliable.

**Common causes**

- interrupted communication with the meter
- a wrong meter address or type in the settings
- a broken meter

**What to check**

1. Check whether MeterValues still arrive and the energy increases.
2. After a meter or firmware change, compare the meter settings with the manual.
3. Review the sessions from that period by hand before billing them.

## PowerSwitchFailure

The station does not control the contactor or relay that puts voltage on the connector. This matters for safety, because the contacts may have welded together.

**Common causes**

- welded or worn contactor contacts
- no supply to the coil or faulty control
- frequent switching under heavy load

**What to check**

1. Take the connector out of use with ChangeAvailability.
2. Do not assume the connector is free of voltage.
3. Have a service technician check and replace the contactor.

## ReaderFailure

The station lost contact with its RFID card reader. Charging itself is usually possible if you start it remotely.

**Common causes**

- a frozen reader module
- a loose wire or moisture behind the front cover
- mechanical damage

**What to check**

1. Restart the station and check whether Authorize appears when you present a card.
2. Until it is repaired, start charging with RemoteStartTransaction.
3. If the error returns after a restart, the reader needs servicing.

## ResetFailure

The station received a Reset command but could not carry it out.

**Common causes**

- a session is running that the station cannot end safely
- a firmware update is in progress
- frozen software

**What to check**

1. End the session with RemoteStopTransaction and send Reset again.
2. Use Hard instead of Soft.
3. If that fails, an authorised person should disconnect and restore the power at the switchboard.

## UnderVoltage

The voltage dropped below the permitted level. This mostly happens under load, when the car starts drawing a lot of power.

**Common causes**

- a supply cable that is too thin or too long
- an overloaded grid connection or other large consumers
- a missing phase or a loose terminal

**What to check**

1. Compare the voltage in MeterValues before the start and during charging.
2. Lower the power and see whether the error disappears. If so, the supply is the problem.
3. An electrician should measure the voltage drop and check the terminals.

## WeakSignal

The mobile or Wi-Fi modem reports a weak signal. Charging works, but the station may drop out of the panel and send data late.

**Common causes**

- an underground garage or a metal housing
- a disconnected or badly placed antenna
- poor coverage of one mobile network

**What to check**

1. Check in the log how often the station disconnects.
2. Check the antenna or move it to a better place.
3. If possible, connect the station by Ethernet cable or use a SIM card from another network.
