# Get item information

**/api/core/item**
----
  Returns item information, for use in combo box, for example.

* **URL**

  http://helpdezk_url/api/core/item

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    token | Authentication token  | string
    type | Type ID | int

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    
    Param | Description| Type
    ------------ | ------------- | --------
    id| Item ID  | int
    name | Item name | string
    default | Selected by default | bool

    Example:

    ```json
    {
        "result": {
          "success": [
            {
                "id": "58",
                "name": "DNS Service Down",
                "default": "0"
            },
            {
                "id": "23",
                "name": "Internet link down",
                "default": "1"    
            },
            {
                "id": "91",
                "name": "LDAP off line",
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
                "code": "0061",
                "message": "Type ID not found."
            }
        }
    }
    ```
  