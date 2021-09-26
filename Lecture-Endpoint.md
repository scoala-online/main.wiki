> [**Wiki**](https://github.com/scoala-online/main/wiki) ▸ Endpoints ▸ **Lecture**

# Lecture

Contains data of all lectures available on our e-learning platform.

The Lecture endpoint is a representation of the lectures added to the application. The endpoint's
purpose is to facilitate accessing, creating, updating and deleting these files.


## Endpoints

### `GET` ***/lectures/***
> Retrieves all of the available lectures.

### Sample Response

***Status code***: `200`\
***Body***:
```json
[
  {
    "id": "cc327880f-9252-444b-94c2-b3b28c006",
    "document": "Vectors and Spaces",
  },
  {
    "id": "b3b28c006-8883-9252-914a-cc327880f",
    "document": "Foundations of American Democracy",
  },
]
```
---
### `GET` ***/lectures/:id***
> Retrieves the lecture with the provided ***id***.

### Parameters

#### Path Parameters

|**Path Parameter**|**Description**|
|-|-|
|`:id`|The `id` of the lecture entry.|

### Sample Response

***Status code***: `200`\
***Body***:
```json
{
  "id": "b3b28c006-8883-9252-914a-cc327880f",
  "document": "Civil liberties and civil rights",
}
```

***Status code***: `404`\
***Body***:
```json
{
    "error": "Not Found",
}
```
---
### `POST` ***/lectures/***
> Adds an ***entry*** composed in the body as a lecture.
> If the title attribute is null or empty, it will return an error.

### Sample Response

***Status code***: `201`\
***Request Body***:
```json
{
    "document": "Adding decimals"
}
```
***Response Body***:
```json
{
    "id": "61112f24-c44b-455a-9xxa-01ff2af1xx01",
    "document": "Adding decimals"
}
```
***Status code***: `400`\
***Request Body***:
```json
    "document":""
```
***Response Body***:
```json
{
    "error": "Bad Request",
}
```
---
### `PATCH` ***/lectures/:id***
> Sends an entity at the specified ***id*** with the lecture ***entry*** that has been updated.
### Parameters

#### Path Parameters
|**Path Parameter**|**Description**|
|-|-|
|`:id`|The `id` of the lecture entry.|

### Sample Response

***Status code***: `200`\
***Request Body***:
```json
{
  "title": "Exponents",
}
```
***Response Body***:
```json
{
    "id": "3b28c006-8883-9252-914a-cc327880f",
    "title": "Exponents"
}
```

***Status code***: `404`\
***Request Body***:
```json
{
    "title": "Exponents2"   
}
```
***Response Body***:
```json
{
    "error": "Not Found",
}
```

***Status code***: `400`\
***Body***:
```json
    "document":""
```
***Response Body***:
```json
{
    "error": "Bad Request",
}
```
---
### DELETE ***/lectures/:id***
> Deletes the lecture with the provided ***id***.

### Parameters

#### Path Parameters

|**Path Parameter**|**Description**|
|-|-|
|`:id`|The `id` of the lecture entry.|

### Sample Response

***Status code***: `200`\
***Body***:
```json
```
***Status code***: `404`\
***Body***:
```json
{
    "error": "Not Found",
}
```