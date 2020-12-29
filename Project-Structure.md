# Project Structure

## Overview

This is the overview of the entire project.

```
.
├── app
│   ├── db.py
│   ├── __init__.py
│   ├── routes.py
│   └── templates
│       └── reset-password.html
├── config.py
├── docs
│   ├── deleteframes.yml
│   ├── getframes.yml
│   ├── login.yml
│   ├── postframes.yml
│   ├── register.yml
│   ├── sendresetmail.yml
│   ├── updateframes.yml
│   └── updatepassword.yml
├── requirements.txt
├── sample.env
├── server.py
└── utils.py
```

### App
It is always a good practice to keep place similar modules in one package and different modules in different packages. This makes a project (program) easy to manage and conceptually clear. Inside our `app` package we have 

**__init__.py :** 

It does most of the initialization of the flask app including the mail service and swagger. One thing to note here is that the routes module is imported at the bottom and not at the top of the script as it is always done. The bottom import is a workaround to circular imports, a common problem with Flask applications.

**routes.py**

It sets all of the API endpoints and their methods. Also for the swagger documentationn `@swag_from` decorator is used. The module used for the documentation is [Flasgger](https://github.com/flasgger/flasgger).



