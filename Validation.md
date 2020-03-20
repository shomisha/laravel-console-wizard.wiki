# Validation

With any system that allows users to input values, it is important to be able to validate the user provided input. This package provides you with simple but powerful mechanisms for validating the answers provided by your users. There are two strategies to validating user input: validating on a per step basis and validating the complete wizard.

## Per step validation

You can perform validation on each step separately as soon as that step is answered by your user. To do this, have your wizard implement the `Shomisha\LaravelConsoleWizard\Contracts\ValidatesWizardSteps` interface. This interface prescribes the `getRules(): array` method and requires your wizard to implement it. Under the hood, validation relies on Laravel's Validator, therefore the `getRules()` method should return an array keyed by the names of your steps that contain validation rules in the same way it would for Laravel validation. 

Please note that you are **not required** to provide validation rules for every step in your wizard. If you omit a rule for a certain step, that step will simply not get validated. That way you can control which step gets validated and which doesn't in addition to controlling the validation rules. 

Validation in this strategy is performed immediately after the user inputs the answer, and even before the [modifier method](https://github.com/shomisha/laravel-console-wizard/wiki/Modifier-methods) for that step, if there is one. This is by design as validation should be used to validate user input, and any developer directed manipulations should be performed upon valid input.
  
So what happens when the validation fails? You can implement validation handlers, methods that will be invoked once validation for a specific answer is invalid. These methods work in the same way as [modifier methods](https://github.com/shomisha/laravel-console-wizard/wiki/Modifier-methods), i.e. if you declare a validation handler it will be invoked, however if you don't declare one it simply won't be invoked. However, please keep in mind that as a safety precaution a validation exception will be thrown if validation fails and you do not have a validation handler declared, effectively terminating your command. 

To create a validation handler simply declare a method named in the following convention `onInvalid<YourStepNameInCamelCase>($answer, array $errors)` and within it handle the failed validation. The first parameter passed to this method is the answer provided by the user, and the second one is an array of Laravel standard errors which describe why the answer is invalid. Inside this method you could abort the wizard, output whatever you need to the user or simply let the wizard continue. There is currently no support for retaking the ongoing step, but this will be made available further down the road.

Here is an example of a wizard that performs per-step validation:

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Contracts\ValidatesWizardSteps;
use Shomisha\LaravelConsoleWizard\Steps\TextStep;


class WizardTest extends Wizard implements ValidatesWizardSteps
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'name' => new TextStep('What is your name?'),
            'country' => new TextStep('Where do you come from?'),
            'age' => new TextStep('How old are you?'),
        ];
    }

    public function getRules(): array
    {
        return [
            'country' => 'string|in:serbia,england,croatia,japan',
            'age' => ['integer', 'min:18', 'max:85'],
        ];
    }

    public function onInvalidCountry($answer, array $errors)
    {
        $this->error($errors[0]);
    }

    public function onInvalidAge($answer, array $errors)
    {
        $this->abort('This is unacceptable.');
    }

    function completed()
    {
        dd($this->answers->all());
    }
}
```

And here is the output it produces:

```bash
shomisha:laravel-console-wizard shomisha$ php artisan wizard:test

 What is your name?:
 > Misa

 Where do you come from?:
 > Dallas

The selected country is invalid.

 How old are you?:
 > 15

"This is unacceptable."
shomisha:laravel-console-wizard shomisha$ 
```

Take a look at the order of the output produced. Notice how the `The selected country is invalid.` message is displayed right after the `Where do you come from?` step? This illustrates that the answers from that step are validated right after it has been completed, and the validation handler is invoked right there when the validation fails. 

Because the `onInvalidCountry()` handler does not terminate the wizard in any manner, it simply continues and initiates the next step, asking the user for their age. Since the answer to that step is invalid too, the string `That is unacceptable.` is printed out, and because the `abort()` method is used the wizard is terminated, which is why it didn't  get to the `completed()` method and dump all of the answers.

Finally, please direct your attention to the fact that the `getRules()` method returns no rules for the `name` step. This is perfectly legitimate and will simply result in that step not being validated.

## Validating the complete wizard

The other strategy is validating the complete wizard after all of the steps have been taken. With this approach, all of the steps are validated at the same time, and after all of them have been taken. Unlike the other strategy, the complete wizard flow including [modifier method](https://github.com/shomisha/laravel-console-wizard/wiki/Modifier-methods) is performed prior to validation here. 

To perform validation in this manner have your wizard implement the `Shomisha\LaravelConsoleWizard\Contracts\ValidatesWizard` interface. This interface prescribes two methods: `getRules(): array` and `onWizardInvalid(array $errors)`. The first method serves the same purpose as does the `getRules()` in `ValidatesWizardSteps`, while the `onWizardInvalid()` method is the one that gets invoked should there be a validation error, and the argument it receives is an array of all of the errors keyed by step names. At this point the wizard flow is complete and steps cannot be retaken afterwards.

Here is an example of a wizard that performs wizard-based validation:

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Contracts\ValidatesWizard;
use Shomisha\LaravelConsoleWizard\Steps\TextStep;


class WizardTest extends Wizard implements ValidatesWizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'name' => new TextStep('What is your name?'),
            'country' => new TextStep('Where do you come from?'),
            'age' => new TextStep('How old are you?'),
        ];
    }

    public function onWizardInvalid(array $errors)
    {
        dd($errors);
    }

    public function getRules(): array
    {
        return [
            'country' => 'string|in:serbia,england,croatia,japan',
            'age' => ['integer', 'min:18', 'max:85'],
        ];
    }

    function completed()
    {
        dd($this->answers->all());
    }
}
```

And here is the output it produces:

```bash
shomisha:laravel-console-wizard shomisha$ php artisan wizard:test

 What is your name?:
 > Misa

 Where do you come from?:
 > Jamaica

 How old are you?:
 > 13

array:2 [
  "country" => array:1 [
    0 => "The selected country is invalid."
  ]
  "age" => array:1 [
    0 => "The age must be at least 18."
  ]
]
shomisha:laravel-console-wizard shomisha$ 
```

Pay attention to how the errors are dumped after all of the steps were taken. This is due to the validation being performed after all of the steps were taken and the `onWizardInvalid()` method getting invoked after validation has determined the data is invalid. In the same way, the wizard answers were not dumped becuase `onWizardInvalid()` was executed before `completed()` and its `dd()` statement terminated the wizard.