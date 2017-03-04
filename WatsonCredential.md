The common class for constructing parameters to be sent to Watson services.

>```php
class WatsonCredential
```

Used to initialize a WatsonCredential instance from the parameters.
> ```php
function __construct($username = NULL, $password = NULL);
```
| Parameter | Description |
| --------- |-------------|
| username  | Username for basic authentication |
| password  | Password for basic authentication |

An alternative way of initializing WatsonCredential instance.
>```php
final public static function initWithCredentials($username, $password);
```
>| Parameter | Description |
| --------- |-------------|
| username  | Username for basic authentication |
| password  | Password for basic authentication |

Use token provider to initialize a WatsonCredential instance, the token provider must implement `TokenProviderInterface` interface.
>```php
final public static function initWithTokenProvider(TokenProviderInterface $token_provider);
```
>| Parameter | Description |
| --------- |-------------|
| token_provider  | An implementation of `TokenProviderInterface` |

Get username.
>```php
public function getUsername();
```

Set username to be authenticated with Watson services.
>```php
public function setUsername($val);
```

Get password.
>```php
public function getPassword();
```

Set password.
>```php
public function setPassword($val);
```

Get token provider instance.
>```php
public function getTokenProvider();
```

Set token provider instance.
>```php
public function setTokenProvider(TokenProviderInterface $val);
```


Get token string.
>```php
public function getToken();
```

Set token string.
>```php
public function setToken($token);
```

