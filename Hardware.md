## Requirements

To make effective use of the iClicker API, you will need the following:

1. One or more iClicker devices (available on Amazon or local campus bookstores)

2. One iClicker base station (can be requested from [iClicker's website](http://learn.iclicker.com/KitRequest.html), or purchased from a third-party seller like Amazon, eBay, etc.)

## Hardware IO

### iClicker

The iClicker features the following:
- Small LCD display
- 5 multiple-choice buttons labeled A through E
- Power button (hold to change receiver channel)
- Directional buttons (for numeric/alphanumeric input)
- Send/Delete buttons

The main restriction is that while there are directional buttons, most of these can only interact with the interface on the iClicker display, not sending signals by themselves. Thus in order to send input, either a letter button must be pressed, or a character/number must be chosen from the screen. This is available when the iClicker Poll is set into either numeric or alphanumeric modes, which is explained in more detail in the [[API|API]].

### iClicker Base

The iClicker base features the following:
- LCD display showing information such as raw poll results and/or the poll's timer
- 300ft+ range for iClicker reception
- Single USB connection to computers/laptops

In terms of technical performance, the iClicker website claims "votes are recorded in less than .01 seconds" and that it "accepts up to 750 responses per second in multiple choice mode, 600 responses per second in numeric mode, [and] 440 responses per second in alphanumeric mode" with up to 1500 users in the same room.
