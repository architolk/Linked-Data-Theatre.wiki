You specify how the Linked Data Theatre retrieves the data. One way is to include the data as static data in the specification.

	stage:helloWorld a elmo:Representation;
		elmo:url-pattern "/query/helloWorld$";
		elmo:appearance elmo:HtmlAppearance;
		elmo:data [
			rdfs:label "Hello World";
			elmo:html '''
				<h3>Hello World!</h3>
				<p>This is the first of the Linked Data Theatre examples.</p>
			''';
		]
	.

The example above shows the use of the static data. In this case, it is used to populate a HTML appearance. If you would request the data as turtle, you would get something like:

	[] rdfs:label "Hello World";
		elmo:html '''
			<h3>Hello World!</h3>
			<p>This is the first of the Linked Data Theatre examples.</p>
		'''
	.

If you want a specific URI instead of a blank node, you can reference to that particular URI, for example:

	stage:helloWorld a elmo:Representation;
		elmo:url-pattern "/query/helloWorld$";
		elmo:appearance elmo:HtmlAppearance;
		elmo:data stage:helloWorldData;
	.
	stage:helloWorldData rdfs:label "Hello World";
		elmo:html '''
			<h3>Hello World!</h3>
			<p>This is the first of the Linked Data Theatre examples.</p>
		''';
	.

The HTML result will be exactly the same. If you would request the data as turtle, you would get the original data:

	stage:helloWorldData rdfs:label "Hello World";
		elmo:html '''
			<h3>Hello World!</h3>
			<p>This is the first of the Linked Data Theatre examples.</p>
		''';
	.
