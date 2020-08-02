# Get area information

**/api/core/area**
----
  Returns area information, for use in combo box, for example.

* **URL**

  http://helpdezk_url/api/core/area

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    token | Authentication token  | string

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:**
     
    Param | Description| Type
    ------------ | ------------- | --------
    id| Area ID  | int
    name | Area name | string
    default | Selected by default | bool

    Example:

    ```json
    {
        "result": {
              "success":[
                    {
                        "id": "1",
                        "name": "Link Internet",
                        "default": "1"
                    },
                    {
                        "id": "2",
                        "name": "Office Domain",
                        "default": "0"
                    },
                    {
                        "id": "9",
                        "name": "Wifi Access point",
                        "default": "0"
                    }
              ]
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
                "code": "0040",
                "message": "Invalid token, user not loged."
            }
      }
    }
    ```
  