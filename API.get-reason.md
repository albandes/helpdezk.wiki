# Get reason information

**/api/core/reason**
----
  Returns reason information, for use in combo box, for example.

* **URL**

  http://helpdezk_url/api/core/reason

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    token | Authentication token  | string
    service | Service ID | int

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    
    Param | Description| Type
    ------------ | ------------- | --------
    id| Reason ID  | int
    name | Reason name | string
    default | Selected by default | bool

    Example:

    ```json
    {
        "result": [
            {
                "id": "3",
                "name": "Foresen in contract",
                "default": "0"    
            },
            {
                "id": "1",
                "name": "Negotiation with client",
                "default": "0"    
            },
            {
                "id": "2",
                "name": "Plan priority",
                "default": "1"    
            }
        ]
    }
    ```
    

* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** 
    ```json5
    {
        "result": {
            "error": "Error message."
        }
    }
    ```

    Example:

    ```json5
    {
        "result": {
            "error": "Item ID not found."
        }
    }
    ```
  