Welcome to the roapi wiki!

Quick start:

### Base URL

For now, it only runs locally

[http://localhost:3000](http://localhost:3000)

This will change once on a production server

### List repositories

[http://localhost:3000/repos](http://localhost:3000/repos)

```
{
    "count": 129,
    "data": [
        {
            "category": "altmetrics",
            "cran_archived": "f",
            "description": "R wrapper to the almetrics API platform developed by PLoS  API -other publishers have built on this and work out of the box: CrossRef, Copernicus Publishers, and the Public Knowledge Project (PKP)",
            "email": "myrmecocystus@gmail.com",
            "fork": "f",
            "installable": "t",
            "maintainer": "Scott Chamberlain",
            "name": "alm",
            "on_cran": "t",
            "root": null,
            "status": "good",
            "type": "package",
            "url": "https://github.com/ropensci/alm"
        },
        ... etc
    ],
    "error": null
}
```

### List a repository

[http://localhost:3000/repos/taxize](http://localhost:3000/repos/taxize)

```
{
    "count": 1,
    "data": [
        {
            "category": "biology",
            "cran_archived": "f",
            "description": "Get taxonomic identifiers from many different databases; taxonomic synonyms; taxonomic hierarchies; retrieve common names, and more. Access to a dozen different sources",
            "email": "myrmecocystus@gmail.com",
            "fork": "f",
            "installable": "t",
            "maintainer": "Scott Chamberlain",
            "name": "taxize",
            "on_cran": "t",
            "root": null,
            "status": "good",
            "type": "package",
            "url": "https://github.com/ropensci/taxize"
        }
    ],
    "error": null
}
```