
To better exemplify the benefits of using **FastEndpoints** we are going to build an API for manipulating blog posts.

This API needs to be able to:

* Create
* Retrieve
* Update
* Delete a blog post
* **(bonus)** List all blog posts

## JSON schemas

For this scenario, we are going to create two JSON schemas: 1) for validating the request payload and another 2) to discard unwanted fields from responses (e.g. sensitive information).

### Request payload (create/update)

For the payload we decided to accept the following fields: 1) _post_title_, 2) _post_status_, 3) _post_type_ and 4) optionally _post_content_

```json
{
  "type": "object",
  "properties": {
    "post_title": {
      "type": "string"
    },
    "post_status": {
      "enum": ["publish", "draft", "private"]
    },
    "post_type": {
      "const": "post"
    },
    "post_content": {
      "type": "string",
      "contentMediaType": "text/html"
    }
  },
  "required": ["post_title", "post_status", "post_type"]
}
```

### Response (retrieve)

For the response we decided to only return the following fields: 1) _post_title_ and 2) optionally _post_excerpt_

```json
{
  "type": "object",
  "properties": {
    "post_title": {
      "type": "string"
    },
    "post_excerpt": {
      "type": "string",
      "contentMediaType": "text/html"
    }
  },
  "required": ["post_title"]
}
```

## Getting things together 🔨

With our JSON schemas done we can now start writing some code 🤓

In this case, we are creating a plugin - don't forget that logic shouldn't be contained in a theme - with the following structure:

```
my-plugin
│   my-plugin.php  # Registers the plugin provider
│
└───src
│   │
│   └───Api
│   │   │
│   │   └───Endpoints
│   │   │   │   Posts.php
│   │   │
│   │   └───Schemas
│   │       │
│   │       └───Posts
│   │           │   Get.json
│   │           │   CreateOrUpdate.json
│   │
│   │
│   └───Providers
│       │   ApiServiceProvider.php
│       │   MyPluginProvider.php  # Bootstraps my plugin
│
└───tests
```
