# Using the wizard

The package allows its users to easily create wizards within the console, asking for complexly scripted human input and using and manipulating that input throughout the process. 

In order to use the package, simply create a regular Artisan command (you can do so using the `php artisan make:command CommandName` command) and have it extend the `Shomisha\LaravelConsoleWizard\Command\Wizard` abstract class, instead of Laravel's default `Illuminate\Console\Command` class.

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;

class TestWizard extends Wizard
{
    public function getSteps(): array
    {
        return [];
    }

    public function completed()
    {
        // TODO: implement the completed() method
    }
}
```

## Specifying wizard steps

The test class provided in the example below contains two methods, `getSteps()` and `completed()`, which are the two methods you are required to implement in order to extend the `Wizard` class, as it is an abstract class.

The `Wizard::getSteps(): array` method must return an array of objects implementing the `Shomisha\LaravelConsoleWizard\Contracts\Step` interface, each of which represents a single step of your wizard. It is required that all members of the returned array implement the `Step` interface as this is in fact validated and the Wizard will not start if this condition is not met.

#### Valid `getSteps()` implementations

```php
    public function getSteps(): array
    {
        return [];
    }

    public function getSteps(): array
    {
        return [
            'name' => new \Shomisha\LaravelConsoleWizard\Steps\TextStep("What's your name?"),
            'gender' => new \Shomisha\LaravelConsoleWizard\Steps\ChoiceStep("What's your gender", ['M', 'F']),
        ];
    }

    use \Shomisha\LaravelConsoleWizard\Steps\TextStep;
    use \Shomisha\LaravelConsoleWizard\Steps\ChoiceStep;

    public function getSteps(): array
    {
        return [
            'name' => new TextStep("What's your name?"),
            'gender' => new ChoiceStep("What's your gender", ['M', 'F']),
        ];
    }
```

#### Invalid `getSteps()` implementations:

```php
    public function getSteps()
    {
        return [
            'user' => new \App\User(),
        ];
    }

    use App\User;

    public function getSteps()
    {
        return [
            'user' => new User(),
        ];
    }
```
Basically anything that does not implement the `Shomisha\LaravelConsoleWizard\Contracts\Step` may not be returned from the `Wizard::getSteps(): array` method. 

## Performing actions based on user input
