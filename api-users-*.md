# TODOS OS ENDPOINTS EM /api/users/

**Listagem todos os users**
----
  <!--Título da requisição, oq ela faz-->

* **URL**

   `/api/users/`
   <!-- path only, no root url-->

* **Method:**

  `GET`
  
*  **URL Params**

   <!-- Parametros na URL -->


   **Optional:**
 
     `query: ?skip=0&limit=50`

* **Data Params**


* **Success Response:**
  
  <!--What should the status code be on success and is there any returned data?-->

  * **Code:** 200 <br />
  * **Content:** 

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

----