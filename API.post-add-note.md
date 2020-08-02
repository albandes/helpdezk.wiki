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
    attachment[] | Array with attachs| array
    base64 | Base64 attachs | object
    
    * **base64 Object Example:**
    ```json
    {
      "attach": [
        {
          "base64": "data:application/pdf;base64,JVBER ... FT0YK",
          "filename": "comprovante.pdf"
        },
        {
          "base64": "data:image/png;base64,iVBORw ... 0KJggg==",
          "filename": "foto_1.png"
        }
      ]
    }
    ```    

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
 
    Example:

    ```json
    {
        "result": {
            "success":  "Note inserted successfuly."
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
                "code": "0116",
                "message": "Error processing: Wrong base64."
            }
        }
    }
    ```

  