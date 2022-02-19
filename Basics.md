MAVEN:
  is a build automation and dependency management tool that tells Java how to build the project.

POM:
  The Project Object Model file describes the structure of your project. 
  groupId: gives the details of the package
    Eg: com.hubspot group-id tells Maven this is a hubspot package.
    This is reverse domain name notation (Reverse-DNS)
  artifactId: is the name of the jar without version. We're going to deploy these onto the web - name has to be unique.
  version: 1.0-SNAPSHOT is the common version at HubSpot. Adding -SNAPSHOT after the version number tells Maven to use the most recent deployment of that version for each build. 
  We use SNAPSHOT for internal dependencies, as they are constantly under development, but fixed versions of external dependencies, as we use releases of external software.
  
  

REVERSE-DNS:
  Is a naming convention for components, packages, types or file names used by a programming language, system or framework. Reverse-DNS strings are based on registered domain names, 
  with the order of the components reversed for grouping purposes. 
  Eg: If a company making the product "MyProduct" has the domain name example.com, they could use the reverse-DNS string com.example.MyProduct as an identifier for that product. 
  Reverse-DNS names are a simple way of eliminating namespace collisions, since any domain name is globally unique to its registered owner.
mvn clean verify: invokes a maven build, cleans any built resources, and begins to build the project.

Generally, we specify dependencies in the leaf POMs instead of in the parent POMs.