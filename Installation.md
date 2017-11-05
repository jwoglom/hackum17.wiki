## Pre-installation
Add any necessary ROMs to the installation by going to `hackum17/hackum/main/static`, and create a folder named `roms`. Use the provided [`convert_rom.py`](https://github.com/jwoglom/hackum17/blob/master/hackum/main/static/convert_rom.py) script to convert the `.gb` or `.gbc` files into a format usable by the emulator. The ROM files appearing in the interface are specified, along with other options such as the name and key repetition, at the top of [`main.js`](https://github.com/jwoglom/hackum17/blob/master/hackum/main/static/main.js).

## Windows
1. Install and run Zadig ([http://zadig.akeo.ie/]), and hit Options->List All Devices
2. Choose "iClicker Base" and install the libusb-win32 driver.
3. Install Python virtual environment wrapper.
```
pip install virtualenvwrapper-win pypiwin32
```
4. Create a virtual environment, and open it if not already done.
```
mkvirtualenv hackum17
workon hackum17
```
5. Install necessary libraries for the server (pyusb, Django, channels, asgi_redis).
```
pip install -r requirements.txt
```
6. Install Redis in the [Windows Subsystem for Linux (WSL)](https://msdn.microsoft.com/en-us/commandline/wsl/about) i.e. bash. This is necessary because Redis is not officially supported on Windows.
```
# in bash.exe
sudo apt-get install redis-server
```
7. Run redis in WSL. Since this will run indefinitely, we recommend performing this or the rest of your operations in a separate terminal tab.
```
# in bash.exe
redis-server
```
8. Run the web server in the original tab (not bash).
```
./manage.py runserver on port 8000
```