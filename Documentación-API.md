# Organizations

## `GET /organizations`

Returns all the organizations.

Response body example:

```json
{
  "organizations" : [
    {
      "id" : 974492841,
      "name" : "Organization User 1",
      "email" : "organization_user_1@example.com",
      "contact_name" : "Organization 1",
      "organization_type" : "Empresa",
      "slug" : "organization1",
      "avatar_url" : null
    },
    {
      "id" : 589088021,
      "name" : "Organization User 2",
      "email" : "organization_user_2@example.com",
      "contact_name" : "Organization 2",
      "organization_type" : "Cluster",
      "slug" : "organization2",
      "avatar_url" : null
    },
    {
      "id" : 337376646,
      "name" : "Organization User 3",
      "email" : "organization_user_3@example.com",
      "contact_name" : "Organization 3",
      "organization_type" : "Organismo Pu00fablico",
      "slug" : "organization3",
      "avatar_url" : null
    }
  ]
}
```

## `GET /organizations/:organization_id`

Returns the specified organization.

Response body example:

```json
{
  "organization" : {
    "id" : 974492841,
    "name" : "Organization User 1",
    "email" : "organization_user_1@example.com",
    "contact_name" : "Organization 1",
    "organization_type" : "Empresa",
    "slug" : "organization1",
    "avatar_url" : null
  }
}
```

## `POST /organizations/`

Creates and returns a new organization.

Request body example:

```json
{
  "organization" : {
    "name" : "Example",
    "email" : "example@example.com",
    "organization_type" : "PyME",
    "contact_name" : "Example Contact",
    "slug" : "example",
    "avatar" : "base64_string"
  }
}
```

Response body example:

```json
{
  "organization" : {
    "id" : 23567,
    "name" : "Example",
    "email" : "example@example.com",
    "organization_type" : "PyME",
    "contact_name" : "Example Contact",
    "slug" : "example",
    "avatar_url" : "http://assets.example.com/test.jpg"
  }
}
```

## `PUT /organizations/:organization_id`

Updates a returns an organization.

Request body example:

```json
{
  "organization" : {
    "name" : "Example",
    "email" : "example@example.com",
    "organization_type" : "PyME",
    "contact_name" : "Example Contact",
    "slug" : "example",
    "avatar" : "base64_string"
  }
}
```

Response body example:

```json
{
  "organization" : {
    "id" : 23567,
    "name" : "Example",
    "email" : "example@example.com",
    "organization_type" : "PyME",
    "contact_name" : "Example Contact",
    "slug" : "example",
    "avatar_url" : "http://assets.example.com/test.jpg"
  }
}
```

## `DELETE /organizations/:organization_id`

Deletes an organization.
