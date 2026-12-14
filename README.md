# ESP32-S3 SIP Headset

Firmware that turns an ESP32-S3 into a USB audio headset that registers with a SIP server and carries call audio over Wi-Fi.

## What it does

- Appears to a computer as a USB Audio Class device (`usb_device_uac` component).
- Plays and records audio through I2S.
- Registers with a SIP server, using digest authentication when the server asks for it.
- Sends and receives call audio as RTP packets encoded with G.711 (PCMU).

## Build

1. Install ESP-IDF 5.x.
2. Set the Wi-Fi network and SIP account details with `idf.py menuconfig`.
3. Build and flash:

```
idf.py set-target esp32s3
idf.py build flash monitor
```

The main code is in `main/my_headset_fw.c`.
