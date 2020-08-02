# Get user information

**/api/user/info**
----
  Returns user information.

* **URL**

  http://helpdezk_url/api/user/info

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
    id| User ID  | int
    name | User name | string
    email | User email| string
    Status | Active or Inactive | String
    phone_number |  User phone number | string
    cel_phone| User cell phone | string
    company | User´s company | string
    city | City | string
    state | State | string
    state_abbr | State abbreviation | string
    country| Country  | string

    Example:

    ```json
    {
        "result": {
            "success": {
                "id": "1061",
                "name": "Demo Operator",
                "email": "demo@helpdezk.cc",
                "status": "A",
                "phone_number": "",
                "cel_phone": "239984014872",
                "company": "Demo Company",
                "city": "Tampa",
                "state": "Florida",
                "state_abbr": "FL",
                "country": "United States"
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
                "code": "0020",
                "message": "Invalid token, user not loged."
            }
      }
    }
    ```
  