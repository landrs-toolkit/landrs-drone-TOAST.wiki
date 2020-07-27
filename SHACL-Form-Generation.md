### Objective
To allow the generation of class instances for DroneDataBuddy with auto generated input forms based on SHACL [W3C](https://www.w3.org/)[Shapes Constraint Language (SHACL)](https://www.w3.org/TR/shacl/). 

### shacl-form, target code-base
Shacl-form contains Python code that generates HTML + JS
webforms from given "shapes". The intention is to allow for the auto-generation of web UIs,
given only a logical expression of the required data that the UI is to
facilitate the input of. Additionally, this can convert submitted form
data back into RDF format.

#### Contacts
This work is being conducted by a
[Griffith University](https://griffith.edu.au) Industrial Placement
student at the [CSIRO](https://www.csiro.au).

**Laura Guillory**  
*Lead Developer*  
Griffith University Industrial Placement Student at CSIRO Land & Water  
<laura.guillory@griffithuni.edu.au>

**Nicholas Car**  
*Product Owner*  
Senior Experimental Scientist  
CSIRO Land & Water  
<nicholas.car@csiro.au>

### LANDRS Sensor Shape
#### SHACL
```
    landrs:sensorShape a sh:NodeShape ;
    sh:property [ #sosa:observes <http://sweetontology.net/propSpaceLocation#Position> ;
            sh:NodeKind sh:IRI ;
            sh:class sosa:ObservableProperty ;
            sh:minCount 1 ;
            sh:path sosa:observes ],
        [ #sosa:isHostedBy <id/Mjc2MzRlZWUtZGRiYS00ZjE5LThjMDMtZDBmNDFjNmQzMTY0Cg==> ;
            sh:NodeKind sh:IRI ;
            sh:class sosa:System ;
            sh:minCount 1 ;
            sh:path sosa:isHostedBy ],
        [ sh:NodeKind sh:IRI ;
            sh:class ssn-system:OperatingRange ;
            sh:path ssn-system:hasOperatingRange ],
        [ #schema:description "iSentek’s three-axis magnetometers use anisotropic magneto resistance (AMR)technology. They offer high spatial resolution, high precision and low power consumption performance. " ;
            sh:maxCount 1 ;
            sh:minCount 1 ;
            sh:or ( [ sh:datatype xsd:string ] [ sh:datatype rdf:langString ] ) ;
            sh:path schema:description ],
        [ #schema:name "iSentek Three-axis Magnetometer"@en ;
            sh:maxCount 1 ;
            sh:minCount 1 ;
            sh:or ( [ sh:datatype xsd:string ] [ sh:datatype rdf:langString ] ) ;
            sh:path schema:name ],
        [ #schema:identifier "ICM-20689" ;
            sh:maxCount 1 ;
            sh:minCount 1 ;
            sh:or ( [ sh:datatype xsd:string ] [ sh:datatype xsd:anyURI ] ) ;
            sh:path schema:identifier ] ;
    sh:targetClass landrs:Sensor .
```
#### Instance
```
    <id/MmUwNzU4ZDctOTcxZS00N2JhLWIwNGEtNWU4NzAyMzY1YWUwCg==> a landrs:Sensor ;
        rdfs:label "iSentek Three-axis Magnetometer"@en ;
         schema:description "iSentek’s three-axis magnetometers use anisotropic magneto resistance (AMR)technology. They offer high spatial resolution, high precision and low power consumption performance. " ;
         schema:identifier "ICM-20689" ;
         schema:name "iSentek Three-axis Magnetometer"@en ;
        schema:sameAs <http://www.isentek.com/en/the_product.php?pid=4> ;
        rdfs:comment "iSentek’s three-axis magnetometers use anisotropic magneto resistance (AMR)technology. They offer high spatial resolution, high precision and low power consumption performance. " ;
         sosa:isHostedBy <id/Mjc2MzRlZWUtZGRiYS00ZjE5LThjMDMtZDBmNDFjNmQzMTY0Cg==> ;
         sosa:observes <http://sweetontology.net/propSpaceLocation#Position> ;
        wdt:P31 wd:Q333921 .
```
#### Form Types
```
    Types for SS,
        sh:IRI
        sh:datatype xsd:string
        sh:datatype rdf:langString
        sh:datatype xsd:anyURI
        schema:minValue type?
        schema:maxValue type?

    Modifiers, number,
        sh:maxCount 1 ;
        sh:minCount 1 ;
```
The values of sh:datatype are typically datatypes, such as xsd:string.

#### Operating range
```
ssn-system:OperatingRangeShape a sh:NodeShape ;
    sh:property [ sh:NodeKind sh:IRI ;
            sh:class ssn-system:Condition ;
            sh:minCount 1 ;
            sh:path ssn-system:inCondition ],
        [ sh:NodeKind sh:IRI ;
            sh:class schema:PropertyValue ;
            sh:minCount 1 ;
            sh:path ssn-system:inCondition ],
        [ sh:maxCount 1 ;
            sh:minCount 1 ;
            sh:or ( [ sh:datatype xsd:string ] [ sh:datatype rdf:langString ] ) ;
            sh:path rdfs:comment ] ;
    sh:targetClass ssn-system:OperatingRange .
```
#### Instance
```
ssn-system:hasOperatingRange <sensor/35-207306-844818-0/MS5611#AltimiterOperatingRange> .

<sensor/35-207306-844818-0/MS5611#AltimiterOperatingRange> a ssn-system:OperatingRange ;
rdfs:comment "The conditions in which the MS5611 Altimiter sensor is expected to operate."@en ;
ssn-system:inCondition <NormalOperatingCondition> , <NormalPressureCondition> .

<NormalOperatingCondition> a ssn-system:Condition , schema:PropertyValue ;
  rdfs:comment "A temperature range of -40 to 85 Celsius."@en ;
  schema:minValue -40.0 ;
  schema:maxValue 85.0 ;
  schema:unitCode qudt-unit-1-1:DegreeCelsius .

<NormalPressureCondition> a ssn-system:Condition , schema:PropertyValue ;
  rdfs:comment "A pressure range of 10 to 1200 mbar."@en ;
  schema:minValue 10 ;
  schema:maxValue 1200 ;
  schema:unitCode qudt-unit-1-1:MilliBAR .
```