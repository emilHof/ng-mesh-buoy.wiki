## Get started setting up your own buoy communication and DAQ interfaces:

1. [Initial Setup](https://github.com/emilHof/ng-mesh-buoy/wiki#initial-setup)
2. [Configuring the Config](https://github.com/emilHof/ng-mesh-buoy/wiki#configuring-the-config)
3. [Setup the Interfaces](https://github.com/emilHof/ng-mesh-buoy/wiki#set-up-the-interfaces)


## Initial Setup

Clone the repository or any branch of the repository by typing:
```bash
git clone https://github.com/emilHof/ng-mesh-buoy.git
```

to check out the main branch or,
```bash
git clone --branch <branch_name> https://github.com/emilHof/ng-mesh-buoy.git
```

to check out a specific branch.\
For example, checking out the **section3-comms-dev** branch would look like this:
```bash
git clone --branch section3-comms-dev https://github.com/emilHof/ng-mesh-buoy.git
```

## Configuring the Config

To configure the config import `config.config` in your `main.py` as such:
```python
import config.config as config
``` 

Once you have done so, specify the serial port and transmission rate of your radio and other sensors. To do this create a dictionary in the following form and initialize it with your specific parameters:    
```python
dictionary_name = { "port": "your_port", "rate": int }
```  

Currently, the package only allows for the Radio, GPS, and Database to be added through dictionaries, but more may be added in the future. Alternatively, you could edit the conging.py file and specify your own sensor setup.

Once you have all your dictionaries pass them as parameters in:  
```python
config.set_config(your_radio_settings, your_gps_settings, your_db_config)
```  

You can also update single config parameters by targeting them specifically using: 
```python
config.set_specific("your_config_obj", "your_parameter", "your_value")
```

## Set Up the Interfaces

Next import the interfaces you want to work with. This package has multiple interface classes which currently contain:

1. RadioInterface
2. GPSInterface
3. DBInterface
4. RFIDInterface

To import any of these interfaces, below your config import write:  
```python
from interfaces.your_interface import YourInterface
```

For example:
```python
from interfaces.radio import RadioInterface
```

Once you have imported all your desired interface you can initialize an interface object by typing:  
```python
your_interface_obj = YourInterface()
```

For example:
```python
xbee = RadioInterface()
```

Lastly, you will also want to import a the cli and the message_handler:
```python
from pkg.handlers.message_handler import MessageHandler
from pkg.ui.cli import RadioCLI

```
And then initialize them:
```python
msg_handler = MessageHandler(in_queue, dep_queue, print_queue, gps=False)
cli = RadioCLI()
```
*Note that the message handler takes a boolean parameter to to specify whether or not a GPS is connected.*

## Async Setup
After you have initialized all of your components, you gather them with the builtin `asincio.gather()` method:

```python
await asyncio.gather(
        msg_handler.handle_msg(),
        radio.radio_open(),
        radio.sender(),
        cli.cli()
    )
```
