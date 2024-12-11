LVGLPlayer allows you to use three Gamepad controllers for its GUI operations -- Sony DualSense, DualShock4 and 8BitDo Zero 2. Only Bluetooth connection is supported.

## Pairing
To connect gamepad, at first, you need to pair it with LVGLPlayer.

1. Swipe LCD screen downward and bring setup screen. You'll see black colored Bluetooth Icon button.

    ![setup_nocon](https://github.com/user-attachments/assets/65528449-487b-47fa-9c02-b6ff17b7a779)

2. Press Bluetooth Icon button, then LVGLPlayer starts device scanning and try to find compatible gamepad device.

    ![setup_scan](https://github.com/user-attachments/assets/17957a98-9b44-4c23-a9dd-f7399a151bfd)

3. Once gamepad has found and successfully paired, LVGLPlayer will connect to your gamepad and Bluetooth Icon changes to blue color and HID button appears. On the top of LCD screen, small bluetooth icon is shown. For DualSense and DualShock4 controllers, battery level is also shown as an icon.

    ![setup_hid](https://github.com/user-attachments/assets/ada6eb5d-cf48-48a1-89ff-429a8a88010d)

4. Swipe LCD screen upward to restore previous screen.

To start paring mode on GamePad:

- DualSense and DualShock4, keep press `Share+PS` button for threes seconds.
- For 8BitDuo Zero2, you need to use MacOS mode. Press `A+start` to power-on. Then, press `select` for three seconds to enter pairing mode.

## LVGL Key mapping


| DualSense<br>DualShock4 | 8BitDo Zero 2 | LVGL Key |
| ------ | -------- |-------|
| Up | UP | LV_KEY_UP |
| Down | Down | LV_KEY_DOWN |
| Left | Left | LV_KEY_PREV |
| Right | Right | LV_KEY_NEXT |
| Circle | A | LV_KEY_ENTER |
| Square | Y | LV_KEY_ENTER |
| Cross | B | LV_KEY_DEL |
| L1 | L | LV_KEY_LEFT |
| R1 | R | LV_KEY_RIGHT |

## DOOM Key mapping

| DualSense<br>DualShock4 | 8BitDo Zero 2 | Function |
| ------ | -------- | --- |
| Up | Up | Move forward |
| Down | Down | Move backward |
| Left | Left | Turn left |
| Right | Right | Turn right |
| Square | Y | Fire |
| Circle | A | Use |
| L1 | L | Prev weapon |
| R1 | R | Next weapon |
| L2 | N/A | Strafe left |
| R2 | N/A | Strafe right |
| PS | +start | Menu on/off |
| Create | -select | Map on/off |
