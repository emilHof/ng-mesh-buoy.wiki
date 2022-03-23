To configure the config import `import config.config as config` in your main.py.

Once you have done so, specify the serial port and transmission rate of your radio and other sensors. To do this create a dictionary in the form of `dictionary_name = { "port": "your_port", "rate": int }` and initialize it with your specific parameters.
Currently, the package only allows for the Radio and GPS to be added through dictionaries, but more will be added in the future. Alternatively, you could edit the conging.py file and specify your own sensor setup.

Once you have all your dictionaries pass them as parameters in `config.set_config(your_radio_settings, your_gps_settings, ...)`. You can also update single config parameters by targeting them specifically using `config.set_specific("your_config_obj", "your_parameter", "your_value")`.