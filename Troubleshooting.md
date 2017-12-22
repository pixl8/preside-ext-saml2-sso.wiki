## Debugging java.lang.AbstractMethodError

If you see errors such as `java.lang.AbstractMethodError: javax.xml.parsers.DocumentBuilderFactory.setFeature(Ljava/lang/String;Z)V`, then you are experiencing the Lucee "bug" reported here:

https://luceeserver.atlassian.net/browse/LDEV-1117

### Workaround

Replace your `/lib/xmlparserv2.jar` file with a version of that file MINUS the `META-INF/services/javax.xml.parsers.DocumentBuilderFactory` file. As the .jar file is just a zip file, this can be done by opening up the file in an archive management application and browsing to `META-INF/services` and then deleting the `javax.xml.parsers.DocumentBuilderFactory` file. Or, on Linux:

```
# depending on your version of lucee:
zip -d xmlparserv2.jar "META-INF/services/javax.xml.parsers.DocumentBuilderFactory"
zip -d xmlparserv2-1.2.2.jar "META-INF/services/javax.xml.parsers.DocumentBuilderFactory"
```

