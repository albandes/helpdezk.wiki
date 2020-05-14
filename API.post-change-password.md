# Change Password

**/api/user/changepassword**
----
  Change user password.

* **URL**

  http://helpdezk_url/api/user/changepassword

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    token | Authentication token  | string
    new_password | User new password  | string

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
                "id": "1079",
                "message": "Password changed successfully."
            }
        }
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
            "error": "Error recording the new password."
        }
    }
    ```
  