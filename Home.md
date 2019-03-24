## Installing

Install using Composer:

```bash
composer require sidroberts/phalcon-authmiddleware
```

You'll need to add the event to the `dispatcher` DI service:

```php
use Phalcon\Mvc\Dispatcher;

$di->set(
    "dispatcher",
    function () use ($di) {
        $dispatcher = new Dispatcher();

        // ...

        $eventsManager = $di->getShared("eventsManager");

        $eventsManager->attach(
            "dispatch:beforeExecuteRoute",
            new \Sid\Phalcon\AuthMiddleware\Event()
        );

        $dispatcher->setEventsManager($eventsManager);

        // ...

        return $dispatcher;
    },
    true
);
```

Now, you can create middleware classes:

```php
namespace Example\AuthMiddleware;

use Phalcon\Mvc\User\Plugin;
use Sid\Phalcon\AuthMiddleware\MiddlewareInterface;

class MustBeLoggedIn extends Plugin implements MiddlewareInterface
{
    public function authenticate() : bool
    {
        $loggedIn = $this->auth->isLoggedIn();

        if (!$loggedIn) {
            $this->flash->error(
                "You must be logged in."
            );

            $this->response->redirect(
                "login"
            );

            return false;
        }

        return true;
    }
}
```



## Example

### Controller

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
