For better or worse the giscore factory methods use variable argument lists. This makes it hard to understand the calling sequences. The following explain the calling sequence for each document type. For each of the following, the call is assumed to be of the form: 
<pre>GISFactory.getInputStream(DocumentType.&lt;TYPE&gt;,&lt;inputStream&gt;,arguments...) for the Input cases below or
GISFactory.getOutputStream(DocumentType.&lt;TYPE&gt;,&lt;outputStream&gt;,arguments...) for the Output cases below
</pre> 
Where &lt;TYPE&gt; is one the types in the list below, and &lt;inputStream&gt; is an appropriate input stream as documented or &lt;outputStream&gt; is an appropriate OutputStream as documented. 

The FileGDB implementation and the Shapefile input implementation use the ESRI library for support and only work on Windows at this point. The other implementations are written in Java and will work on any platform as far as we know. 

Arguments are marked (*) for required, or unmarked if not required.<br> 

{| cellspacing="1" cellpadding="1" border="1" style="width: 584px; height: 213px;"
|-
| '''Document Type'''<br> 
| '''Input Stream'''<br> 
| '''Input Arguments'''<br> 
| '''Output Stream'''<br> 
| '''Output Arguments'''<br>
|-
| CSV<br> 
| InputStream<br> 
| Schema <br> 
String&nbsp;lineDelin<br>
Character&nbsp;valueDelim<br>
Character&nbsp;quote char<br> 
| OutputStream<br> 
| 
String&nbsp;lineDelin<br>
Character&nbsp;valueDelim<br>
Character&nbsp;quote char<br>
Boolean&nbsp;skipHeader
|-
| FileGDB<br> 
| ZipInputStream<br> 
| IAcceptSchema<br> 
| ZipOutputStream<br> 
| File(*) IContainerNameStrategy<br>
|-
| GeoAtom
| InputStream
| n/a
| OutputStream
| n/a
|-
| KML<br> 
| InputStream<br> 
| n/a<br> 
| OutputStream<br> 
| String encoding <br>
|-
| KMZ<br> 
| (1)<br> 
| n/a<br> 
| OutputStream<br> 
| String encoding <br>
|-
| Shapefile 
| ZipInputStream or InputStream(2) 
| IAcceptSchema<br> 
| ZipOutputStream(3)<br> 
| File(*) IContainerNameStrategy<br> PointShapeMapper<br> 
|-
| WKT<br> 
| InputStream<br> 
| n/a<br> 
| OutputStream<br> 
| File
|-
| XMLGDB<br> 
| n/a<br> 
| n/a<br> 
| OutputStream<br> 
| n/a
|}

(1) KMZ type cannot be passed into ''GISFactory.getInputStream()'' but if caller parses a KMZ file and gets an InputStream to the KML content then that may be passed to ''GISFactory.getInputStream()'' with KML type from which to parse its features. Otherwise use ''KmlReader'' to transparently parse KMZ content directly.

(2)You can pass an input stream that points to either a zip file containing a directory that holds one or more sets of shapefile files, or you can pass an input stream pointing to a single .shp file 

(3) Note, if you pass null as the output stream for the shapefile then the shapefiles will be written to the output directory but no output stream will be written. A useful option at times.<br> 

There are also input factory methods to read some document types as files for both convenience and efficiency reasons. It hardly makes sense to zip up a shapefile, filegdb or other GIS file just to read it in. The general outline looks like this: 
<pre>IGISInputStream stream = GISFactory.getInputStream(DocumentType.&lt;TYPE&gt;, File &lt;dirOrFile&gt;, &lt;varargs&gt;);
</pre> 
The following table describes the file argument and varargs taken for each supported type: 

{| cellspacing="1" cellpadding="1" border="1" style="width: 463px; height: 140px;"
|-
| '''DocumentType'''<br> 
| '''File'''<br> 
| '''Arguments'''<br>
|-
| KML<br> 
| KML File<br> 
| n/a<br> 
|-
| Shapefile<br> 
| Directory holding shapefiles<br> 
| IAcceptSchema<br>
|-
| FileGDB<br> 
| Directory holding GDB<br> 
| IAcceptSchema<br>
|-
| CSV<br> 
| CSV File<br> 
| Schema<br>String<br>Character<br>Character<br>
|}

<br> Note ''KmlReader'' and ''KmlWriter'' are advanced helper classes that are not accessible via the ''GISFactory'' and must explicitly be instantiated. Likewise, GeoRSS output writer is also not yet added to the Factory method described above.
