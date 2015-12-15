### Description
The ```database:compare-from-prod``` goal allows to compare the current sql development with a production version after playing ```livraison-sql.txt```.

### Configuration
<table>
<tr><th>Tag</th><th>Description</th></tr>
<tr><td>excludeFromComparison</td><td>Allows to exclude sql objects</td></tr>
<tr><td>tables/table</td><td>Table to exclude (name or regular expression)</td></tr>
<tr><td>procedures/procedure</td><td>Procedure to exclude (name or regular expression)</td></tr>
</table>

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