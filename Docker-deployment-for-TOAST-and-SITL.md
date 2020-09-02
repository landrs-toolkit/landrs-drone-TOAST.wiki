### SITL
1. Clone repo, ```https://github.com/landrs-toolkit/docker4sitl.git``` 
1. Change directory, ```cd docker4sitl```
1. Build container, ```docker build -t docker4sitl src/.```
1. Run container, ```./startSITLSimulator_MACOSX.sh plane --console --map```
1. Add port for TOAST to connect to, type or paste ```output add tcpin:0.0.0.0:5761``` in the console window.
1. You need X-windows for this to work, such as XQuartz
1. For MAC requires socat, install with ```brew install socat```.
Run with,
```
$ ./startSITLSimulator_MACOSX.sh copter --console --map
```

### TOAST
1. Clone TOAST repo, ```git clone https://github.com/landrs-toolkit/landrs-drone-TOAST.git```
1. Change directory, ```cd landrs-drone-TOAST```
1. Build container, ```docker build --no-cache --tag toast:1.0 .```
1. Run container, ```docker run --publish 8000:5000 -dit --name toaster toast:1.0```
1. Point browser at TOAST, ```http://127.0.0.1:8000```

### Run TOAST
1. From main page at ```http://127.0.0.1:8000```, select ```Flights:	Create Flight from SHACL file```
1. Fill out form, then select ```create flight```, should look like, [[images/Form_screen.png]]
1. Click LANDRS logo to return to main page
1. Click ```Start```, should log data from SITL. You can see this activity in the TOAST terminal window.
1. To view data click link below ```Select Flight Dataset```. Should resemble,
```
@base <http://127.0.0.1:8000/> .
@prefix geosparql: <http://www.opengis.net/ont/geosparql#> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix qudt-1-1: <http://qudt.org/2.1/schema/qudt#> .
@prefix sosa: <http://www.w3.org/ns/sosa/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<id/0JISV_3yR0amY81J9sFxRA> a sosa:ObservationCollection ;
    prov:endedAtTime "2020-08-28T18:52:15.914892"^^xsd:dateTime ;
    prov:startedAtTime "2020-08-28T18:51:53.460498"^^xsd:dateTime ;
    sosa:hasMember <id/FAPlstm_Rxa8g13GVcfopg>,
        <id/NQYfrH7iR4C2bEdgK0WIQw>,
        <id/ytC74Fr-SXSdTuwOX5MpDg> ;
    sosa:madeBySensor <id/CfJDfMLMTu2ZcfMcGADlYg> .

<id/FAPlstm_Rxa8g13GVcfopg> a sosa:Observation ;
    sosa:hasResult [ a qudt-1-1:QuantityValue ;
            qudt-1-1:numericValue 3.803e+02 ;
            geosparql:hasGeometry [ a geosparql:Geometry ;
                    geosparql:asWKT "POINT(-35.363262 149.1652372 584.07)"^^geosparql:wktLiteral ] ] ;
    sosa:madeBySensor <id/CfJDfMLMTu2ZcfMcGADlYg> ;
    sosa:resultTime [ a xsd:dateTime ;
            xsd:dateTimeStamp "2020-08-28T18:52:03.377549"^^xsd:dateTime ] .
...
```
6. You can look at the generated graph in Postman with ```GET http://127.0.0.1:5000/id/landrs_test```. Sample,
```
<id/LX-rx1vFRpex0U10fgkDMA> a sosa:ObservationCollection ;
    rdfs:label "A,flight_collection" ;
    dct:description "z" ;
    prov:wasInformedBy <id/P1Ggn9U5QgS9JN6tYgNVUQ> ;
    sosa:hasFeatureOfInterest dbr:Atmosphere_of_Earth ;
    sosa:madeBySensor <id/CfJDfMLMTu2ZcfMcGADlYg>,
        <id/htxS2UJRTaO3yFuAfML3WQ> ;
    sosa:observedProperty <id/Yepzpx1aSOKxUGZVJQnpew>,
        <https://www.ebi.ac.uk/chebi/searchId.do?chebiId=CHEBI:16526> ;
    sosa:qualifiedAssociation <id/a_OiVurzTd6-x69xnhPP6w> ;
    sosa:usedProcedure <id/YzecG1soQsWxzaE9HJiPQA> .

<id/M0JCNDZBQkUtNDhBQy00RjlDLUE5NkUtNDM1NUMwNTM1RUJCCg==> a sosa:Observation ;
    sosa:hasResult [ a qudt-2-1:QuantityValue ;
            qudt-2-1:numericValue 3.408113e+02 ;
            qudt-2-1:unit qudt-unit-2-1:PPM ] ;
    sosa:resultTime "2020-07-12T18:08:30.498986"^^xsd:dateTimeStamp .
```
Note that data is linked, i.e. if you click on ```http://127.0.0.1/id/LX-rx1vFRpex0U10fgkDMA``` it will present a turtle file.

7. If you select ```SPARQL``` from the main page you can run standard SPARQL queries.
