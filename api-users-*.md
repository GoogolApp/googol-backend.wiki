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
    },
    {
        "_id": "5af68aade1b237345abd78d4",
        "username": "viniboy",
        "email": "vini@gmail.com",
        "__v": 2,
        "eventHistory": [],
        "followers": [],
        "following": [],
        "favTeams": [
            "5af66362b91878001bb2c26e",
            "5af66392b91878001bb2c26f"
        ],
        "createdAt": "2018-05-14T07:30:20.005Z"
    }
    ]
    ```

----

**Criando um usuário**
----
  <!--Título da requisição, oq ela faz-->

* **/api/users/**

   `URL`
   <!-- path only, no root url-->

* **Method:**

  `POST` 
  
*  **URL Params**

   <!-- Parametros na URL -->

  
* **Data Params**

  <!--If making a post request, what should the body payload look like?-->
  **Required:**
 
```javascript

{
  "username": string,
  "email" : string [unique, valid]
}

```


* **Success Response:**
  
  <!--What should the status code be on success and is there any returned data?-->

  * **Code:** 200 <br />
  * **Content:** 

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

----

**Recuperando informações de um usuário**
----
  <!--Título da requisição, oq ela faz-->

* **URL**

   `api/users/:userId`
   <!-- path only, no root url-->

* **Method:**

  `GET` 
  
*  **URL Params**

   <!-- Parametros na URL -->

   **Required:**
 
     `userid=string hex`

* **Data Params**

  <!--If making a post request, what should the body payload look like?-->
 
* **Success Response:**
  
  <!--What should the status code be on success and is there any returned data?-->

  * **Code:** 200 <br />
  * **Content:** 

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

----

**Update de usuário**
----
  <!--Título da requisição, oq ela faz-->

* **URL**

   `/api/:userId`
   <!-- path only, no root url-->

* **Method:**

   `PUT`
  
*  **URL Params**

   <!-- Parametros na URL -->

   **Required:**
    `userid=string hex`
   
   
* **Data Params**

  <!--If making a post request, what should the body payload look like?-->
  **Required:**
 

     `{"username": "matheusgmaia33", "email": "matheus33@gmail.com"}`



* **Success Response:**
  
  <!--What should the status code be on success and is there any returned data?-->

  * **Code:** 200 <br />
  * **Content: MODELO DO USUÁRIO** 

    ```javascript
    {
    "_id": "5af68aade1b237001abd78d4",
    "username": "matheusgmaia33",
    "email": "matheus33@gmail.com",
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

----

**Deletando usuário**
----
  <!--Título da requisição, oq ela faz-->

* **URL**

   `/api/users/:userId`
   <!-- path only, no root url-->

* **Method:**

  `DELETE` 
  
*  **URL Params**

   <!-- Parametros na URL -->

   **Required:**
 
     `userid=string hex`


* **Success Response:**
  
  <!--What should the status code be on success and is there any returned data?-->

  * **Code:** 200 <br />
  * **Content: Modelo do usuário deletado** 

----

**Editar times favoritos**
----
  <!--Título da requisição, oq ela faz-->

* **URL**

   `/:userId/favTeam`
   <!-- path only, no root url-->

* **Method:**

   `PUT`
  
*  **URL Params**

   <!-- Parametros na URL -->

   **Required:**
 
     `userid=string hex`


* **Data Params**

  <!--If making a post request, what should the body payload look like?-->

   **Optional:**
     lista de ids de todos os times, array
     `favTeams: [team1.id, team2.id, team3.id, ...]`



----