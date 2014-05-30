### Description
The ```database:compare-from-prod``` goal allows to compare the current sql development with a production version after playing ```livraison-sql.txt```.

### Configuration
|| Tag || Description 
| excludeFromComparison | Allows to exclude sql objects
| tables/table | Table to exclude (name or regular expression)
| procedures/procedure | Procedure to exclude (name or regular expression)

### Examples
```xml
<plugin>
    <groupId>com.agf.maven.mojo</groupId>
    <artifactId>maven-database-plugin</artifactId>
    <configuration>
        <excludeFromComparison>
            <tables>
                <table>AP_OPERATION</table>
                <table>AP_TEST_.*</table>
            </tables>
            <procedures>
                <procedure>sp_ALIS2_temp_.*</procedure>
            </procedures>
        </excludeFromComparison>
    </configuration>
</plugin>
``