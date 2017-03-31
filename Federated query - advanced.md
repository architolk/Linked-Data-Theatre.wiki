Sometimes, you might want to include a result from a web service into your query, but you need to use a web service that doesn't return linked data.

The good news is that you can still use such a web service. The bad news is that you need to do some tinkering.

### Services without parameters

First lets have a look at the query below:

	select *
	where {
		service <http://localhost:8080/url> {
			graph <http://xml.buienradar.nl> {
				<http://buienradar.nl/id/weerstation/6260> rdf:value ?temperature
			}
		}
	}

This query resolves some data from the webservice `xml.buienrader.nl`, which gives up to date weather information. We are interested in the temperature from weatherstation 6260.

Unfortunately, the website returns just some plain xml, so we need to do some tinkering.

First, you need to add some information to the file `services.xml`:

	<service applies-to="http://xml.buienradar.nl" accept="application/xml" translator="BuienradarTranslator"/>

- The `applies-to` states the website that you need to configure.
- THe `accept` states what kind of mime-type is returned from the website. Usefull values are application/xml and application/json.
- The `translator` refers to an xsl transformation that is used to process the data received from the web service.

Second, you need to write a xsl transformation script and include it in the `/ldt/translators` folder. Some examples are already present, including a `BuienradarTranslator.xsl` script.

### Services with parameters
Most services you would like to query might need some parameters. This is supported by the theatre. For example, let's look at the query below:

		select *
		where {
			service <http://localhost:8080/url> {
				<http://geodata.nationaalgeoregister.nl/bag/wfs> geo:geometry "POINT(155000 463007)".
				graph <http://geodata.nationaalgeoregister.nl/bag/wfs> {
					?adres bag:adres ?adres_label
				}
			}
		}

This query resolves some data from the WFS at `http://geodata.nationaalgeoregister.nl/bag/wfs`, which gives information about buildings and adresses in the Netherlands. We are interested all buildings within a 100 meter radius from a particular point (in this case: the Kadastral centre of the Netherlands).

This query contains an extra triple with the same subject as the named graph itself. This triple is used as a parameter for the service. The name of the parameter will be `geometry` (the fragment part of the property-URI), and the value of the parameter will be `POINT(155000 463007)`. It is also possible to use a free variable at the position of the object, as long as the value is a literal.

To enable this query, you should again add a service entry in the `services.xml` file:

	<service applies-to="http://geodata.nationaalgeoregister.nl/bag/wfs" accept="application/xml" query="service=wfs&amp;version=2.0.0&amp;request=GetFeature&amp;typeName=bag:verblijfsobject&amp;cql_filter=dwithin%28bag:geometrie,@GEOMETRY@,100,meters%29" translator="BAGWFSTranslator"/>

This service contains a property `query` that contains the service parameters for the particular service. the placeholder `@GEOMETRY@` will be replaced by the object-value of the triple from the previous section (`POINT(155000 463007)`).

Finally, you need to create an XSL translator for the particular service response. The example `BAGWFSTranslator.xsl` is already included in the default installation.