# Get area information

**/api/core/area**
----
  Returns user information.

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

    Example:

    ```json
    {
        "result": [
            {
                "id": "6",
                "name": "Network Infrastructure"
            },
            {
                "id": "2",
                "name": "Digital Marketing"
            },
            {
                "id": "9",
                "name": "IT Support"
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
            "error": "Invalid token, user not loged."
        }
    }
    ```
  