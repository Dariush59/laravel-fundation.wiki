```
{
    "data": [
        {
            "id": 1,
            "firstName": "Hollie",
            "lastName": "Leuschke",
            "fullName": "Hollie Leuschke",
            "userName": "xolson@example.net",
            "lastLoggedIn": "2020-11-13 18:06:20",
            "userSince": "2020-11-13 18:08:40"
        }
    ],
    "links": {
        "self": "link-value",
        "first": "http://localhost:8000/api/companies/2/clients?page=1",
        "last": "http://localhost:8000/api/companies/2/clients?page=3",
        "prev": null,
        "next": "http://localhost:8000/api/companies/2/clients?page=2"
    },
    "meta": {
        "current_page": 1,
        "from": 1,
        "last_page": 3,
        "links": [
            {
                "url": null,
                "label": "&laquo; Previous",
                "active": false
            },
            {
                "url": "http://localhost:8000/api/companies/2/clients?page=1",
                "label": 1,
                "active": true
            },
            {
                "url": "http://localhost:8000/api/companies/2/clients?page=2",
                "label": 2,
                "active": false
            },
            {
                "url": "http://localhost:8000/api/companies/2/clients?page=3",
                "label": 3,
                "active": false
            },
            {
                "url": "http://localhost:8000/api/companies/2/clients?page=2",
                "label": "Next &raquo;",
                "active": false
            }
        ],
        "path": "http://localhost:8000/api/companies/2/clients",
        "per_page": 1,
        "to": 1,
        "total": 3
    }
}
```

```
{
    "data": "There is no client"
}
```