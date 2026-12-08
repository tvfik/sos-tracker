# sos-tracker
This is a short mini project, made with the help of the esp32-c3 and a gps module. The device is supposed to be a wearable for children, and will alert their parents in an event where the child would either press the SOS button, or were to simply wander out of the pre selected area in the neighbourhood. 

Features:
1. Show current location (live)
2. Set up geofence (sends a notification if stepped outside zone)
3. SOS feature (inbuilt button that can be used to call a sos signal)
4. Telegram notification

Components used:
1. XIAO Esp32-C3 with wifi
2. NEO-6M Gps module
3. push button
4. breadboard

Connections:
1. **NEO-6M VCC** → XIAO **5V**
2. **NEO-6M GND** → XIAO **GND**
3. **NEO-6M TXD** → XIAO **D7** (GPIO20, RX)
4. **NEO-6M RXD** → XIAO **D6** (GPIO21, TX)
5. **SOS button** → one leg to **D1** (GPIO3), the other leg to **GND** (internal pull-up, no resistor needed)
6. **Buzzer +** → **D9** (GPIO9), **Buzzer −** → **GND** (if the board won't boot, use D2 and set `PIN_BUZZER = 4`)
7. **Wi-Fi antenna** attached to the XIAO's antenna connector
8. **Power:** USB cable to a laptop or power bank


Software stack used:
1. Arduino IDE (firmware)
2. html (for the dashboard)
3. Github pages (for hosting the site online)
4. Mqtt (server)

How to get started:
1. Setup the connections with the connection diagram provided
2. Setup a hotspot with ssid: 'ChildSafe' and password 'child588'. The esp will automatically connect.
3. Open the dashboard page: https://tvfik.github.io/sos-tracker/

Setting up telegram bot:
1. In Telegram, open **@BotFather**, send `/newbot`, and follow the prompts. Copy the **bot token**.
2. Open your new bot, press **Start**, and send it any message (e.g. "hi").
3. In a browser, open `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates` and copy the number in `"chat":{"id": ...}` (your **chat ID**).
4. Open the dashboard, expand **Telegram (optional)**, and paste the **token** and **chat ID**.
5. Click **Run demo** to test. Zone-exit and SOS alerts should arrive in Telegram.
6. Keep the token private.
