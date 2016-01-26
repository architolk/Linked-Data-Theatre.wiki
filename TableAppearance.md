A `TableAppearance` is one of the two default appearances of the LDT. A table appearance will be used any time the dataset is the result of a SELECT query and no appearance is explicitely defined with the representation.

By default, for every variable in the SELECT query, a column will be presented. The name of the column will be the same as the name of the variable.

Some variable-names are considered "special":

- Any variable of the form `{name}_label` will be  used as the label of a column of the variable `{name}`.
- Any variable of the form `{name}_count` will be used to display a small number after the regular value of a column of the variable `{name}`.
- Any variable of the form `{name}_details` will be used to...
- Any variable of the form `{name}_uri` will be used to...

The column title and some other properties can be controled by a `elmo:fragment` property. The following properties can be definied:

- (mandatory): `elmo:applies-to` states the variable (as as literal) to which the fragment applies.
- `rdfs:label` defines the label of the column.
- `elmo:appearance` defines an appearance for the label. Usable appearances are:
	- HiddenAppearance: hide the particular column;
	- HtmlAppearance: the column contains html.
- `html:link` defines a custom link for the column;
- `elmo:name` defines the name of the parameter for that column;
- `elmo:index` defines the order of the columns (does this work???);
- `html:glossary` refers to a representation containing glossary terms. The values of this column will be parsed: any term from the glossary will get a hyperlink.
- `elmo:template` defines a template to be used. (how does this work???).