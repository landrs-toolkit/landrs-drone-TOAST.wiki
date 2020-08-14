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

#### Storage of data during flight

#### Post flight operations


 

