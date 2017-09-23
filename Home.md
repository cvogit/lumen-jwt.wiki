### To create and interact with the token

`
use Cvogit\LumenJWT\JWT;  
`

Create the object, such as through the constructor:
```
public function __construct(JWT $jwt)
{
	$this->jwt = $jwt;
}
```

To create a default token:
```
$this->jwt->create();
```

To sign the token with anything you like, pass it in as the first parameter:
```
$jti = $user->password;
$this->jwt->create($jti);
```

To create a token with public claims, create the claims in an array and pass it in as the second parameter. The first parameter can be NULL.
```
$claims = array("example" => "An item");
$this->jwt->create(NULL, $claims);
```

To create a token with public claims, create the claims in an array and pass it in as the second parameter. The first parameter can be NULL.
```
$claims = array("example" => "An item");
$this->jwt->create(NULL, $claims);
```

To decode a token:
```
$this->jwt->decode($token);
```

To parse a token from a request and decode it, such as in a controller:
```
public function testRoute(Request $request)
{
	$payload $this->jwt->extract($request);
	...
}
```
## To protect the route

```
$router->group(['middleware' => 'jwt'], function () use ($app) {
	$app->get('testRoute', 'Controller@testRoute');
});
```