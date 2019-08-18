## Controller

```php
use Phalcon\Mvc\Controller;

class IndexController extends Controller
{
    /**
     * @AuthMiddleware("Example\AuthMiddleware\MustBeLoggedIn")
     * @AuthMiddleware("Example\AuthMiddleware\MustBeAdmin")
     */
    public function indexAction()
    {
        // ...
    }
}
```

All middleware classes must return `true` in order for the action to be processed.
