# Tasmota / OTBR configuration notes

The tested setup used the original square Sonoff ZBBridge with Tasmota forwarding UART data over TCP port **8888**. The EFR32 RCP used USART0, PB1/PB0 at **115200 baud without hardware flow control**.

In the Home Assistant OpenThread Border Router app, the following **illustrative** configuration concepts were used:

```yaml
baudrate: "115200"
flow_control: false
network_device: "<TASMOTA-IP>:8888"
```

`<TASMOTA-IP>` is deliberately a placeholder. It is not a copy/paste-ready YAML value. Consult the current HA OTBR app options and its TCP forwarding requirements.

**Do not publish:** a private LAN address if it identifies the installation, any Thread network dataset, WPA credentials, Matter fabric data, network keys or private device dumps.

Before publishing the setup procedure, capture and validate the **actual** Tasmota serial/TCP startup and GPIO template commands. Do not assume the ESPHome port **6638** described by the Moxnatiy project also applies to the Tasmota setup: it does not.

Keep the original production Zigbee coordinator and this experimental Thread RCP independent.
