# Lost Password

**/api/user/lostpassword**
----
  Send email with new password.

* **URL**

  http://helpdezk_url/api/user/lostpassword

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    login | Username  | string

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    
    Param | Description| Type
    ----- | -----------| --------
    id | User ID  | int

    Example:

    ```json
       {
           "result": {
               "success": {
                   "id": "1079"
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
                "code": "0120",
                "message": "Username must be informed."
            }
      }
    }
    ```
  