# Create a new ticket

**/api/user/saveticket**
----
  Create a new ticket.

* **URL**

  http://helpdezk_url/api/user/saveticket

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    token | Authentication token  | string
    area | Area ID | int
    type | Type ID | int
    item | Item ID | int
    service | Service ID | int
    reason | Reason ID | int
    way | Way ID | int
    source | Source ID | int
    subject | Ticket subject | string
    description | Ticket description | string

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
  