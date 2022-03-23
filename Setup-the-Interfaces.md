Next import the interfaces you want to work with. This package has multiple interface classes which currently contain:

1. RadioInterface
2. GPSInterface
3. DBInterface

To import any of these interfaces write `from interfaces.your_interface import YourInterface` below your config import.

Ex: `from interfaces.radio import RadioInterface`

Once you have imported all your desired interface you can initialize an interface object by typing `your_interface_obj = YourInterface()`.

Ex: `xbee = RadioInterface()`