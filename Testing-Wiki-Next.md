## **1. Create Project API**

### **End Point**

POST

```
 /project
```
### **Request Body**

```
{
  "name": "Test Project",
  "description": "This is a sample project description for Test Project"
}
```
#### **Description**

| Field | Type | Description |
|---|---|---|
| name | String | Name of the project |
| description | String | Description of project |

### **Response Body**

```
{
    "id": "6819c13e44b3e845d05a9da1",
    "name": "Test Project",
    "message": "Project created successfully.",
    "error": false
}
```
#### **Description**

| Field | Type | Description |
|---|---|---|
| id | String | Unique identifier of the created project |
| name | String | Name of the created project |
| message | String | Message indicating operation result |
| error | Boolean | True if an error occurred, false otherwise |

## **2. Get All Projects API**

### **End Point**

GET

```
/project
```
**Response Body**

```
[
    {
        "id": "6819c13e44b3e845d05a9da1",
        "name": "Test Project",
        "description": "This is a sample project description for Test Project",
        "createdBy": "Test User",
        "createdOn": null,
        "clientCode": null,
        "productOwners": null,
        "totalTests": 100,
        "lastEditOn": "2025-05-06T13:35:42.672811"
    }
]
```
#### **Description**

| Field | Type | Description |
|---|---|---|
| id | String | Project ID |
| name | String | Project Name |
| description | String | Project Description |
| createdBy | String | Creator's username or ID |
| createdOn | LocalDateTime | Creation timestamp |
| clientCode | String | Client associated with the project |
| productOwners | List | Product owners of the project |
| totalTests | Integer | Total number of tests in the project |
| lastEditOn | LocalDateTime | Last edited timestamp |

## **3. Get Project by ID API**

### **End Point**

GET

```
/project/{projectId}
```
### **Path Param**

| Field | Type | Description |
|---|---|---|
| projectId | String | ID of the project to fetch |

### **Response Body**

```
{
    "id": "6819c13e44b3e845d05a9da1",
    "name": "Test Project",
    "description": "This is a sample project description for Test Project",
    "createdBy": "Test User",
    "createdOn": null,
    "clientCode": null,
    "productOwners": null,
    "totalTests": 100,
    "lastEditOn": "2025-05-06T13:40:04.691371"
}
```
## **4. Get Projects By Filters**

### **End Point**

```
project/filter?name={name}&createdBy={createdBy}&clientCode={clientCode}
```
### **Query Param**

| Query Param | Type | Description |
|---|---|---|
| name | String | Filter by project name |
| createdBy | String | Filter by creator's username |
| clientCode | String | Filter by client code |

### **Response Body**

```
[
  {
    "id": "6819c13e44b3e845d05a9da1",
    "name": "Test Project",
    "description": "This is a sample project description for Test Project",
    "createdBy": "admin",
    "createdOn": "2025-05-06T09:27:39.185Z",
    "clientCode": "zomind",
    "productOwners": ["user1", "user2"],
    "totalTests": 100,
    "lastEditOn": "2025-05-07T10:00:00.000Z"
  }
]
```
### **Description**

| Field | Type | Description |
|---|---|---|
| id | String | Unique ID of the project |
| name | String | Name of the project |
| description | String | Description of the project |
| createdBy | String | Creator of the project |
| createdOn | LocalDateTime  | Timestamp when project created |
| clientCode | String | Code of the client |
| productOwners | List of Strings | Users owning the product |
| totalTests | Integer | Number of test cases linked |
| lastEditOn | LocalDateTime | Timestamp of last modification |

## **5. Update Project By ID**

### **End Point**

```
project/{projectId}
```
### **Path Param**

| Path Param | Type | Description |
|---|---|---|
| projectId | String | ID of the project to update |

### **Request Body**

**Json**

```
{
  "name": "Updated Project Name",
  "description": "Updated project description"
}
```
### **Description**

| Field | Type | Description |
|---|---|---|
| name | String | Updated name of project |
| description | String | Updated project details |

### **Response Body**

**Json**

```
{
  "id": "6819c13e44b3e845d05a9da1",
  "name": "Updated Project Name",
  "message": "Project updated successfully.",
  "error": false
}
```
### **Description**

| Field | Type | Description |
|---|---|---|
| id | String | Project ID |
| name | String | Updated project name |
| message | String | Response message |
| error | Boolean | Indicates if an error occurred |

## **6. Delete Project By ID**

### **End Point**

```
project/{projectId}
```
### **Path Param**

| Path Param | Type | Description |
|---|---|---|
| projectId | String | ID of the project to delete |

### **Response Body**

**Json**

```
{
  "message": "Project deleted successfully.",
  "success": true
}
```
### **Description**

| Field | Type | Description |
|---|---|---|
| message | String | Result of deletion |
| success | Boolean | Indicates if deletion was successful |
