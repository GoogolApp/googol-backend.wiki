# TODAS OS ENDPOINTS EM /api/users/


**Listagem de todos os usuários**
----
  <!--Additional information about your API call-->

* **URL**

   `/api/users/`
   <!--The URL Structure (path only, no root url)-->

* **Method:**
  
  <!--The request type-->

  `GET` 

*  **URL Params**

   <!--<_If URL params exist, specify them in accordance with name mentioned in URL section. Separate into optional and required. Document data constraints._> -->

   **Optional:**
 
   `query: ?skip=0&limit=50`

* **Data Params**

  <!--If making a post request, what should the body payload look like? URL Params rules apply here too._>-->

* **Success Response:**
  
  <!--What should the status code be on success and is there any returned data?-->

  * **Code:** 200 <br />
    **Content:** 

```javascript
[
    {
        "_id": "5af68aade1b237001abd78d4",
        "username": "matheusgmaia",
        "email": "matheus@gmail.com",
        "__v": 2,
        "eventHistory": [],
        "followers": [],
        "following": [],
        "favTeams": [
            "5af66362b91878001bb2c26e",
            "5af66392b91878001bb2c26f"
        ],
        "createdAt": "2018-05-12T06:33:17.005Z"
    }
]
```
 
* **Error Response:**

  
* **Sample Call:**
 <!--Just a sample call to your endpoint in a runnable format-->

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'http://localhost:4040/api/users/',
  headers: 
   { 'Postman-Token': '7f6526b1-4da8-4f86-8947-abad1ca88bed',
     'Cache-Control': 'no-cache' } };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});

```

 
* **Notes:**

  <!--This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here. -->

**Recuperando informações de um usuário**
----
  <!--Additional information about your API call-->

* **URL**

   `api/users/:userId`
   <!--The URL Structure (path only, no root url)-->

* **Method:**
  
  <!--The request type-->

  `GET` 
  
*  **URL Params**

   <!--<_If URL params exist, specify them in accordance with name mentioned in URL section. Separate into optional and required. Document data constraints._> -->

   **Required:**
 
   `userid=string hex`

* **Data Params**

  <!--If making a post request, what should the body payload look like? URL Params rules apply here too._>-->

* **Success Response:**
  
  <!--What should the status code be on success and is there any returned data?-->

  * **Code:** 200 <br />
    **Content:** 

```javascript
{
    "_id": "5af68aade1b237001abd78d4",
    "username": "matheusgmaia",
    "email": "matheus@gmail.com",
    "__v": 2,
    "eventHistory": [],
    "followers": [],
    "following": [],
    "favTeams": [
        {
            "_id": "5af66362b91878001bb2c26e",
            "name": "Campinense",
            "imgSource": "aksdmaomd",
            "__v": 0,
            "createdAt": "2018-05-12T03:45:38.035Z"
        },
        {
            "_id": "5af66392b91878001bb2c26f",
            "name": "Palmeiras",
            "imgSource": "aksdmaomd",
            "__v": 0,
            "createdAt": "2018-05-12T03:46:26.882Z"
        }
    ],
    "createdAt": "2018-05-12T06:33:17.005Z"
}
```
 
* **Error Response:**


* **Sample Call:**
 <!--Just a sample call to your endpoint in a runnable format-->

```javascript
var request = require("request");

var options = { method: 'GET',
  url: 'http://localhost:4040/api/users/5af68aade1b237001abd78d4/',
  headers: 
   { 'Postman-Token': 'fc873c1e-8b4a-47fe-9ed4-e51b38d7d89a',
     'Cache-Control': 'no-cache',
     'Content-Type': 'application/json' },
  body: { username: 'matheusgmaia' },
  json: true };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});

```

 
* **Notes:**

  <!--This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here. -->

**Criando um usuário**
----
  <!--Additional information about your API call-->

* **URL**

   `/api/users/`
   <!--The URL Structure (path only, no root url)-->

* **Method:**
  
  <!--The request type-->

  `POST` 
  
*  **URL Params**

   <!--<_If URL params exist, specify them in accordance with name mentioned in URL section. Separate into optional and required. Document data constraints._> -->

   **Required:**
 
   **Optional:**
 
* **Data Params**

  <!--If making a post request, what should the body payload look like? URL Params rules apply here too._>-->
'''javascripty
{
  "username": string,
  "email" : string
}
'''

* **Success Response:**
  
  <!--What should the status code be on success and is there any returned data?-->

  * **Code:** 200 <br />
    **Content:** 

```javascript
{
    "__v": 0,
    "username": "matheusgmaia",
    "email": "matheus@gmail.com",
    "_id": "5af68aade1b237001abd78d4",
    "eventHistory": [],
    "followers": [],
    "following": [],
    "favTeams": [],
    "createdAt": "2018-05-12T06:33:17.005Z"
}
```
 
* **Error Response:**

  <!--<_Most endpoints will have many ways they can fail.-->

  * **Code:** 400 BADREQUEST <br />
    **Content:** 

```javascript
{
    "message": "\"email\" must be a valid email"
}

```

 * **Sample Call:**
 <!--Just a sample call to your endpoint in a runnable format-->

```javascript
var request = require("request");

var options = { method: 'POST',
  url: 'http://localhost:4040/api/users/',
  headers: 
   { 'Postman-Token': '69423349-4b4e-4c3f-8623-fbacf6e3c480',
     'Cache-Control': 'no-cache',
     'Content-Type': 'application/json' },
  body: { username: 'matheusgmaia', email: 'matheus@gmail.com' },
  json: true };

request(options, function (error, response, body) {
  if (error) throw new Error(error);

  console.log(body);
});

```

 
* **Notes:**

  <!--This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here. -->