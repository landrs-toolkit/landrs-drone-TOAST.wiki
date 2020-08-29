### SITL
1. Clone repo, ```https://github.com/landrs-toolkit/docker4sitl.git``` 
1. Change directory, ```cd docker4sitl```
1. Build container, ```docker build -t docker4sitl src/.```
1. Run container, ```./startSITLSimulator_MACOSX.sh plane --console --map```
1. Add port for TOAST to connect to, ```output add tcpin:0.0.0.0:5761```
1. You need X-windows for this to work, such as XQuartz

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
1. Click ```Start```, should log data from SITL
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

<id/NQYfrH7iR4C2bEdgK0WIQw> a sosa:Observation ;
    sosa:hasResult [ a qudt-1-1:QuantityValue ;
            qudt-1-1:numericValue 4.065e+02 ;
            geosparql:hasGeometry [ a geosparql:Geometry ;
                    geosparql:asWKT "POINT(-35.3632621 149.1652373 583.95)"^^geosparql:wktLiteral ] ] ;
    sosa:madeBySensor <id/CfJDfMLMTu2ZcfMcGADlYg> ;
    sosa:resultTime [ a xsd:dateTime ;
            xsd:dateTimeStamp "2020-08-28T18:52:13.373302"^^xsd:dateTime ] .

<id/ytC74Fr-SXSdTuwOX5MpDg> a sosa:Observation ;
    sosa:hasResult [ a qudt-1-1:QuantityValue ;
            qudt-1-1:numericValue 3.119e+02 ;
            geosparql:hasGeometry [ a geosparql:Geometry ;
                    geosparql:asWKT "POINT(-35.363262 149.16523709999998 584.14)"^^geosparql:wktLiteral ] ] ;
    sosa:madeBySensor <id/CfJDfMLMTu2ZcfMcGADlYg> ;
    sosa:resultTime [ a xsd:dateTime ;
            xsd:dateTimeStamp "2020-08-28T18:51:53.460498"^^xsd:dateTime ] .
```
