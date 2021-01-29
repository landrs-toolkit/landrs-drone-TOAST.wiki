A Spectral Sensor is a superset which includes devices such as optical cameras.

Typical observation:
```# ObservationCollection for a SpectralSensor 
<id/Mzg2ODAzQTctQ0VCNi00MkJGLUFDNjYtRkU4QTVBQThBMzZBCg==> a sosa:ObservationCollection;
    rdfs:label "Land Cover Observation Collection for Flight: 'A0001'" ; 
    prov:wasInformedBy <id/MTRGQTVCMzktRjE1RS00MjI2LUIwMDQtRUQ0Q0REMzhDMDc3Cg==> ; # landrs:Flight
    sosa:hasFeatureOfInterest <TODO> ; 
    sosa:madeBySensor <id/7be23d6c-3eef-11eb-b378-0242ac130002> ;  # landrs:Sensor
    sosa:observedProperty <http://sweetontology.net/prop#WaveProperty> ;    # sosa:ObservableProperty
    sosa:hasMember  <id/4de0a59c-b70e-420f-9d0c-5c66f0a9d06c> ,  # sosa:Observation
                    <id/4de0a59c-b70e-420f-9d0c-5c66f0a9d06c> .                    

# Observation for a SpectralSensor (GeoObservation)
<id/4de0a59c-b70e-420f-9d0c-5c66f0a9d06c> a landrs:GeoObservation ;
    geo:alt 100.0 ;
    geo:lat 45.75 ;
    geo:long 4.85 ;
    sosa:hasResult :dataset-001 ;
    sosa:resultTime "2020-07-12T18:08:30.498986"^^xsd:dateTimeStamp .

:dataset-001 a dcat:Dataset, sosa:Result ;
    dcat:distribution :dataset-001-png .

:dataset-001-png  rdf:type dcat:Distribution ;  
    dcat:accessService :figure-service-006 ;  
    dcat:accessURL <http://example.org/api/figure-006> ;  
    dcat:mediaType <https://www.iana.org/assignments/media-types/image/png> .

:figure-service-006
  rdf:type dcat:DataService ;
  dct:conformsTo <http://example.org/apidef/figure/v1.0> ;
  dct:type <https://inspire.ec.europa.eu/metadata-codelist/SpatialDataServiceType/view> ;
  dcat:endpointDescription <http://example.org/api/figure-006/params> ;
  dcat:endpointURL <http://example.org/api/figure-006> ;
  dcat:servesDataset :dataset-001 .
```

From DCAT we can add a URL to the dcat:Distribution,
```
:dataset-001-csv
  a dcat:Distribution ;
  dcat:downloadURL <http://www.example.org/files/001.csv> ;
  dct:title "CSV distribution of imaginary dataset 001"@en ;
  dcat:mediaType <https://www.iana.org/assignments/media-types/text/csv> ;
  dcat:byteSize "5120"^^xsd:decimal ;
  .
```