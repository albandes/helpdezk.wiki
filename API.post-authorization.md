# Get token based in user credentials

**/api/auth/login**
----
  Returns Autentication Token.

* **URL**

  http://helpdezk_url/api/auth/login

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    login | User login  | string
    password | User password  | string

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    
    Param | Description| Type
    ------------ | ------------- | --------
    token| Authorization token  | string
    name | User name  | string
    idtype | Type user id | int
    typename | Type user name | string
    license | License (if used)  | string

    Example:

    ```json
    {
    "result": {
           "success": {
                   "token": "5525975961f51a39c0679aa2",
                   "name": "Cláudio Pereira da Silva",
                   "idtype": "2",
                   "typename": "user",
                   "license": 200701006
                     }
             }
    }
    ```
    

* **Error Response:**

  * **Code:** 200 <br />
    **Content:** 
    ```json5
    {
        "result": {
            "error": {
                "code": "9999",
                "message": "Error message"
            }    
        }
    }
    ```

    Example:

    ```json5
    {
      "result": {
            "error": {
                "code": "0007",
                "message": "The username or password you entered is incorrect"
            }
      }
    }
    ```
  