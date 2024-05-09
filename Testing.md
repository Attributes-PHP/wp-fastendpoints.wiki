For testing our **WP-FastEndpoints** router we are going to use [pest/php](https://pestphp.com/).

Pest is a testing framework that makes it super easy to test functionality in PHP,
that's why we are going to use it here. However, if you have a preference for some other testing
framework, the same principles should apply 😊

Full source code can be found at [**matapatos/wp-fastendpoints-my-plugin »**](https://github.com/matapatos/wp-fastendpoints-my-plugin)

## Testing dependencies

First, let's add all the necessary testing dependencies:

```bash
composer require mockery/mockery --dev  # For mocking classes/functions
composer require dingo-d/wp-pest --dev  # Adds Pest support for integration tests
```

## Testing structure

For testing our plugin, we are going to assume the following structure:

```
my-plugin
│   my-plugin.php
│   composer.json
│
└───src
│       (...)
│
└───tests
    │   bootstrap.php   # Loads WordPress for integration tests
    │   Helpers.php     # Helper functions
    │   Pest.php        # Pest configuration file
    │
    └───Integration
    │       PostsApiTest.php
    │
    └───Unit
            PostsApiTest.php
```

## Integration tests

Integration tests, are a bit tricky to set up.

The following needs to happen in order to successfully run them:

1) Load WordPress
2) Replace the default _TestCase_ class with one with enhanced WordPress functionalities
   (e.g. to easily create users or posts)
3) Create the REST server and boot it using the [`rest_api_init`](https://developer.wordpress.org/reference/hooks/rest_api_init/)
   hook

### _wp-pest_ to the resque 🦸

However, thanks to [wp-pest](https://github.com/dingo-d/wp-pest) most of this trouble is no longer
an issue. By simply running the command bellow, it will automatically pull the WordPress
version you want and also set up the tests directory for you.

```bash
./vendor/bin/wp-pest setup plugin --plugin-slug my-plugin --wp-version 6.4.4
```

Its important to note 

### Before and after hooks

```php
use MyPlugin\Tests\Helpers;
use Yoast\WPTestUtils\WPIntegration\TestCase;

if (! Helpers::isIntegrationTest()) {
    return;
}

/*
 * We need to provide the base test class to every integration test.
 * This will enable us to use all the WordPress test goodies, such as
 * factories and proper test cleanup.
 */
uses(TestCase::class);

beforeEach(function () {
    parent::setUp();
    // Set up a REST server instance.
    global $wp_rest_server;
    $this->server = $wp_rest_server = new \WP_REST_Server();
    do_action('rest_api_init', $this->server);
});

afterEach(function () {
    global $wp_rest_server;
    $wp_rest_server = null;
    parent::tearDown();
});
```

### Our integration test 🙃

```php
test('Create a new post', function () {
    // Create user with correct permissions
    $userId = $this::factory()->user->create();
    $user = get_user_by('id', $userId);
    $user->add_cap('publish_posts');
    // Make request as that user
    wp_set_current_user($userId);
    $request = new \WP_REST_Request('POST', '/my-plugin/v1/posts');
    $request->set_body_params([
        'post_title' => 'My testing message',
        'post_status' => 'publish',
        'post_type' => 'post',
        'post_content' => '<p>Message body</p>',
    ]);
    $response = $this->server->dispatch($request);
    expect($response->get_status())->toBe(200);
    $postId = $response->get_data();
    // Check that the post details are correct
    expect(get_post($postId))
        ->toBeInstanceOf(\WP_Post::class)
        ->toHaveProperty('post_title', 'My testing message')
        ->toHaveProperty('post_status', 'publish')
        ->toHaveProperty('post_type', 'post')
        ->toHaveProperty('post_content', '<p>Message body</p>');
})->group('api', 'posts');
```

## Unit tests

As an example of a unit test, we are going add a test to check the 1) request payload schema
used and 2) the necessary user permissions on the endpoint that allows a user to create a new blog post.

We could have separated each assertion in its own unit test but for the sake of simplicity we
are going to make both of them in the same test.

```php
test('Creating post endpoint has correct permissions and schema', function () {
    // Create endpoint mock
    $endpoint = Mockery::mock(Endpoint::class);
    // Assert that the request payload schema passed is correct
    $endpoint
        ->shouldReceive('schema')
        ->once()
        ->with('Posts/CreateOrUpdate')
        ->andReturnSelf();
    // Assert that user permissions are correct
    $endpoint
        ->shouldReceive('hasCap')
        ->once()
        ->with('publish_posts');
    // Create router. Make sure that var name matches your router variable
    $router = Mockery::mock(Router::class)
        ->makePartial();
    // Assert that router endpoint is called
    $router
        ->shouldReceive('post')
        ->once()
        ->with('/', Mockery::type('callable'))
        ->andReturn($endpoint);
    // Needed to attach endpoints
    require \ROUTERS_DIR.'/Posts.php';
})->group('api', 'posts');
```

The reason we are able to make the assertions above is
[due to this line](https://github.com/matapatos/wp-fastendpoints/wiki/Quick-start#the-actual-code---srcapirouterspostsphp).
Specially, regarding this part ```$router ??```. This allows us to replace our original router with our mocked version.

As you might notice, this is just pure PHP code nothing magical! 🪄
