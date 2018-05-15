**Title**
----
  <!--Título da requisição, oq ela faz-->

* **URL**

   `URL`
   <!-- path only, no root url-->

* **Method:**

  `GET` | `POST` | `DELETE` | `PUT`
  
*  **URL Params**

   <!-- Parametros na URL -->

   **Required:**
 
     `id=[integer]`

   **Optional:**
 
     `photo_id=[alphanumeric]`

* **Data Params**

  <!--If making a post request, what should the body payload look like?-->
  **Required:**
 
     `id=[integer]`

   **Optional:**
 
     `photo_id=[alphanumeric]`

* **Success Response:**
  
  <!--What should the status code be on success and is there any returned data?-->

  * **Code:** 200 <br />
  * **Content:** 

    ```javascript
    { id : 12 }
    ```

----