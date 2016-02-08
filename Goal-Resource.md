====Register a new Goal
* Request: POST /data/goal
* Require Authorization: Yes
* Accepts: application/json
* Produces: application/json
* Body:
   {
    "measureType": {type id},
    "objective": {= / < / >},
    "frequency": {daily/null},
    "value": {value},
    "createdDate": {date format yyyy-mm-dd},
    "dueDate": {date format yyyy-mm-dd},
    "userId": {user id}
   }
* Response:
   {
     "id": 7,
     "frequency": null,
     "objective": "=",
     "value": 60,
     "createdDate": "2016-02-08",
     "dueDate": "2016-02-20",
     "achieved": 0,
     "hmType": {
       "id": 1,
       "name": "weight",
       "units": "kg"
     }
   }

====Set a Goal as achieved
* Request: PUT /data/goal/{goalId}/achieved
* Require Authorization: Yes
* Produces: application/json
* Response:
   {
     "id": 7,
     "frequency": null,
     "objective": "=",
     "value": 60,
     "createdDate": "2016-02-08",
     "dueDate": "2016-02-20",
     "achieved": 1,
     "hmType": {
       "id": 1,
       "name": "weight",
       "units": "kg"
     }
   }

====Get Goals by user (and possible to filter by dueDate and/or achieved status)
* Request: GET /data/goal/user/{userId}
* Query Parameters: fromDueDate [yyyy-mm-dd], achieved [true/false]
* Require Authorization: Yes
* Produces: application/json
* Response:
    [
     {
      "id": 3,
      "value": 200,
      "createdDate": "2016-02-08",
      "hmType": {
        "id": 3,
        "name": "steps",
        "units": "steps"
       }
     },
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
   ]

====Get daily Goals by user and due date (and possibly filter by achieved status)
* Request: GET /data/goal/user/{userId}/daily/{dueDate}
* Query Parameters: achieved [true/false]
* Require Authorization: Yes
* Produces: application/json
* Response:
    [
     {
      "id": 3,
      "value": 200,
      "createdDate": "2016-02-08",
      "hmType": {
        "id": 3,
        "name": "steps",
        "units": "steps"
       }
     },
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
   ]
