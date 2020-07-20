### Sensor Shape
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
        [ #schema:identifier "XXXX" ;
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
         schema:identifier "XXXX" ;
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
```
The values of sh:datatype are typically datatypes, such as xsd:string.

### Operating range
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