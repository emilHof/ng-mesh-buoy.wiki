## Get started setting up your own buoy communication and DAQ interfaces:

1. [Initial Setup](https://github.com/emilHof/ng-mesh-buoy/wiki#initial-setup)
2. [Configuring the Config](https://github.com/emilHof/ng-mesh-buoy/wiki#configuring-the-config)
3. [Setup the Interfaces](https://github.com/emilHof/ng-mesh-buoy/wiki#set-up-the-interfaces)


## Initial Setup

Clone the repository or any branch of the repository by typing:

`git clone https://github.com/emilHof/ng-mesh-buoy.git`

to check out the main branch or,

`git clone --branch <branch_name> https://github.com/emilHof/ng-mesh-buoy.git`

to check out a specific branch.\
For example, checking out the **section3-comms-dev** branch would look like this:

`git clone --branch section3-comms-dev https://github.com/emilHof/ng-mesh-buoy.git`


## Configuring the Config

To configure the config import `config.config` in your `main.py` as such:

`import config.config as config` 

<p align="center">
  <img width="200" src="http://material-bread.org/logo-shadow.svg" alt="Material Bread logo">
</p> 

Once you have done so, specify the serial port and transmission rate of your radio and other sensors. To do this create a dictionary in the following form and initialize it with your specific parameters:    

`dictionary_name = { "port": "your_port", "rate": int }`  

Currently, the package only allows for the Radio and GPS to be added through dictionaries, but more will be added in the future. Alternatively, you could edit the conging.py file and specify your own sensor setup.

Once you have all your dictionaries pass them as parameters in:  

`config.set_config(your_radio_settings, your_gps_settings, ...)`  

You can also update single config parameters by targeting them specifically using: 
 
`config.set_specific("your_config_obj", "your_parameter", "your_value")`


## Set Up the Interfaces

Next import the interfaces you want to work with. This package has multiple interface classes which currently contain:

1. RadioInterface
2. GPSInterface
3. DBInterface

To import any of these interfaces, below your config import write:  

`from interfaces.your_interface import YourInterface`  

Ex: `from interfaces.radio import RadioInterface`

Once you have imported all your desired interface you can initialize an interface object by typing:  

`your_interface_obj = YourInterface()`

Ex: `xbee = RadioInterface()`