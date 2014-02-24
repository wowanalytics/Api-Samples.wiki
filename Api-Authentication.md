# Authentication #

In order to authenticate with the Api you need to pass your Api key. This can be done in one of 2 ways.

- Via Http Header
- Via Query String

#### Http Header

To authenticate using the header (recommended method), you need to add the following Http Header to your request


    _username: {your username}
    _password: {your password}

#### Query String Authentication

To authenticate using the Query String you need to add the following Query String value to all your requests

    _username={your username}&_password={your password}



