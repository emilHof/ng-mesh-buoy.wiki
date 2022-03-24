## Get started setting up your own buoy communication and DAQ interfaces:

1. [Initial Setup](https://github.com/emilHof/ng-mesh-buoy/wiki#get-started-setting-up-your-own-buoy-communication-and-daq-interfaces)
2. [Configuring the Config](https://github.com/emilHof/ng-mesh-buoy/wiki/Configuring-the-Config)
3. [Setup the Interfaces](https://github.com/emilHof/ng-mesh-buoy/wiki/Setup-the-Interfaces)


## Initial Setup

Clone the repository or any branch of the repository by typing:

`git clone https://github.com/emilHof/ng-mesh-buoy.git`

to check out the main branch or,

`git clone --branch <branch_name> https://github.com/emilHof/ng-mesh-buoy.git`

to check out a specific branch.\
For example, checking out the **section3-comms-dev** branch would look like this:

`git clone --branch section3-comms-dev https://github.com/emilHof/ng-mesh-buoy.git`


## Configuring the Config

To configure the config import `import config.config as config` in your main.py.

Once you have done so, specify the serial port and transmission rate of your radio and other sensors. To do this create a dictionary in the form of `dictionary_name = { "port": "your_port", "rate": int }` and initialize it with your specific parameters.
Currently, the package only allows for the Radio and GPS to be added through dictionaries, but more will be added in the future. Alternatively, you could edit the conging.py file and specify your own sensor setup.

Once you have all your dictionaries pass them as parameters in `config.set_config(your_radio_settings, your_gps_settings, ...)`. You can also update single config parameters by targeting them specifically using `config.set_specific("your_config_obj", "your_parameter", "your_value")`.


## Set Up the Interfaces

Next import the interfaces you want to work with. This package has multiple interface classes which currently contain:

1. RadioInterface
2. GPSInterface
3. DBInterface

To import any of these interfaces write `from interfaces.your_interface import YourInterface` below your config import.

Ex: `from interfaces.radio import RadioInterface`

Once you have imported all your desired interface you can initialize an interface object by typing `your_interface_obj = YourInterface()`.

Ex: `xbee = RadioInterface()`