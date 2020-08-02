# Get Type information

**/api/core/type**
----
  Returns type information, for use in combo box, for example.

* **URL**

  http://helpdezk_url/api/core/type

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    token | Authentication token  | string
    area | Area ID | int

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    
    Param | Description| Type
    ------------ | ------------- | --------
    id| Type ID  | int
    name | Type name | string
    default | Selected by default | bool

    Example:

    ```json
    {
        "result": [
            {
                "id": "6",
                "name": "Network Infrastructure",
                "default": "0"    
            },
            {
                "id": "2",
                "name": "Digital Marketing",
                "default": "0"    
            },
            {
                "id": "9",
                "name": "IT Support",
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
            "code": "0052",
            "message": "Area ID not found."
        }
    }
  }
  ```
  