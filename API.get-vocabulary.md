# Get vocabulary 

**/api/core/vocabulary**
----
  Returns the vocabulary used in the labels.

* **URL**

  http://helpdezk_url/api/core/vocabulary

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    locale | Locale identifier  | string
    fields | Defines the type of query  | string
    vocabulary | Json object with vocabulary label| object
    
    **Fields options:**

    Value | Description
    ------------ | ------------- 
    all | Returns all vocabulary  
    wildcard | search´s wildcard character   
    array | Array with vocabulary labels
    
    **Usage example **
        
    fields | vocabulary
    --- | --------- 
    all | Empty
    wildcard |  {"vocabulary":[{"smarty_tag":"APP_%"},{"smarty_tag":"Alert_%"}]}
    object | {"vocabulary":[{"smarty_tag":"Tck_title"},{"smarty_tag":"Template_edit"}]}
    


* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    
    Param | Description| Type
    ------------ | ------------- | --------
    locale| Locale identifier  | string
    records| Object containing requests | Object
    key_name|  Key name | string
    key_value | Key value | string

    Example:

    ```json
    {
        "result": {
            "locale": "pt_br",
            "records": [
                {
                    "key_name": "Tck_title",
                    "key_value": "Solicitações"
                },
                {
                    "key_name": "Template_edit",
                    "key_value": "Editar Template"
                },
                {
                    "key_name": "Thursday",
                    "key_value": "Quinta-Feira"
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
                "code": "0120",
                "message": "Empty parameter."
            }
      }
    }
    ```
  