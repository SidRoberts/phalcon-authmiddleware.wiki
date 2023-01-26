## Version Requirements

[![](https://img.shields.io/badge/Phalcon-%3E%3D%205.0.0-76C39B?style=for-the-badge)]()

[![](https://img.shields.io/badge/PHP-%3E%3D%208.0.0-777BB3?style=for-the-badge)]()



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
