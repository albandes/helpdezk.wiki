# Get service information

**/api/core/service**
----
  Returns service information, for use in combo box, for example.

* **URL**

  http://helpdezk_url/api/core/service

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    token | Authentication token  | string
    item | Item ID | int

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    
    Param | Description| Type
    ------------ | ------------- | --------
    id| Service ID  | int
    name | Service name | string
    default | Selected by default | bool

    Example:

    ```json
    {
        "result": {
           "success": [
              {
                "id": "479",
                "name": "Fix the issue",
                "default": "0"    
              },
              {
                "id": "233",
                "name": "Request engineering assistance",
                "default": "0"    
              },
              {
                "id": "491",
                "name": "To evaluate",
                "default": "1"    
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
                "code": "0072",
                "message": "Item ID not found."
            }
        }
    }
    ```
  