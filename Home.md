Welcome to the smartblinds wiki!

# Product Requirements

* The control system shall support local operation (ex: physical button), in case of internet outage
* The mechanical system shall support manual operation, in case of power outage
* The control system shall maintain position until the first commanded position, then shall auto-home if needed
* The control system shall accept commands from IFTTT posted to AWS IoT
  * Open
  * Close
  * Set percentage
* The control system shall post events from AWS IoT to IFTTT after manual or automatic adjust
  * Position
* The control logic shall be implemented in a standalone process, commanded via inter-process communication from one-or-more sources: cloud, local buttons, command line app, etc.

# Raspberry Pi Zero Wireless Headless Setup

1. Download
   * Raspbian Jessie Lite operating system image ([link](https://www.raspberrypi.org/downloads/raspbian/))
   * Etcher for Windows ([link](https://etcher.io/))
2. Unzip everything. Run Etcher. Insert the SD card to your laptop. Select the file and write to the card.
3. ssh is disabled by default. To enable it, eject and reinsert the card. Your computer will see a small FAT boot partition. Create a file named "ssh" with no extension in the root of that folder.
4. wifi can be configured. Raspbian will copy wpa_supplicant.conf from the boot partition, so create a file that looks like
   ```
   network={
   ssid="_insert_ssid_"
   psk="_insert_password_"
   key_mgmt=WPA-PSK
   }
   ```
5. Install software
   ```
   sudo apt-get install git
   sudo apt-get install python
   sudo apt-get install python-dev
   sudo apt-get install python-pip
   pip install --user AWSIoTPythonSDK
   pip install --user boto3
   sudo apt-get install libzmq3-dev
   pip install --user pyzmq
   pip install --user tornado
   pip install --user jsonrpcserver
   ```

# Design of Control Software

# References

* [Amazon Web Services IoT](http://docs.aws.amazon.com/iot/latest/developerguide/iot-sdk-setup.html)
* [IFTTT Maker Channel](https://ifttt.com/maker_webhooks)
* [JSON-RPC Zmq](http://jsonrpcserver.readthedocs.io/en/latest/examples.html#zeromq)
* [JSON-RPC Specification](http://www.jsonrpc.org/specification)
* [Argument Parsing](https://docs.python.org/2/library/argparse.html)