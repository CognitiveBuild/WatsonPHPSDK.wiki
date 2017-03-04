```php
namespace WatsonSDK\Common;
```

The interface used for standardizing the Watson token provider, which is for getting token from designated service implement by developers. The token provider class must implement this interface in order to interact with Watson services by using token.

>```php
interface TokenProviderInterface
```

To be called before sending requests to Watson services.
>```php
public function getToken();
```