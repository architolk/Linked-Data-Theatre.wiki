Sometimes, you might want to include a result from a web service into your query, but you need to use a web service that doesn't return linked data.

The good news is that you can still use such a web service. The bad news is that you need to do some tinkering.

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
