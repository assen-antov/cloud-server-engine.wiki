##User management
###login
To log in a user must provide three request parameters: **command**=login, **name** and **pass**:

    https://localhost/cloud-server-engine/Engine?command=login&name=admin&pass=adminpass

If the login data is correct the response will be:

    {
      "resultCode": 0,
      "resultMessage": "OK",
      "processingTime": 2
    }