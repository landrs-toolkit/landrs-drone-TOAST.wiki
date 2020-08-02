### Project Challenges 
1. Basic Knowledge Graph to support User Stories
   * Current focus with Priscila generating the KG
   * SHACL files for data acquisition sub graph complete 07/31/20
   * CRS to build out code for flying mission in simulator to acquire data
1. Hydra API
   * We bypassed this by using a server side solution for the KG development and configuration as a precursor to User Stories
   * Ld.landrs.org uses SPARQL but has some issues
1. ld.landrs.org
   * Once the drone is functional (especially Hydra) we need to re-visit/refactor ld.landrs.org
   * Data transfer to-from drone
1. Sensor/hardware information
   * Given a sensor do we get the data from a MavLink stream? Connect to Pi-hat?
1. URI/Relative URI/URN/DIDs
   * Currently the drone takes its url and uses this as the @base, assumes it has a permanent address. Need to account for bringing it up in different environments

### Unordered tasks

The following assumes time for ongoing development/test and update of the ontology in support of each task is included in the task.

1. Update/debug Vue.js frontend to work with full list of SHACL enabled landrs: classes.
   * Currently using SPARQL queries like CONSTRUCT and DESCRIBE, convert to JSON?
   * debug to work with ld.landrs.org and drone.
   * CRS/PM 2 weeks.
1. Implement full data acquisition landrs: stack to log via MAVLink
   * CRS/PM 1 week.
1. Build complete test setup for drone emulation through Mission Planner/ArduPilot SITL
   * CRS 2 days.
1. Implement hydra API on drone
   * CRS 4 weeks.
1. Debug/extend drone/ld.landrs.org communications to acquire configured instances and dump data.
   * CRS 2 weeks.
1. Skolemize SHACL classes for easier (non recursive) deployment to self configuring interfaces.
   * CRS/PM/CV ? not significant time.
1. Extend ontology to full requirements.
   * PM/CV/CRS ongoing.
1. Connect TOAST to physical drone for evaluation
   * CRS ? background task.
1. Build out user stories
   * CRS/PM/CV 4 weeks.

### Future tasks
1. Deploy hydra to ld.landrs.org
1. Use web-compliant Vue.js frontend on ld.landrs.org

### Overview
* Probably 4 months work to have an 80-90% implementation. 
* Completion with ontologies probably asymptotic 
