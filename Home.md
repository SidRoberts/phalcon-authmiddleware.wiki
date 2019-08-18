## Installing

Install using Composer:

```bash
composer require sidroberts/phalcon-authmiddleware
```

For more information on the available releases, check out the [Changelog](https://github.com/SidRoberts/phalcon-authmiddleware/releases).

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
