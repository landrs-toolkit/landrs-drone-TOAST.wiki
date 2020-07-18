Welcome to the landrs-drone-TOAST wiki!

TOAST is a reference design for a drone onboard service to annotate, archive, and publish data as linked data onboard a companion computer. Specification and discussion at https://github.com/landrs-toolkit/DroneDataBuddy.

### Other LANDRS components
1. LANDRS Ontology manager at https://schema.landrs.org.
2. Implementation for "Tech. stack" box (see diagram below) that works with the drone,
   * Tech. stack with Trifid (Lightweight Linked Data Server and Proxy, one 'f'!), https://github.com/landrs-toolkit/landrs-stack-ld
   * Fuseki SPARQL server, https://github.com/landrs-toolkit/landrs-fuseki
   * Vue.js frontend to configure ld.landrs.org or the drone, https://github.com/landrs-toolkit/landrs-demo-portal. Uses SHACL (https://shacl.org/playground/) to self configure.
3. Ontology (test driven) https://github.com/landrs-toolkit/landrsOntTest

### Diagram of LANDRS ecosystem
![DroneDataBuddy Initial Design](https://github.com/landrs-toolkit/DroneDataBuddy/blob/master/Design1.png)