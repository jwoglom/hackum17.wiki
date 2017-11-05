## Pre-installation
Add any necessary ROMs to the installation by going to `hackum17/hackum/main/static`, and create a folder named `roms`. For any ROMs you would like to load, first use a Base 64 encoder (ex. [https://opinionatedgeek.com/Codecs/Base64Encoder](https://opinionatedgeek.com/Codecs/Base64Encoder)]) to convert it to a data URI string, and save it to a .txt file. Then, insert it into the `roms` folder. 

## Windows
1. Install and run Zadig ([http://zadig.akeo.ie/]).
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
6. Install redis in Windows Subsystem for Linux (WSL) i.e. bash.
```
# in bash.exe
apt-get install redis-server
```
7. Run redis in WSL. Since this will run indefinitely, we recommend performing this or the rest of your operations in a separate terminal tab.
```
# in bash.exe
redis-server
```
8. Run the web server.
```
./manage.py runserver on port 8000
```