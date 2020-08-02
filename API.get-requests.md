# Get all requests 

**/api/user/requests**
----
  Returns all user's requests.

* **URL**

  http://helpdezk_url/api/user/requests

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
    Param | Description| Type
    ------------ | ------------- | --------
    token | Authentication token  | string

    **Optional:**

    Param | Description| Type
    ------------ | ------------- | --------
    idStatus | Request Status ["ALL" to all status] | string
    page | Page Number  | string
    sortName | Name to sort  | string
    sortOrder | Order to sort [ASC or DESC]  | string
    limit | Page limit  | int

    **Status**
        
    Status | Description
    --- | --------- 
    ALL | All Status
    1 |  New
    2 | Repassed
    3 | On Attendance
    4 | Waiting for Approval
    5 | Finished
    6 | Rejected
    11 | Canceled by user
   
   Observation: 
   More than one status, separate with a comma. Example: 2,6,11
       


* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    
    Param | Description| Type
    ------------ | ------------- | --------
    page| Page number  | int
    total_pages| Total pages in query  | int
    records_per_page| Records per page | int
    total_records| Total records in query| int
    records| Object containing requests | Object
    code_request|  Request ID | int
    status_id | Status ID | int
    status_name | Status name | string
    status_color | Status color | string
    entry_date| Registration date | date
    subject| Request Subject | string
    expire_date| Deadline for attendance| date
    in_charge| Responsible attendant or group| string
    

    Example:

    ```json
    {
      "result": {
        "success": {
          "page": "1",
          "total_pages": 571,
          "records_per_page": "2",
          "total_records": "1141",
          "records": [
            {
              "code_request": "202004000006",
              "status_id": "1",
              "status_name": "Awaiting Service",
              "status_color": "#ff0033",
              "entry_date": "2020-04-22 10:30:00",
              "subject": "Make menu config.",
              "expire_date": "04/24/2020 10:30 AM",
              "in_charge": "Roger Garcia Mendes"
            },
            {
              "code_request": "202004000002",
              "status_id": "1",
              "status_name": "Awaiting Service",
              "status_color": "#ff0033",
              "entry_date": "2020-04-08 11:35:00",
              "subject": "Printer network error.",
              "expire_date": "04/10/2020 11:35 AM",
              "in_charge": "Roger Garcia Mendes"
            }
          ]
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
                "code": "0030",
                "message": "Invalid token, user not loged."
            }
        }
    }
    ```
