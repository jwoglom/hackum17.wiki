The Django Channels backend communicates with a client browser over a WebSocket connection. Once the client establishes a websocket connection, the client simply needs to parse the JSON data passed into the socket.onmessage callback.

The formats of these websocket messages are, in JSON format:

* "type": "poll_init" - information about the iClicker base initialization
  * "status": "trying" - Initializing the libusb driver and pyusb
  * "status": "finding" - Trying to find the iClicker base station
  * "status": "initializing" - Initializing the iClicker base station and listening for USB Commands
  * "status": "started" - The iClicker base station is listening, and data about iClicker button-presses will now be sent.

* "type": "start_poll_error" - A hardware or parsing exception occurred communicating with the base station.
  * "text": "..." - The error message from pyusb

* "type": "poll_response" - A poll response, or input from an iClicker device
  * "clicker_id": "..." - The hexadecimal iClicker ID shown when the device shows up. This is used to track users.
  * "click_time": "..." - An integer timestamp in UTC of when the button was pressed.
  * "seq_num": "..." - An integer value of the number of times the given clicker has inputted an answer, handled by the hardware. In our project this is ignored.
  * "response": "..." - A string of the response text given from the clicker, such as "A" or "ABC" (if multiple characters were entered in on the display.)

