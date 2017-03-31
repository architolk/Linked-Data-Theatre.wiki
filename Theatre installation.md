## Installation

Installing the theatre requires that you have some knowledge about installing a Tomcat webserver on your system. You also need to install a triplestore to work with your version of the Linked Data Theatre.

You probably need admin rights on your system to install such components. The good news is that you can install the Linked Data Theatre on any system that runs a Tomcat server (like Linux, Mac OS and Windows).

Please follow the instructions on the [DEPLOY page](https://github.com/architolk/Linked-Data-Theatre/blob/master/docs/DEPLOY.md) to install your version of the Linked Data Theatre.

## Stage and site configuration

`config.xml` will probably the only file you need to change after you have installed the theatre as a Tomcat application. This file is located at [/WEB-INF/resource/apps/ldt/config.xml](https://github.com/architolk/Linked-Data-Theatre/blob/master/src/main/webapp/WEB-INF/resources/apps/ldt/config.xml). The file itself contains some explanation.

### Main entry
The main entry in the config file `theatre` contains the default settings that will be used for any site or stage, except when some value is overrided in the particular section of the site or stage configuration.

| Properties               | Default value  | Usage                                                       |
|--------------------------|----------------|-------------------------------------------------------------|
| `env`                    | `prod`         | `dev` for development or `prod` for production instalations |
| `configuration-endpoint` |                | The URL of a sparql endpoint that contains the configuration of the theatre |
| `local-endpoint`         |                | The URL of a sparql endpoint that is used as the default sparql endpoint to query for data |
| `sparql`                 | `no`           | `yes` if you want a sparql endpoint available from the theatre itself (at `/sparql`) or `no` if you don't want a sparql endpoint |
| `sparql-endpoint`        | local-endpoint | Overrides the local-endpoint for the /sparql endpoint of the theatre itself |
| `cors`                   | `yes`          | `yes` means: enable cors (a CORS header is added to json service responses), `no` means: disable cors (no CORS header is added) |
| `tempdir`                | Tomcat default temp | the absolute path to the directory to be used by the linked data theatre for temporary files |
| `cache`                  | no caching     | states the caching period for a specific call. (no value defaults to 'none' - no caching). See [http://www.w3.org/TR/xmlschema-2#duration](http://www.w3.org/TR/xmlschema-2#duration). For example: PT1M means 1 minute. |
| `querycache`             | no caching     | state the caching period for the configuration of a specific call. Query caching can be used independent of normal caching, but should be enabled if data caching is used. |

The default location of a Virtuoso SPARQL endpoint is located at `http://localhost:8890/sparql`. An RDF4J server/Sesame backend (like GraphDB) can contain multiple distinct repositories, so you have to specify which repository to use. You might for example use a repository named `ldt` for theatre configuration, and `data` for you local data. The endpoints for these repositories will be `http://localhost:7200/repositories/ldt` and `http://localhost:7200/repositories/data`.

### Site entry
Your theatre might have multiple sites. Every site should have a site entry in the `config.xml` file. A site is identified by its full qualified domain name, including the port number. So `demo.b4pmc2.org` and `demo.bp4mc2.org:8080` are two separate sites.

| Properties               | Default value  | Usage                                                       |
|--------------------------|----------------|-------------------------------------------------------------|
| `domain`                 |                | The site identification: FQDN including port number. For example: localhost:8080 |
| `icon`                   | favicon.ico    | The name of the favicon.ico. The icon should be placed in the /images directory |
| `css`                    |                | (optional) the name of a custom css. The css should be placed in the /css directory |
| `site-endpoint`          | local-endpoint | (optional) the SPARQL endpoint that is used as the default endpoint to fetch date (overrides the theatre setting) |
| `sparql-endpoint`        | sparql-endpoint | (optional) the SPARQL endpoint that is used for the /sparql page at this site (overrides the theatre setting) |
| `docroot`                | no docroot     | (optional): use a docroot, if the LDT is not installed in the tomcat ROOT and is only serving a subdirectory |
| `staticroot`             | docroot        | (optional): use a staticroot if the static content of the LDT is not at the ROOT level. |
| `backstage`              | no backstage   | (optional) the domainname of the backstage. If you don't specify a backstage, no backstage will be available. The backstage is located at http://{domainname}/backstage. This might be the domainname of the site itself, but can also be a totally different domainname |

If your theatre is behind a proxy server, the domain of your site will be the *original* domainname as is visible in the browser of the end user.

### Stage entry
Every site should contain at least one stage (the 'main stage'). The main stage will be the site with no name. This should always be the last stage in the list of a particular site.

If you specify sites, start with the site with the longest name all down to the site with the shortes name (which will be the main stage). This is very import, otherwise these longer sites will not be found.

| Properties               | Default value  | Usage                                                       |
|--------------------------|----------------|-------------------------------------------------------------|
| `name`                   |                | The name of the site. A site is located at the corresponding path: so a site with the name `test` will be available at `http://localhost:8080/test`. |
| `title`                  | Linked Data Theatre | The title of the site, as will be shown in the caption of an end user's browser |
| `css`                    | stage css      | (optional) an alternative css stylesheet for this site. This will override the css declaration at site-level |
