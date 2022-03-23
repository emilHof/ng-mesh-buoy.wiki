To configure the config import `import config.config as config` in your main.py.

Once you have done so, specify the serial port and transmission rate of your radio and other sensors.  
To do this create a dictionary using in the form of:  
`dictionary_name = {  
                    "port": "your_port",  
                    "rate": int   
                    }`