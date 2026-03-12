
# evdev-mumble --help

Connected to Mumble D-Bus interface
usage: evdev-mumble.py [-h] [--device DEVICE] [--key KEY]

Send start/stop talking events to Mumble on key presses

options:
  -h, --help       show this help message and exit
  --device DEVICE  Path to the input device to listen on
  --key KEY        The evdev key name that will trigger push-to-talk (e.g.
                   KEY_SPACE, KEY_F14)
