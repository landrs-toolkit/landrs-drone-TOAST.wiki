### Basic idea
The Data acquisition model is based around a sensor class based on ideas and some code from Teus Hagen's MySense, https://github.com/teusH/MySense/tree/master/RPi. The sensor class, ```data_acquisition_sensor```, contains configuration data,
```
        self.CONFIG = {
            'id': "mySensor",      # sensor id
            'input': False,      # no temp/humidity sensors installed
            'type': 'AlphaSense',  # type of the chip eg BME280 Bosch
            'fields': ['nh3'],   # gas nh3, co, no2, o3, ...
            'units': ['ppm'],   # PPM, mA, or mV
            'calibrations': [['nh3', 0, 1]],  # calibration factors, here order 1
            'sensitivity': [[4, 20, 100]],  # 4 - 20 mA -> 100 ppm
            'filter': None,     # data stream filter
            # bus addresses
            'interface': {'type': 'i2c', 'address': '0x48'},
            'interval': 30,      # read dht interval in secs (dflt)
            'bufsize': 20,       # size of the window of values readings max
            'sync': False,       # use thread or not to collect data
            'debug': False,      # be more versatile
            'raw': False,        # no raw measurements displayed
            'fd': None,          # input handler
            'output_template': None,    # template to create combinrd output 
            'output_field': None        # output field name
        }
```
to allow us to acquire data via means specific to the sensor.

There also exists sub-class of the sensor, ```data_acquisition_mavlink``` that handles MavLink serial data streams.

### Data logging
The main data logging loop ```data_acquisition``` keeps a python list of sensors for which it calls the ```start```, ```stop```, ```loop``` and ```update``` functions for each sensor within the acquisition loop.
