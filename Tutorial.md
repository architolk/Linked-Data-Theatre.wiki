#![Linked Data Theatre](ldt-logo.png)
This tutorial will explain in detail how to use and configure the Linked Data Theatre. We will start with a most basic configuration (the infamous "hello world" application) and go into more detail from their. Please look at the sidebar if you're more into self-discovery or are in need for information about a particular appearance. 

## Prerequisites
To use this tutorial, please be sure that you have:

- An update version of the Linked Data Theatre, installed as the ROOT application of a Tomcat webserver running at port 8080.
- A triple store with a sparql endpoint at `http://localhost:8890/sparql`, for example a default installation of Virtuoso Open Source.
- A version of `curl.exe`. Downloads are available at [https://curl.haxx.se](https://curl.haxx.se).

## Stage and site configuration
Every Linked Data Theatre contains at least one site and one stage. A site corresponds with a particular website (like `www.mydoman.com`, `www.example.org` or even `localhost`). It is important to note that the site also includes the port number (so `localhost:8080` is a different site than `localhost:8888`).

Every site has at least one stage. The mainstage corresponds with the root of a site, any other site correponds with the first part after the domain name (for example: `localhost:8080\stage-one` or `localhost:8080\stage-two`).

The file `WEB-INF/resource/apps/ld/config.xml` contains the configuration of sites and stages. For this tutorial we will use the default config:

	<theatre configuration-endpoint="http://localhost:8890/sparql" local-endpoint="http://localhost:8890/sparql" sparql="yes">
		<site domain="http://localhost:8080" backstage="http://localhost:8080>
			<stage /> <!-- mainstage -->
		</site>
	</theatre>
	
The `configuration-endpoint` and `local-endpoint` parts refer to the SPARQL endpoint that is used to fetch the configuration of the Linked Data Theatre and as a default endpoint to query for the actual Linked Data that is presented in the Theatre.

## Configuration graph
The Linked Data Theatre looks for the configuration of a stage in a particular named graph. The URI of the named graph corresponds to the following structure:

	{domain}/{stage}/stage

For example (the first example is a mainstage, the second example is an explicitly named stage at the same site):
	
	http://localhost:8080/stage
	http://localhost:8080/stage-one/stage
	
You can always look at the content of the configuration via the backstage of a particular stage:

	Structure: {domain}/{stage}/backstage
	Example:   http://localhost:8080/backstage
	
It is possible to change the configuration via the backstage. And you can even import or export the whole configuration. The easiest way, however, is to upload configuration files directly to the triplestore. We will use this way during the tutorial. Please follow these steps:

1. Create a folder somewhere on your filesystem.
2. Create a subfolder within this folder with the name `tutorial`, go back to the folder created in step 1.
3. Put a copy of `curl.exe` in this folder (skip this step if you've already a working version of curl on your system)
3. Create a new, empty file with the name `empty.ttl`.
4. Create a script file `upload.bat` with the following instructions:

		@echo off
		echo Empty graph
		curl.exe -X PUT -T empty.ttl http://localhost:8890/sparql-graph-crud?graph-uri=http://localhost:8080/stage
		cd tutorial
		for %%y in (*.ttl) do (
			echo %%~ny
			curl.exe -X POST -T %%y http://localhost:8890/sparql-graph-crud?graph-uri=http://localhost:8080/stage
		)
		echo Done
		pause

5. Check if the script works, you should get the result below:

		Empty graph
		Done
		Press any key to continue. . .

You should store all files created in this tutorial in the subfolder `tutorial`. The name of the file doesn't matter, as long as it ends with `.ttl`.

## Hello World

Your first try at the Linked Data Theatre would be the infamous *hello world* application. Please create a file `helloWorld.ttl` in the `tutorial` subfolder with the following content:

	@prefix elmo: <http://bp4mc2.org/elmo/def#>.
	@prefix html: <http://www.w3.org/1999/xhtml/vocab#>.
	@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.
	@prefix stage: <http://localhost:8080/stage#>.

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

Execute the `upload.bat` script and look at the result at [http://localhost:8080/query/helloWorld](http://localhost:8080/query/helloWorld) You should get something like the screenshot below.
![hello world](helloWorld.png)
