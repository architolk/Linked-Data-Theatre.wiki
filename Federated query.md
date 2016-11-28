You specify how the Linked Data Theatre retrieves the data. One way is to specify a sparql statement. SPARQL include the option to retrieve data from multiple SPARQL endpoint (federated queries). You can use this capability to access multiple endpoint, for example:

	stage:DBPediaQuery a elmo:Representation;
		elmo:query '''
			CONSTRUCT {
				?s ?p ?o
			}
			WHERE {
				SERVICE <http://dbpedia.org/sparql> {
					?s ?p ?o
				}
				FILTER (?s = <http://dbpedia.org/resource/Amersfoort>)
			}
		''';
	.
	
There is a lot of Linked Data available on the web, but only a few sites have an open endpoint. What if the data is available as linked data, but not via a SPARQL endpoint?

The theatre has the ability to perform a webpage call, but what if you want to include data from multiple endpoints? In such a case, you can use the 'virtual sparql endpoint' that is included with the LDT:

	stage:DBPediaQuery a elmo:Representation;
		elmo:query '''
			CONSTRUCT {
				?s ?p ?o
			}
			WHERE {
				SERVICE <http://localhost:8080/url> {
					?s ?p ?o
				}
				FILTER (?s = <http://dbpedia.org/resource/Amersfoort>)
			}
		''';
	.

The example above uses the virtual sparql endpoint at `http://localhost:8080/url`. Because the syntax is identical to a normal sparql federated service, you can use the results as if they would have been retrieved from an actual sparql endpoint.

In this case, the virtual endpoint retrieves the information at the page `http://dbpedia.org/resource/Amersfoort` and returns any triple ?s?p?o where ?s = `http://dbpedia.org/resource/Amersfoort`.

In some cases, you want to retrieve *any* information of a page, regardless the original URI. In such a case, use the query below:

	stage:DBPediaQuery a elmo:Representation;
		elmo:query '''
			SELECT ?s ?p ?o
			WHERE {
				SERVICE <http://localhost:8080/url> {
					?s rdfs:isDefinedBy <http://dbpedia.org/data/Amersfoort.rdf>.
					?s ?p ?o
				}
			}
		''';
	.
