
To better exemplify the benefits of using **FastEndpoints** we are going to build an API for manipulating blog posts.

This API needs to be able to:

* Create
* Retrieve
* Update and
* Delete a blog post

Full source code can be found at **[matapatos/wp-fastendpoints-my-plugin »](https://github.com/matapatos/wp-fastendpoints-my-plugin)**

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
      "enum": ["publish", "draft", "private"],
      "default": "publish"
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
│   composer.json
│
└───src
│   │
│   └───Api
│   │   │
│   │   └───Endpoints
│   │   │   │   Posts.php  # Holds our custom endpoints
│   │   │
│   │   └───Schemas
│   │       │
│   │       └───Posts
│   │           │   CreateOrUpdate.json  # Request payload schema
│   │           │   Get.json             # Response schema
│   │
│   │
│   └───Providers
│       │   ApiServiceProvider.php       # Registers all routers
│       │   MyPluginProvider.php         # Bootstraps my plugin
│
└───tests
```

### The actual code

The first thing we need to do is to create a Router and pass the directory where we want look
for JSON schemas:

```php
use Wp\FastEndpoints\Router;

$router = new Router('posts', 'v1');
$router->appendSchemaDir(MY_PLUGIN_PATH.'/src/Schemas');
```

NOTE: We will only register the REST endpoints after calling `$router->register()`. However, we should only
call this function after declaring all endpoints.

#### Create a post

```php
$router->post('/', function (\WP_REST_Request $request): int|WP_Error {
    $payload = $request->get_params();
    return wp_insert_post($payload);
})
->schema('Posts/CreateOrUpdate')
->hasCap('publish_posts');
```

The code above checks the following:

- That the user is logged in and has the [*publish_posts*](https://wordpress.org/documentation/article/roles-and-capabilities/#publish_posts) capability
- That the request payload matches the *Schemas/Posts/CreateOrUpdate.json* JSON schema

If both of these checks are valid it calls the request handler and creates a post.

#### Retrieve a post

```php
use Wp\FastEndpoints\Helpers\WpError;

$router->get('(?P<post_id>[\d]+)', function (\WP_REST_Request $request) {
    $postId = $request->get_param('post_id');
    $post = get_post($postId);
    return $post ?: new WpError(404, "Post not found");
})
->returns('Posts/Get')
->hasCap('read');
```

Here, we check if the user is logged in (i.e. via the lowest WP capability: _read_) and if successful
retrieves only the fields specified in the *Schemas/Posts/Get.json* JSON schema.

#### Update a post

```php
$router->put('(?P<post_id>[\d]+)', function (\WP_REST_Request $request): int|WP_Error {
    $payload = $request->get_params();
    $payload['ID'] = $request->get_param('post_id');
    return wp_update_post($payload);
})
->schema('Posts/CreateOrUpdate')
->hasCap('edit_posts', '{post_id}');
```

Similarly to creating a post, here we check for the same request payload. However, in this case we check
that the given user has edit permissions on that given post id. This is done via the `{post_id}`, where the
name between the curly braces needs to match a given [WP_REST_Request parameter](https://developer.wordpress.org/reference/classes/wp_rest_request/get_param/).

#### Delete a post

```php
use Wp\FastEndpoints\Helpers\WpError;

$router->delete('(?P<post_id>[\d]+)', function (\WP_REST_Request $request) {
    $postId = $request->get_param('post_id');
    $post = wp_delete_post($postId);
    return $post ?: new WpError(500, "Unable to delete post");
})
->returns('Posts/Get')
->hasCap('delete_posts', '{post_id}');
```

### Everything together

```php
"""
Api/Endpoints/Posts.php
"""
use Wp\FastEndpoints\Helpers\WpError;
use Wp\FastEndpoints\Router;

$router = new Router('posts', 'v1');
$router->appendSchemaDir(MY_PLUGIN_PATH.'/src/Schemas');

// Creates a post
$router->post('/', function (\WP_REST_Request $request): int|WP_Error {
    $payload = $request->get_params();
    return wp_insert_post($payload);
})
->schema('Posts/CreateOrUpdate')
->hasCap('publish_posts');

// Fetches a single post
$router->get('(?P<post_id>[\d]+)', function (\WP_REST_Request $request) {
    $postId = $request->get_param('post_id');
    $post = get_post($postId);
    return $post ?: new WpError(404, "Post not found");
})
->returns('Posts/Get')
->hasCap('read');

// Updates a post
$router->put('(?P<post_id>[\d]+)', function (\WP_REST_Request $request): int|WP_Error {
    $payload = $request->get_params();
    $payload['ID'] = $request->get_param('post_id');
    return wp_update_post($payload);
})
->schema('Posts/CreateOrUpdate')
->hasCap('edit_posts', '{post_id}');

// Deletes a post
$router->delete('(?P<post_id>[\d]+)', function (\WP_REST_Request $request) {
    $postId = $request->get_param('post_id');
    $post = wp_delete_post($postId);
    return $post ?: new WpError(500, "Unable to delete post");
})
->returns('Posts/Get')
->hasCap('delete_posts', '{post_id}');

// IMPORTANT: If no service provider is used make sure to call the following function here:
// $router->register();
```

```php
"""
Providers/ApiServiceProvider.php
"""

use Wp\FastEndpoints\Router;

class ApiServiceProvider {
    public function register() {
        $mainRouter = new Router('my-plugin', 'v1');
        require_once \MY_PLUGIN_DIR.'/src/Api/Endpoints/Posts.php';
        $mainRouter->includeRouter($router);
        $mainRouter->register();
    }
}
```

By including our router into a main one our endpoints end up inheriting the parent router namespace and version as well, like:

- POST /my-plugin/v1/my-posts/v1/
- GET /my-plugin/v1/my-posts/v1/(?P<post_id>[\d]+)
- PUT /my-plugin/v1/my-posts/v1/(?P<post_id>[\d]+)
- DELETE /my-plugin/v1/my-posts/v1/(?P<post_id>[\d]+)
