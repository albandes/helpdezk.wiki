# Create a new note

**/api/user/addnote**
----
  Create a new note in an existing ticket.

* **URL**

  http://helpdezk_url/api/user/addnote

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    token | Authentication token  | string
    code | Ticket ID | int
    note | Note text | string

    **Optional:**

    Param | Description| Type
    ------------ | ------------- | --------
    attachment[] | Array eith attachs| array


* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
 
    Example:

    ```json
    {
        "result": {
            "success": "Note inserted successfuly."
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
            "error": "Request not exist."
        }
    }
    ```
  