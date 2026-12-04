# Issues-Uebung-2

[Originaldatei](../../doc/Uebung-02/Issues-Uebung-2.txt)

Textauszug zur Anforderungsanalyse. Abbildungen und Layout stehen im Original.

Issue 2: API endpoint add company
-------

**Requirements**
Add the endpoint to add new companies.
| Item| Description|
| :----- | :----- |
| Method | `POST` |
| URL | `/api/company` |
| Request body | `{"name": "...", "email": "..."}` |
| Response status | `CREATED`: company added<br/> `INTERNAL_SERVER_ERROR`: adding failed |
| Response body| `{"id": ".", "name": "...", "email": "..."}` |

**Test**
- [ ] POST request with valid request body returns `CREATED` and a response body with id. Company is stored in DB.
- [ ] POST request with invalid request body returns `INTERNAL_SERVER_ERROR` and an empty response body. No modification in DB.


Issue 3: API endpoint read all companies
-------

**Requirements**
Add the endpoint to read all companies.
| Item| Description|
| :----- | :----- |
| Method | `GET` |
| URL | `/api/company` |
| Response status | `OK` |
| Response body| Array with companies or an empty array, if no companies exist.

**Test**
1. GET request for `/api/company`, save the response.
2. Add a new company.
3. Repeat GET request. Validate that new company was added.


Issue 4: API endpoint read company by id
-------

**Requirements**
Add the endpoint to read a single company by id.
| Item| Description|
| :----- | :----- |
| Method | `GET` |
| URL | `/api/company/{id}` |
| Response status | `OK`: company found<br/> `NOT_FOUND`: no company with given id |
| Response body| For valid id: `{"id": ".", "name": "...", "email": "..."}` |

**Test**
- [ ] GET request with valid id. Validate status is `OK`. Compare the response with the company stored in DB.
- [ ] GET request with invalid id. Validate status is `NOT_FOUND`.
