A `TableAppearance` is one of the two default appearances of the LDT. A table appearance will be used any time the dataset is the result of a SELECT query and no appearance is explicitely defined with the representation.

![Table appearance](TableAppearance.png)

By default, for every variable in the SELECT query, a column will be presented. The name of the column will be the same as the name of the variable.

Some variable-names are considered "special":

- Any variable of the form `{name}_label` will be  used as the label of a column of the variable `{name}`.
- Any variable of the form `{name}_count` will be used to display a small number after the regular value of a column of the variable `{name}`.
- Any variable of the form `{name}_details` will be used to...
- Any variable of the form `{name}_uri` will be used to...

#### Tweaking the appearance
The column title and some other properties can be controled by a `elmo:fragment` property. The following properties can be definied:

- (mandatory): `elmo:applies-to` states the variable (as as literal) to which the fragment applies.
- `rdfs:label` defines the label of the column.
- `elmo:appearance` defines an appearance for the label. Usable appearances are:
	- HiddenAppearance: hide the particular column;
	- HtmlAppearance: the column contains html.
	- MarkdownAppearance: the column contains Markdown.
- `xhtml:link` defines a custom link for the column;
- `elmo:name` defines the name of the parameter for that column;
- `elmo:index` defines the order of the columns (does this work???);
- `xhtml:glossary` refers to a representation containing glossary terms. The values of this column will be parsed: any term from the glossary will get a hyperlink.
- `elmo:template` defines a template to be used. (how does this work???).
- `rdf:value` sets a specific value for the column (overrides the actual value).

#### Example

This example shows a Table appearance as a part of some representation.

	@prefix elmo: <http://bp4mc2.org/elmo/def#>.
	@prefix xhtml: <http://www.w3.org/1999/xhtml/vocab#>.
	@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.
	@prefix stage: <http://localhost:8080/stage#>. 
	stage:TableAppearance a elmo:Part;
		elmo:appearance elmo:TableAppearance;
		elmo:fragment [
			elmo:applies-to "concept";
			rdfs:label "Concept";
		];
		elmo:fragment [
			elmo:applies-to "definition";
			rdfs:label "Definition"@en;
			rdfs:label "Definitie"@nl;
		];
		elmo:fragment [
			elmo:applies-to "versions";
			rdfs:label "Versions";
			rdf:value "Show versions";
			xhtml:link "/query/versions";
		];
		elmo:fragment [
			elmo:applies-to "graph";
			elmo:appearance elmo:HiddenAppearance;
			elmo:name "graph";
		];
		elmo:query '''
			SELECT ?concept ?concept_label (?concept as ?versions) ?definition
			WHERE {
				GRAPH ?graph {
					?concept rdf:type skos:Concept.
					?concept rdfs:label ?concept_label.
					OPTIONAL {
						?concept skos:definition ?definition
					}
				}
			}
		''';
	.