Get the list of documents
----

**Path:**  `/documents/`

**Method:** `GET`

**Optional Query Parameters**

  `offset=[integer]` - The offset at which the list of documents should start.

 `limit=[integer]` - The number of documents.

 `order=["ascending" | "descending"]` - The order of retrieval of the documents (default = `"ascending"`)


**Success Response:**

- **Code:** 200 OK

  **Sample Content:** 
```JSON
{
  "documents": ["a8319a9c-7a68-407e-859a-63c21fd7660b"],
  "totalCount": 1, 
  "links": [{"rel":"self","href":"/documents"}]
}
```


**Error Response:** 

- **Code:** 400 Bad Request - Invalid request params input

**Sample Call:**
```
curl 'http://localhost:3000/documents/'
```

------

Store a document
----

**Path:**  `/documents/`

**Method:** `POST`

**Payload:**

   `{ISO Date} changeDate` - The modification date of the document

   `{string} documentId` - The document identifier.

   `{object} document` - The document to store


**Success Response:**

- **Code:** 201 Created

  **Sample Content:** 
```JSON
{
    "links":[
        {"rel":"self","href":"http://localhost:3000/documents"},
        {"rel":"document","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b"}
    ]
}
```

**Error Response:** 

- **Code:** 400 Bad Request - Invalid request payload input

- **Code:** 500 Internal Server Error



**Sample Call:**
```
curl 'http://localhost:3000/documents/' -v -d '{
    changeDate: "2018-07-24T09:24:26.300Z",
    documentId: "a8319a9c-7a68-407e-859a-63c21fd7660b",
    document: {
        property1: "value1",
        property2: "value2",
        property3: "value3"
}'
```
------

Retrieve a document
----

**Path:**  `/documents/{documentId}`

**Method:** `GET`

**Route parameters:**

   `{string} documentId` - The document identifier.


**Success Response:**

- **Code:** 200 OK

  **Sample Content:** 
```JSON
{
    "documentId": "a8319a9c-7a68-407e-859a-63c21fd7660b",
    "document": {
        "property1": "value1",
        "property2": "value2",
        "property3": "value3"
    },
    "currentVersion":1,
    "links": [
        {"rel":"self","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b"}, 
        {"rel":"versions","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b/versions"},
        {"rel":"version","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b/versions/1}
    ]
}
```

**Error Response:** 

- **Code:** 400 Bad Request - Invalid request params input
- **Code:** 404 Not Found - No document with the id ${documentId} could be found.`


**Sample Call:**
```
curl 'http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b'
```

------

Retrieve a list of versions of a document
----

**Path:**  `/documents/{documentId}/versions`

**Method:** `GET`

**Route parameters:**

   `{string} documentId` - The document identifier.

**Optional Query Parameters**

  `offset=[integer]` - The offset at which the list of documents should start.

 `limit=[integer]` - The number of documents.

 `order=["ascending" | "descending"]` - The order of retrieval of the documents (default = `"ascending"`)

**Success Response:**

- **Code:** 200 OK

  **Sample Content:** 
```JSON
{
    "documentId": "a8319a9c-7a68-407e-859a-63c21fd7660b",
    "versions": [
        {"versionId":1, "modificationDate":"2018-07-24T09:24:26.300Z"}
    ],
    "totalCount": 1,
    "links": [
        {"rel":"self","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b/versions"},
        {"rel":"document","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b"}
    ]
}
```

**Error Response:** 

- **Code:** 400 Bad Request - Invalid request params input


**Sample Call:**
```
curl 'http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b/versions'
```
------

Retrieve a specific version of a document
----

**Path:**  `/documents/{documentId}/versions/{versionId}`

**Method:** `GET`

**Route parameters:**

   `{string} documentId` - The document identifier.

   `{string} versionId` - The version identifier.

**Success Response:**

- **Code:** 200 OK

  **Sample Content:** 
```JSON
{
    "documentId":"a8319a9c-7a68-407e-859a-63c21fd7660b",
    "document": {
        "property1": "value1",
        "property2": "value2"
    },
    "version": 2,
    "modificationDate": "2018-07-24T09:24:26.300Z",
    "links": [
        {"rel":"self","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b/versions/2"},
        {"rel":"diff","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b/versions/2/diff"},
        {"rel":"document","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b"}
    ]
}
```

**Error Response:** 

- **Code:** 400 Bad Request - Invalid request params input
- **Code:** 404 Not Found - No version #{versionId} could be found for the document {documentId}


**Sample Call:**
```
curl 'http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b/versions/1'
```
------

Get a diff between a specific version of a document and the previous one
----

**Path:**  `/documents/{documentId}/versions/{versionId}/diff`

**Method:** `GET`

**Route parameters:**

   `{string} documentId` - The document identifier.

   `{string} versionId` - The version identifier.

**Success Response:**

- **Code:** 200 OK

  **Sample Content:** 
```JSON
{
    "documentId": "a8319a9c-7a68-407e-859a-63c21fd7660b",
    "version": 2,
    "diff":{
        "property3__deleted": "value3"
    },
    "links":[
        {"rel":"self","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b/versions/2/diff"},
        {"rel":"version","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b/versions/2"},
        {"rel":"document","href":"http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b"}
    ]
}
```

**Error Response:** 

- **Code:** 400 Bad Request - Invalid request params input
- **Code:** 404 Not Found - No version #{versionId} could be found for the document {documentId}


**Sample Call:**
```
curl 'http://localhost:3000/documents/a8319a9c-7a68-407e-859a-63c21fd7660b/versions/2/diff'
```