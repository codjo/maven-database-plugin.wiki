### Description
The ```database:init-from-prod``` goal allows to setup the database from a production version.

### Configuration
|| Tag || Description 
| versionInProduction | Allows to specify the tag of the production version
| fullInitFromProd | If true, allows to make a full build of the production version
| assertDataserver | If true, asserts database configuration is correct
| runReleaseScripts | If true executes twice the ```releaseScriptsFile``` (by default livraison-sql.txt)

### Example
```xml
<plugin>
  <groupId>com.agf.maven.mojo</groupId>
  <artifactId>maven-database-plugin</artifactId>
  <configuration>
    <fullInitFromProd>true</fullInitFromProd>
  </configuration>
</plugin>
``