### Description
The ```database:init-from-prod``` goal allows to setup the database from a production version.

### Configuration
<table>
<tr><th>Tag</th><th>Description</th></tr>
<tr><td>versionInProduction</td><td>Allows to specify the tag of the production version</td></tr>
<tr><td>fullInitFromProd</td><td>If true, allows to make a full build of the production version</td></tr>
<tr><td>assertDataserver</td><td>If true, asserts database configuration is correct</td></tr>
<tr><td>runReleaseScripts</td><td>If true executes twice the ```releaseScriptsFile``` (by default livraison-sql.txt)</td></tr>
</table>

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