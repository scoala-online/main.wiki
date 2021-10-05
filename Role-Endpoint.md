> [**Wiki**](https://github.com/scoala-online/main/wiki) ▸ Endpoints ▸ **Role**

# Role

Contains data of all roles available on our e-learning platform.

The Role endpoint is a representation of the roles added to the application. The endpoint's
purpose is to facilitate accessing, creating, updating and deleting these resources.

## Endpoints

### `GET` ***/roles/***
> Retrieves all the entries
### Sample response

***Status code***: `200`\
**Body**:
```json
[
    {
        "id": "662d426a-cfb9-4f9e-ac50-ae719194257d",
        "name": "ROLE_STUDENT"
    },
    {
        "id": "7b1d518c-8106-41e4-800f-fb14c38671f6",
        "name": "ROLE_TEACHER"
    },
    {
        "id": "32ddf1f6-7e0c-4984-820e-9b008876c0ed",
        "name": "ROLE_ADMIN"
    }
]
```


### `GET` ***/roles/:id***
> Retrieves the entry with the provided id

### Parameters

#### Path Parameters

|**Path Parameter**|**Description**|
|-|-|
|`:id`|The `id` of the role entry.|

### Sample response

***Status code***: `200`\
**Body**:
```json
{
    "id": "662d426a-cfb9-4f9e-ac50-ae719194257d",
    "name": "ROLE_STUDENT"
}
```

***Status code***: `404`\
**Body**:
```json
{
    "error": "Not Found"
}

```



### `POST` ***/roles/***
> Creates a new entry
### Sample response

***Status code***: `201`\
***Request Body***:
```json

{
    "name": "ROLE_EXAMPLE"
}

```
***Response Body***:

```json
{
    "id": "6a144d71-f7dc-4203-bb66-c280bde12350",
    "name": "ROLE_EXAMPLE"
}

```

***Status code***: `400`

***Request Body***:
```json

{
    "name": "",
}

```
***Response Body***:

```json
{
    "error": "POST: Role Invalid Name",
}

```



### `PATCH` ***/roles/:id***
> Edits the entry with the provided id

### Parameters

#### Path Parameters
|**Path Parameter**|**Description**|
|-|-|
|`:id`|The `id` of the role entry.|


### Sample response

***Status code***: `200`\
***Request Body***:
```json

{
    "name": "ROLE_EXAMPLE_EDITED"
}

```
***Response Body***:

```json
{
    "id": "6a144d71-f7dc-4203-bb66-c280bde12350",
    "name": "ROLE_EXAMPLE_EDITED"
}
```

***Status code***: `400`

***Request Body***:
```json

{
    "name": "",
}

```
***Response Body***:

```json
{
    "error": "POST: Role Invalid Name",
}

```

***Status code***: `404`

***Request Body***:
```json

{
    "name": "ROLE_EXAMPLE",
}

```
***Response Body***:

```json
{
    "error": "Role not found",
}

```





### `DELETE` ***/roles/:id***
> Deletes the entry with the provided id
### Parameters

#### Path Parameters

|**Path Parameter**|**Description**|
|-|-|
|`:id`|The `id` of the role entry.|

### Sample response

***Status code***: `200`

***Body***:

```json

```

***Status code***: `404`


***Body***:

```json
{
    "error": "Not Found",
}

```

