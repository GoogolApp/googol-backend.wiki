**Retorna uma lista de usuários cadastrados**
----
  <!--<_Additional information about your API call. Try to use verbs that match both request type (fetching vs modifying) and plurality (one vs multiple)._>-->

* **api/users/**

   <!--<_The URL Structure (path only, no root url)_>-->

* **Method:**
  
  <!--<_The request type_>-->

  `GET`
  
*  **URL Params**

   <!--<_If URL params exist, specify them in accordance with name mentioned in URL section. Separate into optional and required. Document data constraints._> -->

   **Required:**
 
   `none`

   **Optional:**
 
   `query ?limit=x&skip=y `


* **Success Response:**
  
  <!--<_What should the status code be on success and is there any returned data? This is useful when people need to to know what their callbacks should expect!_>-->

  * **Code:** 200 <br />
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
* **Sample Call:**

  <!--<_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> -->
```javascript
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "http://localhost:4040/api/users/",
  "method": "GET",
  "headers": {
    "Cache-Control": "no-cache",
    "Postman-Token": "9bbea3ce-a474-46aa-9950-1f8a7dce2638"
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```
* **Notes:**

  <!--<_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> -->

> 