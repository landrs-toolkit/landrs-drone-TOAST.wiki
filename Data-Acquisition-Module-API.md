#### Concept
The TOAST testbed provides an integrated Data Acquisition Module to generate data for development purposes. Drone developers who want to use TOAST could leverage their existing Data Acquisition Backend if there existed a suitable API specification. This would leave the user to solve the problem of converting the data in their internal storage to RDF triples. An example of using TARQL to produce RDF triples from a CSV produced from a drone flight can be found at https://github.com/charlesvardeman/SOSA_K30sensor.

#### Approach
To test the idea of external Data Acquisition Modules the TOAST framework was modified to call its integrated Data Acquisition Module via an API thus potentially allowing one instance of TOAST to emulate a Data Acquisition Module (DAM) for a second instance of TOAST. A branch **data_aquire_separate** was created for this purpose.

#### API
The API provides an additional endpoint to access the DAM
```
/api/v1/data_acquisition
```
The endpoint consumes JSON packages for multiple functions.

##### Initialize DAM
Use the _set_oc_sensor_ action to initialize the system. This should include the Observation Collection URI, the list of sensors to be read and metadata for the sensor. We also include the URI for the dataset or storage graph.
```
{
	'action': 'set_oc_sensor',
	'observation_collection': 'http://127.0.0.1:5001/id/EgMMy6zHRUS7kqPk3Y3P6w',
	'sensors': [{
		'sensor': 'http://127.0.0.1:5001/id/CfJDfMLMTu2ZcfMcGADlYg'
	}],
	'dataset': 'http://127.0.0.1:5001/id/XQJKHWwFTcWM76PTCXuKOw',
	'instance_data': {
		'sensor': {
			'units': 'http://qudt.org/1.1/vocab/unit#PPM',
			'id': 'CO2-1431'
		}
	}
}
```

##### Select Mavlink comms port
```
{'action': 'setport', 'comms_ports': '/dev/ttyACM0'}
```

##### Start acquiring data
```
{'action': 'start'}
```

##### Stop acquiring data
```
{'action': 'stop'}
```


