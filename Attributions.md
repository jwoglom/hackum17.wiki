Original code for partial interpretation of iClicker signals (not including display management or other input modes) was from [https://github.com/siefkenj/iclickerpoll](https://github.com/siefkenj/iclickerpoll) under a GPL v3.0 license. This legacy codebase was extended to support:
* custom callbacks for iClicker responses
* recognition of alphanumeric and numeric data types beyond the A-E buttons on the device
* minimization of the self-imposed device delay between keypresses (using the alphanumeric poll type)
* custom welcome messages to client devices on startup via an additional USB HID message

Code for the JavaScript GameBoy/GameBoy Color emulator was from [https://github.com/taisel/GameBoy-Online](https://github.com/taisel/GameBoy-Online) under a MIT license. This codebase was extended to support:
* embedded use with automatic ROM loading, without use of menus
* programmatic key input from other applications