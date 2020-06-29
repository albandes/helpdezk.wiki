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
    vocabulary[] | Array with vocabulary label| array
    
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
    wildcard |  ['APP%']
    array | ["Tck_title","Template_edit","Thursday"]
      
   
   Observation: 
   Array with double quotes. 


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
            "error": "Empty parameter."
        }
    }
    ```
  