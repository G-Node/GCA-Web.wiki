An overall proposal: change 'conference' to 'event' (shorter).

## Interface definitions

### Conference interface
```
POST    /conferences                    create new conference
GET     /conferences                    list all conferences
GET     /conferences/:id                get an info about a certain conference
PUT     /conferences/:id                update info about a conference
DELETE  /conferences/:id                archive a conference (delete?)
POST    /conferences/:id/abstracts      create new abstract
GET     /conferences/:id/abstracts      list abstracts from a certain conference
```

### Account interface (TBD with the securesocial.ws)
```
GET     /account                        list all accounts (e.g. to select user for sharing)
GET     /account/:id                    get info about a certain account
GET     /account/:id/abstracts          get abstracts for a certain account
# [...]
```

### Abstract interface
```
GET     /abstracts/:id                  get a certain abstract
PUT     /abstracts/:id                  update a certain abstract
DELETE  /abstracts/:id                  delete a certain abstract
POST    /abstracts/:id/files            upload a file to an abstract
GET     /abstracts/:id/files/:f_id      download a file from an abstract
DELETE  /abstracts/:id/files/:f_id      delete a file from an abstract
```

## JSON examples

###Conference:

```json
{
    "uuid": "some-uuid",
    "name": "Conference name",
    "abstracts": "http://hostname:port/conferences/id/abstracts"
}
```

###Account

```json
{
    "uuid": "some-uuid",
    "mail": "example@example.com",
    "abstracts": "http://hostname:port/account/id/abstracts"
}
```

###Abstract:

TODO: 
- Figures either embedded or as one single URL
- References as embedded objects according to the model.

```json
{
    "uuid": "some-uuid", 
    "title": "Web Data Storage ...", 
    "topic": "Neural encoding and ...", 
    "text": "Recent advancements in ...", 
    "doi": "10.12751/test.23", 
    "conflictOfInterest": "The authors declare that ...", 
    "acknowledgements": "Supported by ...", 
    "approved": true,
    "published": true,
    "figures": [
        "http://hostname:port/abstract/id/files/fid1",
        "http://hostname:port/abstract/id/files/fid2"
    ],
    "owners": "http://hostname:port/abstract/id/owners",
    "authors": [
        {
            "uuid": "some-uuid",
            "mail": "example@example.com",
            "first_name": "Robert",
            "middle_name": null,
            "last_name": "Bolson",
            "correspondence": true,
            "affiliations": ["some-uuid"]
        }, 
        {
            "uuid": "some-uuid",
            "mail": "example@example.com",
            "first_name": "Freddy",
            "middle_name": "Charles",
            "last_name": "Krueger",
            "correspondence": false,
            "affiliations": ["some-uuid", "other-uuid",],
        }
    ],
    "affiliations": [
        {
            "uuid": "some-uuid",
            "address": "Department ...",
            "country": "Germany",
            "department": "Biologie",
            "name": "University ...",
            "section": null
        },
        {
            "uuid": "some-uuid",
            "address": "Department ...",
            "country": "France",
            "department": "CNS",
            "name": "University ...",
            "section": null
        }
    ],
    "references": [
        "G-Node Repository (http://g-node.github.com)",
        "NEO I/O (http://neuralensemble.org/neo)"
    ]
}
```