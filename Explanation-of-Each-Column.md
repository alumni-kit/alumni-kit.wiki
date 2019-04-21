## Metadata
* **id:** The index to identify each row.
* **Status:** The status of each row.
  * **Complete:** All of the fields have been filled.
  * **Partial:** Some of the fields have been filled.
  * **Error:** An error occurred while searching for information.
* **Number of Possible Matches:**  The number of possible people that Pipl returned for a given row.
* **Last Update:** The last time a row was updated with new information from Pipl.

## People Data
The following fields will be updated by Pipl:
* `First Name`
* `Last Name`
* `Email1`
* `Email2`
* `Phone1`
* `Phone2`
* `Mailing Address`
* `Education`
* `Job`

Make sure that each of these columns are typed exactly as above. The application won't be able to recognize the column if it is spelled slightly differently or has different casing (ex. `email1` and `Email 1` will not work).