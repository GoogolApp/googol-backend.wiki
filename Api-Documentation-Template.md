**Title**
----
  <!--Additional information about your API call-->

* **URL**

   `URL`
   <!--The URL Structure (path only, no root url)-->

* **Method:**
  
  <!--The request type-->

  `GET` | `POST` | `DELETE` | `PUT`
  
*  **URL Params**

   <!--<_If URL params exist, specify them in accordance with name mentioned in URL section. Separate into optional and required. Document data constraints._> -->

   **Required:**
 
   `id=[integer]`

   **Optional:**
 
   `photo_id=[alphanumeric]`

* **Data Params**

  <!--If making a post request, what should the body payload look like? URL Params rules apply here too._>-->

* **Success Response:**
  
  <!--What should the status code be on success and is there any returned data?-->

  * **Code:** 200 <br />
    **Content:** 

```javascript
{ id : 12 }
```
 
* **Error Response:**

  <!--<_Most endpoints will have many ways they can fail.-->

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** 

```javascript

{ error : "Log in" }

```

  OR

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** 

```javascript
{ error : "Email Invalid" }
```

* **Sample Call:**
 <!--Just a sample call to your endpoint in a runnable format-->

```javascript

```

 
* **Notes:**

  <!--This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here. -->