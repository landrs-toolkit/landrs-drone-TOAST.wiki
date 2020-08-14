### The Problem
Using Knowledge Graphs to configure the data acquisition section of scientific drones provides the opportunity to provide both context to the data and allow constraints to be applied to the data to make sure the correct relationships are adhered to. 

When implementing the use of Knowledge Graphs in a drone environment it is tempting to hard code the graph manipulation using RDFLib. While this is straightforward, any changes to the knowledge graph will require code updates to mirror the change. This is particularly problematic when implementing immature ontologies such as LANDRS where rapid changes by the knowledge engineers would need to be followed by the software engineers.

### SHACL to the rescue
The Shapes Constraint Language (SHACL) is a language for validating RDF graphs against a set of conditions and can be used to validate graph implementations (i.e. the edge relationships are correct and there are the right number of them). It is also possible to use shape files as a prior to ensure compliance, and this has seen increased use in generating input forms that yield correctly formed data for generating graph node instances. 

### Concept
The LANDRS DroneDataBuddy software will be implemented as a thin layer between the drone hardware and the knowledge graphs. i.e. the code will be "knowledge graph agnostic" but provide the following abilities,
* auto-generate input forms for the user to configure the drone data acquisition process (i.e. set up missions)
* collect drone generated data and push to a compliant storage graph, or other "semantically" defined storage method.

We will use SHACL shape files to provide the graph agnostic functionality, it should be possible to change the knowledge graph without updating the software.

### Implementation
We will provide the example of implementing the KG for a flight/mission. This will have the following stages,
1. Form input for flight/mission generation, the user will be presented with a auto-generated form to populate with the required flight information
1. The flight, the drone will acquire data such as GPS, CO2 readings etc. which must be stored in a context compliant manner
1. Post flight finalization, after the flight the data must be updated with end times and added to data collections etc.

Each of these stages are documented below.

#### Form input for flight/mission generation
There are a number of problems to consider
1. Graph nodes will be partially configured, for example start and end times will not be known
1. We need to generate the relevant graph node instances for the flight. however these nodes need to connect to existing node instances of the KG, I have termed this the "boundary graph"

#### Approach
I have created a separate Shape graph to define the required nodes and the mandatory edges, and labeled the SHACL nodes as ```Flight_shape```. e.g.
```
landrs:Flight_ObservationCollectionShape
    a sh:NodeShape ;
    sh:targetClass sosa:ObservationCollection ;
    rdfs:label 'Flight_shape' ;
sh:property [
    sh:path prov:wasInformedBy ;
    sh:nodeKind sh:IRI ;
    sh:class landrs:Flight ;
    sh:severity sh:Violation ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
    sh:severity sh:Violation ;
] ...
```

I have labeled edges (defined by a ```sh:property```) that connect to "boundary nodes" with ```rdfs:label 'graph_boundary'```, e.g.
```
sh:property [
    sh:path rdfs:label ;
    sh:name 'flight_collection' ;
    sh:datatype xsd:string ;
    rdfs:label 'graph_boundary' ;
    sh:description 'Flight collection name' ;
    sh:defaultValue  '$flight_name,flight_collection' ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
    sh:severity sh:Violation ;
] ;
```
To determine the form inputs we just parse the graph for ```graph_boundary``` properties. The form can then be generated according to the type. e.g. ```sh:datatype xsd:string``` will generate a text box for input, ```sh:class sosa:ObservableProperty``` will generate an option list of available Observable Properties etc. We use ```sh:order``` to order the form elements and can have defaults using ```sh:defaultValue```.

There are a couple of enhancements, for example we need a mission file that we use to extract a geometry for the flight. This would work with a text input but is a poor user experience as you need to know the file location, we need an option box. I introduced a set of reserved keywords. In the software config. (ini) file,
```
mission_file = ../ardupilot/Tools/autotest/ArduPlane_Tests/Mission/
mission_file_mode = FILES
```
which matches SHACL,
```
sh:property [
    sh:path ssn:hasInput ;
    sh:name "mission_file" ;   
    sh:datatype xsd:string ;
    rdfs:label 'graph_boundary' ;
    sh:description 'Select mission file' ;
    sh:defaultValue '../ardupilot/Tools/autotest/ArduPlane_Tests/Mission/CMAC-soar.txt' ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
    sh:severity sh:Violation ;
    sh:order 2 ;
] ;
```
In this case when we see a reserved keyword we loom for its MODE and then change the form accordingly. We notice that we used ```sh:defaultValue``` to define our preferred file and the ini entry gives the file location to search for files.

#### Storage of data during flight

#### Post flight operations


 

