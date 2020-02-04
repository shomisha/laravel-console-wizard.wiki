# Using the wizard

The package allows its users to easily create wizards within the console, asking for complexly scripted human input and using and manipulating that input throughout the process. 

In order to use the package, simply create a regular Artisan command (you can do so using the `php artisan make:command CommandName` command) and have it extend the `Shomisha\LaravelConsoleWizard\Command\Wizard` abstract class, instead of Laravel's default `Illuminate\Console\Command` class. You still need to configure this class the way you would a regular `Command` class, i.e. provide it with a `$signature` and `$description` properties. 

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;

class TestWizard extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'This is a test wizard.';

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

The `Wizard::getSteps(): array` method must return an array of objects implementing the `Shomisha\LaravelConsoleWizard\Contracts\Step` interface, each of which represents a single step of your wizard. It is required that all members of the returned array implement the `Step` interface as this is in fact validated and the Wizard will not start if this condition is not met and will throw an exception.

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
Basically anything that does not implement the `Shomisha\LaravelConsoleWizard\Contracts\Step` may not be returned from the `Wizard::getSteps(): array` method. You can read more about all the available steps on the [Available steps wiki page](https://github.com/shomisha/laravel-console-wizard/wiki/Available-steps).

## Performing actions based on user input

Merely collecting input does not create much value for the user without being able to do something with that input. The `Wizard::completed()` method is the one invoked after the wizard runs through all of the steps and prompts the user for input based on all of them. This method should contain the core logic of your command, and also perform any actions that depend on the user-provided data.

To access the input provided by your user you may use the `Wizard::answers` property. This is merely an instance of the `Illuminate\Support\Collection` class that contains all the data input by the user, keyed in the same way you keyed your steps. This allows you to access answers using the `Collection::get()` method like in the example below

```php
    function getSteps(): array
    {
        return [
            'first-name' => new TextStep('Your first name'),
            'last-name'  => new TextStep('Your last name'), 
        ];
    }

    function completed()
    {
        $firstName = $this->answers->get('first-name');
        $lastName = $this->answers->get('last-name');
    }
```

In addition to performing actions using the `Wizard::completed()` method you may also place your logic in modifier methods. You can read more about these on the [Modifier methods wiki page](https://github.com/shomisha/laravel-console-wizard/wiki/Modifier-methods).
