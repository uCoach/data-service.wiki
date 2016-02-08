= User Resource

==Registers a new User
* Request: POST /data/user
* Require Authorization: Yes
* Body:
   {
    "firstname": {first name},
    "lastname": {last name},
    "email": {email},
    "birthdate": {birthday format yyyy-mm-dd},
    "password": {password already encrypted},
    "twitterUsername": {twitter username without @}
  }
* RESPONSE:
     {
        "twitterUsername": "jonsnow",
        "firstname": "John",
        "password": "encryptedPassword",
        "birthdate": "1990-01-01",
        "healthMeasure": [],
        "id": 7,
        "coach": null,
        "email": "johnrwjonfe@mail.coa",
        "lastname": "Snow"
   }

==Get user by id
* Request: GET /user/{userid}
* Require Authorization: Yes
* RESPONSE:
    {
        "twitterUsername": "jonsnow",
        "firstname": "John",
        "password": "encryptedPassword",
        "birthdate": "1990-01-01",
        "healthMeasure": [],
        "id": 7,
        "coach": null,
        "email": "johnrwjonfe@mail.coa",
        "lastname": "Snow"
   }

==Get user by email
* Request: GET /user/email/{email}
* Require Authorization: Yes
* RESPONSE:
    {
        "twitterUsername": "jonsnow",
        "firstname": "John",
        "password": "encryptedPassword",
        "birthdate": "1990-01-01",
        "healthMeasure": [],
        "id": 7,
        "coach": null,
        "email": "johnrwjonfe@mail.coa",
        "lastname": "Snow"
   }