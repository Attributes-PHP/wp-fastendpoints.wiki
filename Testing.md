For testing our **WP-FastEndpoints** router we are going to use [pest/php](https://pestphp.com/).

Pest is a testing framework that makes it super easy to test functionality in PHP,
that's why we are going to use it here. However, if you have a preference for some other testing
framework, the same principles should apply 😊

## Testing dependencies

The first, we have to add the following two dependencies:

```bash
composer require mockery/mockery --dev  # For mocking classes/functions
composer require dingo-d/wp-pest --dev  # Adds Pest support for integration tests
```

## Unit tests

As an example of a unit test, we are going add a test to check the 1) request payload schema
used and 2) the necessary user permissions on the endpoint that allows a user to create a new blog post.

We could have separated each assertion in it's own unit test but for the sake of simplicity we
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
Specially, regarding to this part ```$router ??```. This allows us to replace our original router with our mocked version.

As you might notice, this is just pure PHP code nothing magical! 🪄

## Integration tests

Regarding integration tests, there is a bit more work.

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

