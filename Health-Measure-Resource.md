====Register a new Health Measure
* Request: POST /data/measure
* Require Authorization: Yes
* Accepts: application/json
* Body:
   {
    "value": {value},
    "createdDate": {date format yyyy-mm-dd},
    "type": {type id},
    "userId": {user id}
  }
* Response:
  {
    "id": 3,
    "value": 200,
    "createdDate": "2016-02-08",
    "hmType": {
      "id": 3,
      "name": "steps",
      "units": "steps"
    }
  }

====Get user by id
* Request: GET /user/{userid}
* Require Authorization: Yes
* Response:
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

====Get user by email
* Request: GET /user/email/{email}
* Require Authorization: Yes
* Response:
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