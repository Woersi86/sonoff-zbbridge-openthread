# Known issues and observed behavior

## Sporadic radio TX timeouts

OpenThread Border Router debug logs have shown:

```text
radio tx timeout
RCP failure detected
Trying to recover
RCP recovery is done
```

Automatic recovery was observed without a full OTBR app restart in sampled logs. Several events occurred in clusters. A clean interval does not establish that the issue is permanently resolved.

Potential causes under investigation include RCP radio TX handling, packet buffering and the Wi-Fi/TCP/UART transport. **No root cause has been established.**

## HDLC errors in earlier testing

Some earlier debug captures contained intermittent HDLC frame decoding errors; a later sampled interval contained none. Do not claim these are permanently fixed without long-term observation.

## The Wi-Fi UART bridge is an experimental transport

Wi-Fi latency, Tasmota serial forwarding, RF coexistence and power supply quality may influence behavior. A typical ESP-hosted UART-over-TCP bridge is not equivalent to a short, dedicated USB serial connection.

## Validated capabilities

- One IKEA TIMMERFLOTTE Matter-over-Thread sensor was paired and reported temperature/humidity.
- One OTA update of the sensor firmware from 1.0.21 to 1.2.2 completed successfully; both measurements continued updating afterward.
- Sensor history showed a generally regular approximately five-minute reporting/change cadence over an overnight interval.

These observations are from a single installation and do not establish compatibility with all Thread devices or Home Assistant versions.
