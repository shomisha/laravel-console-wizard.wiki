# Available Wizard steps

The package comes with several predefined `Step` types for prompting users for input. Most of the steps rely on Laravel's input/output methods, but some add extra functionality. All of the steps are listed and explained below.

### TextStep

The `TextStep` is the most basic step type and it is a basic question that expects any text input as the answer. To have your Wizard ask a text question you need to create an instance of the `TextQuestion`, pass it the text of your question and return it from your Wizards `getSteps()` method.

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Steps\TextStep;

class WizardTest extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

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
}
```

The wizard above would produce the following output

```bash
shomisha:laravel-console-wizard shomisha$ php artisan wizard:test

 Your first name:
 > Misa

 Your last name:
 > Kovic
```

The answer returned from `TextQuestion` is just the string provided from the user. In the example above, `$this->answers->get('first-name');` would return `Misa` and `$this->answers->get('last-name');` would return `Kovic`

### MultipleAnswerTextStep

The `MultipleAnswerTextStep` is rather similar to the `TextStep` apart from the difference that it excepts multiple answers instead of a single one, and returns an array of strings instead of a single string.

Furthermore, in addition to accepting the text of the question when instantiating, `MultipleAnswerTextStep` accepts additional options as an array. The options you can provide are `end_keyword` which is a string and `retain_end_keyword` which is a boolean. The `end_keyword` is a keyword which when input by the user will stop asking the user for input, and when `retain_end_keyword` is passed in as true it will return the end keyword as part of the answers. Since both of these parameters are optional, the default end keyword is `Done` and the default for retaining it in the answers is false, meaning the end keyword will not be returned as part of the results.

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Steps\MultipleAnswerTextStep;

class WizardTest extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'favourite-songs' => new MultipleAnswerTextStep('What are your favourite songs?'),
            'favourite-movies'  => new MultipleAnswerTextStep("\nWhat are your favourite movies?", [
                'end_keyword' => 'No more',
                'retain_end_keyword' => true,
            ]),
        ];
    }

    function completed()
    {
        $songs = $this->answers->get('favourite-songs');
        $movies = $this->answers->get('favourite-movies');
    }
}
```

The above Wizard would produce the following output

```bash
shomisha:laravel-console-wizard shomisha$ php artisan wizard:test
What are your favourite songs?
Ben Howard - End of The Affair
Milo Greene - Heartless
Done

What are your favourite movies?
The Prestige
About Time
No more
```
The answers returned from `MultipleAnswerTextStep` are arrays of strings. In the example above, `$this->answers->get('favourite-songs');` would return the following array `['Ben Howard - End of The Affair', 'Milo Greene - Heartles']`, whereas `$this->answers->get('favourite-movies');` would return `['The Prestige', 'About Time', 'No more']`. The reason the string `No more` is present in the results of the `favourite-movies` step is that the `retain_end_keyword` was passed in as `true`, thus keeping the end keyword as part of the answers.

Please keep in mind that the end keyword is case insensitive. Inputting `Done` or `done` would both stop prompting the user for answers if the end keyword is either `Done` or `done`.

### Choice step

The `ChoiceStep` presents the user with multiple choices and allows them to select one. To instantiate a `ChoiceStep` you are required to pass in two arguments, the string to be used as the question as the first argument, and an array of choices as the second argument.

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Steps\ChoiceStep;

class WizardTest extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'favourite-language' => new ChoiceStep("What's your favourite programming language?", [
                'PHP',
                'JavaScript',
                'Java',
                'Python',
                'C#'
            ]),
            'favourite-php-framework'  => new ChoiceStep("What's your favourite PHP framework?", [
                'Laravel',
                'Symfony',
                'CodeIgniter',
                'CakePHP',
                'Yii'
            ]),
        ];
    }

    function completed()
    {
        $language = $this->answers->get('favourite-language');
        $framework = $this->answers->get('favourite-php-framework');
    }
}
```
The example above produces the following output

```bash
shomisha:laravel-console-wizard shomisha$ php artisan wizard:test

 What's your favourite programming language?:
  [0] PHP
  [1] JavaScript
  [2] Java
  [3] Python
  [4] C#
 > 0

 What's your favourite PHP framework?:
  [0] Laravel
  [1] Symfony
  [2] CodeIgniter
  [3] CakePHP
  [4] Yii
 > 0
```

The answers returned from the `ChoiceStep` are simply the strings selected by the user. In the example above, `$this->answers->get('favourite-language');` would be `PHP` while `$this->answers->get('favourite-php-framework');` would return `Laravel`.

### MultipleChoiceStep

The `MultipleChoiceStep` is similar to the `ChoiceStep` except it will keep asking the user for a selection until instructed to stop. Much like the `MultipleAnswerTextStep` it accepts an array that can contain the `end_keyword` and `retain_end_keyword` parameters and modify the steps behaviour in the same way it does with the `MultipleAnswerTextStep`.

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Steps\MultipleChoiceStep;

class WizardTest extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'daily-foods' => new MultipleChoiceStep("What did you eat today?", [
                'Bread',
                'Butter',
                'Meat',
                'Cheese',
                'Vegetables',
            ]),
            'daily-beverages'  => new MultipleChoiceStep("What did you drink today?", [
                'Water',
                'Milk',
                'Juice',
                'Soda',
                'Beer',
                'Wine',
            ], [
                'end_keyword' => "That's all",
                'retain_end_keyword' => true,
            ]),
        ];
    }

    function completed()
    {
        $foods = $this->answers->get('daily-foods');
        $beverages = $this->answers->get('daily-beverages');
    }
}
```

The example above produces the following output

```bash
shomisha:laravel-console-wizard shomisha$ php artisan wizard:test

 What did you eat today?:
  [0] Bread
  [1] Butter
  [2] Meat
  [3] Cheese
  [4] Vegetables
  [5] Done
 > 0

 What did you eat today?:
  [0] Bread
  [1] Butter
  [2] Meat
  [3] Cheese
  [4] Vegetables
  [5] Done
 > 2

 What did you eat today?:
  [0] Bread
  [1] Butter
  [2] Meat
  [3] Cheese
  [4] Vegetables
  [5] Done
 > 0

 What did you eat today?:
  [0] Bread
  [1] Butter
  [2] Meat
  [3] Cheese
  [4] Vegetables
  [5] Done
 > 3

 What did you eat today?:
  [0] Bread
  [1] Butter
  [2] Meat
  [3] Cheese
  [4] Vegetables
  [5] Done
 > 5

 What did you drink today?:
  [0] Water
  [1] Milk
  [2] Juice
  [3] Soda
  [4] Beer
  [5] Wine
  [6] That's all
 > 0

 What did you drink today?:
  [0] Water
  [1] Milk
  [2] Juice
  [3] Soda
  [4] Beer
  [5] Wine
  [6] That's all
 > 0

 What did you drink today?:
  [0] Water
  [1] Milk
  [2] Juice
  [3] Soda
  [4] Beer
  [5] Wine
  [6] That's all
 > 2

 What did you drink today?:
  [0] Water
  [1] Milk
  [2] Juice
  [3] Soda
  [4] Beer
  [5] Wine
  [6] That's all
 > 3

 What did you drink today?:
  [0] Water
  [1] Milk
  [2] Juice
  [3] Soda
  [4] Beer
  [5] Wine
  [6] That's all
 > 3

 What did you drink today?:
  [0] Water
  [1] Milk
  [2] Juice
  [3] Soda
  [4] Beer
  [5] Wine
  [6] That's all
 > 3

 What did you drink today?:
  [0] Water
  [1] Milk
  [2] Juice
  [3] Soda
  [4] Beer
  [5] Wine
  [6] That's all
 > 6
```

`MultipleChoiceStep` returns an array containing the strings the user selected, in the order they were selected. Namely, in the example above `$this->answers->get('daily-foods');` would return `['Bread', 'Meat', 'Bread', 'Cheese']`, whereas `$this->answers->get('daily-beverages');` would return `['Water', 'Water', 'Juice', 'Soda', 'Soda', 'Soda', 'That\'s all']`. As with the `MultipleAnswerTextQuestion`, the reason `That's all` is present in the answers is that the `retain_end_keyword` option was set to true.

Please keep in mind that the user is allowed to select any choice any number of times they like. In this version it is impossible to constrain the number of choices a user can make using the `MultipleChoiceStep`, but this is planned for a near-future release. If you want to allow a user to select more options, but constrain them to selecting each option no more than once, please take a look at the `UniqueMultipleChoiceStep` below.

### UniqueMultipleChoiceStep

The `UniqueMultipleChoiceStep` is identical to the `MultipleChoiceStep` with the slight difference of not allowing users to select a single choice more than once. It excepts the same arguments when instantiating, the text of the question asked, the choices for the user, and an array with the `end_keyword` and `retain_keyword` options.

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Steps\UniqueMultipleChoiceStep;

class WizardTest extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'countries-visited' => new UniqueMultipleChoiceStep("Which countries did you visit?", [
                'Serbia',
                'UK',
                'Hungary',
                'Austria',
                'Canada',
                'France'
            ]),
            'cities-visited'  => new UniqueMultipleChoiceStep("Which cities did you visit?", [
                'Belgrade',
                'Nis',
                'London',
                'Manchester',
                'Budapest',
                'Szeged',
                'Vienna',
                'Salzburg',
                'Ottawa',
                'Toronto',
                'Paris',
                'Bordeaux',
            ], [
                'end_keyword' => "That's all",
                'retain_end_keyword' => true,
            ]),
        ];
    }

    function completed()
    {
        $countries = $this->answers->get('countries-visited');
        $cities = $this->answers->get('cities-visited');
    }
}
```

The example above would produce the following output

```bash
shomisha:laravel-console-wizard shomisha$ php artisan wizard:test

 Which countries did you visit?:
  [0] Serbia
  [1] UK
  [2] Hungary
  [3] Austria
  [4] Canada
  [5] France
  [6] Done
 > 0

 Which countries did you visit?:
  [1] UK
  [2] Hungary
  [3] Austria
  [4] Canada
  [5] France
  [6] Done
 > 1

 Which countries did you visit?:
  [2] Hungary
  [3] Austria
  [4] Canada
  [5] France
  [6] Done
 > 3

 Which countries did you visit?:
  [2] Hungary
  [4] Canada
  [5] France
  [6] Done
 > 6

 Which cities did you visit?:
  [0 ] Belgrade
  [1 ] Nis
  [2 ] London
  [3 ] Manchester
  [4 ] Budapest
  [5 ] Szeged
  [6 ] Vienna
  [7 ] Salzburg
  [8 ] Ottawa
  [9 ] Toronto
  [10] Paris
  [11] Bordeaux
  [12] That's all
 > 0

 Which cities did you visit?:
  [1 ] Nis
  [2 ] London
  [3 ] Manchester
  [4 ] Budapest
  [5 ] Szeged
  [6 ] Vienna
  [7 ] Salzburg
  [8 ] Ottawa
  [9 ] Toronto
  [10] Paris
  [11] Bordeaux
  [12] That's all
 > 1

 Which cities did you visit?:
  [2 ] London
  [3 ] Manchester
  [4 ] Budapest
  [5 ] Szeged
  [6 ] Vienna
  [7 ] Salzburg
  [8 ] Ottawa
  [9 ] Toronto
  [10] Paris
  [11] Bordeaux
  [12] That's all
 > 2

 Which cities did you visit?:
  [3 ] Manchester
  [4 ] Budapest
  [5 ] Szeged
  [6 ] Vienna
  [7 ] Salzburg
  [8 ] Ottawa
  [9 ] Toronto
  [10] Paris
  [11] Bordeaux
  [12] That's all
 > 6

 Which cities did you visit?:
  [3 ] Manchester
  [4 ] Budapest
  [5 ] Szeged
  [7 ] Salzburg
  [8 ] Ottawa
  [9 ] Toronto
  [10] Paris
  [11] Bordeaux
  [12] That's all
 > 10

 Which cities did you visit?:
  [3 ] Manchester
  [4 ] Budapest
  [5 ] Szeged
  [7 ] Salzburg
  [8 ] Ottawa
  [9 ] Toronto
  [11] Bordeaux
  [12] That's all
 > 12
```

The `UniqueMultipleChoiceStep` returns an array of strings selected as its answers. In the example above, `$this->answers->get('countries-visited');` would return this array `['Serbia', 'UK', 'Austria']` and `$this->answers->get('cities-visited');` would return `['Belgrade', 'Nis', 'London', 'Vienna', 'Paris', 'That\'s all']`. Again, the end keyword is present in the cities answer because the `retain_end_keyword` option was set to true when instantiating that step.

Notice how with each selection made that choice is no longer available in the next iteration. By removing a choice as soon as the user selects is the Wizard ensures that no choice is selected more than once.

### ConfirmStep

The `ConfirmStep` is a simple confirmation prompt. Instantiating it requires merely passing in the string for the user to be asked.

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Steps\ConfirmStep;

class WizardTest extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'is-developer' => new ConfirmStep("Are you a developer?"),
            'is-backend-developer'  => new ConfirmStep("Are you a backend developer?"),
        ];
    }

    function completed()
    {
        $isDeveloper = $this->answers->get('is-developer');
        $isBackendDeveloper = $this->answers->get('is-backend-developer');
    }
}
```

The example above would produce the following output

```bash
shomisha:laravel-console-wizard shomisha$ php artisan wizard:test

 Are you a developer? (yes/no) [no]:
 > yes

 Are you a backend developer? (yes/no) [no]:
 > yes
```

As answers, the `ConfirmStep` returns booleans. `$this->answers->get('is-developer');` would return `true`, as would `$this->answers->get('is-backend-developer');`. If the users inputs anything other than `yes` when prompted `false` would be returned.

### Subwizards

In addition to providing steps, it is also possible to return instances of other wizards as steps. Doing this would result in the user being asked all of the questions in the base wizard, as well as being asked all of the questions of the subwizard. The order of the questions would be as defined in your `getSteps()` implementation, where all the questions of a subwizard would be asked after the last question provided prior to the subwizard and before the first question provided after the subwizard.

In order to use a subwizard within a parent wizard you must instantiate the subwizard and pass it to the parent wizard's `subWizard()` method, and return that with the array returned from your `getSteps()` method. It is mandatory that the subwizard be passed through the `subWizard()`, if it is returned as a step without this it would break the complete parent wizard.

As parent wizards, it is mandatory that subwizards also have their `$signature` properties defined. This is a limitation imposed by Laravel's command structure, which in turn relies on Symfony's command structure and is required in order to keep your wizards operational.

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Steps\ConfirmStep;
use Shomisha\LaravelConsoleWizard\Steps\TextStep;

class SubWizard extends Wizard
{
    /**
     * We have to initialize and define a signature 
     * even if we never intend to invoke the subwizard on its own.
     */
    protected $signature = 'wizard:controller-methods';
    
    function getSteps(): array
    {
        return [
            'methods' => new MultipleAnswerTextStep('What methods do you want in your controller?'),
        ];
    }

    function completed() {}
}

class ParentWizard extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'controller-name' => new TextStep("The name of your controller"),
            'is-api'          => new ConfirmStep("Is it an API controller?"),
            'methods'         => $this->subWizard(new SubWizard()),
            'register-routes' => new ConfirmStep('Do you want to register routes for this controller?'),
        ];
    }

    function completed()
    {
        dd($this->answers->all());
    }
}
```

The above example would produce the following output

```bash
shomisha:laravel-console-wizard shomisha$ php artisan wizard:test

 The name of your controller:
 > TestController

 Is it an API controller? (yes/no) [no]:
 > no

What methods do you want in your controller?
create
store
index
show
edit
update
delete
done

 Do you want to register routes for this controller? (yes/no) [no]:
 > yes

array:4 [
  "controller-name" => "TestController"
  "is-api" => false
  "methods" => array:1 [
    "controller-methods" => array:7 [
      0 => "create"
      1 => "store"
      2 => "index"
      3 => "show"
      4 => "edit"
      5 => "update"
      6 => "delete"
    ]
  ]
  "register-routes" => true
]
```

The input provided to the subwizard will be available in the parent wizard's `$answers` storage under the key the subwizard is registered with in the form of an associative array. You can see a dump of the results from the example wizard in the output above. 

It is important to keep in mind that the subwizards `completed()` method will not get invoked. The subwizard will only be used for obtaining input and passing it through to the parent wizard. This way you can use a wizard as a standalone entity with performing all of its logic in the `completed()` method, and still use the same wizard as a  subwizard and not have to worry that its logic will break anything. However, the wizards modifier methods will get invoked as part of the input obtaining process. To learn more about these methods please read our [Modifier methods wiki page](https://github.com/shomisha/laravel-console-wizard/wiki/Modifier-methods).

## Repeating steps

It is possible to repeat a specific step until a certain condition is met. This can be done by using the `Wizard::repeat()` method. It is possible to repeat a step until it returns a specified value, a specified number of times or until a custom condition you have specified is satisfied. 

Here is an example of how to repeat a Wizard step:

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Steps\TextStep;

class WizardTest extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'controller-name' => new TextStep('Enter the name of your controller'),
            'controller-methods' => $this->repeat(
                new TextStep('Enter a method for your controller, enter enough to stop')
            )->untilAnswerIs('enough'),
        ];
    }

    function completed()
    {
        dd($this->answers->all());
    }
}
```

This is the output produced by the above example:

```bash
shomisha:laravel-console-wizard shomisha$ php artisan wizard:test

 Enter the name of your controller:
 > TestController

 Enter a method for your controller, enter enough to stop:
 > create

 Enter a method for your controller, enter enough to stop:
 > store

 Enter a method for your controller, enter enough to stop:
 > index

 Enter a method for your controller, enter enough to stop:
 > show

 Enter a method for your controller, enter enough to stop:
 > enough

array:2 [
  "controller-name" => "TestController"
  "controller-methods" => array:5 [
    0 => "create"
    1 => "store"
    2 => "index"
    3 => "show"
    4 => "enough"
  ]
]
```

The example above repeats the step until its result is `enough`. This is achieved by utilizing the `Wizard::repeat()` method and then chaining it with the `untilAnswerIs()` method. All of the repetition types are achieved by calling the wizard's `repeat()` method and then chaining it with a method to control the number of repetitions. The chained methods are explained below.

### `untilAnswerIs()`

The `untilAnswerIs($answer)` will loop the step it is called upon until that step returns the value provided to the method as its answer. When dealing with this method it is important to keep in mind that the answer that ends the loop will be retained in the answers, and returned as part of the answer array. There is currently no way to remove it from the answers array using configuration, but this effect can be achieved using [modifier methods](https://github.com/shomisha/laravel-console-wizard/wiki/Modifier-methods).

An example of this type of repetition is provided in the introduction for repeating methods, just above this subheading.

### `times()`

The `times(int $times)` repetition method will loop the step it is called upon the number of times specified as the first argument to the method call. This is the simplest method and one to be used when you need an exact number of repetitions.

Here is an example of a Wizard that utilizes the `times()` repetition method:

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Steps\TextStep;

class WizardTest extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'favourite-songs' => $this->repeat(
                new TextStep("Name 3 of your favourite songs")
            )->times(3),
            'favourite-movies' => $this->repeat(
                new TextStep('Name 2 of your favourite movies')
            )->times(2),
        ];
    }

    function completed()
    {
        dd($this->answers->all());
    }
}
```

And here is the output it produces

```bash
shomisha:laravel-console-wizard shomisha$ php artisan wizard:test

 Name 3 of your favourite songs:
 > Ben Howard - End of The Affair

 Name 3 of your favourite songs:
 > Milo Greene - Heartless

 Name 3 of your favourite songs:
 > Dram - Nije sve kao sto izgleda

 Name 2 of your favourite movies:
 > The Prestige

 Name 2 of your favourite movies:
 > Predestination

array:2 [
  "favourite-songs" => array:3 [
    0 => "Ben Howard - End of The Affair"
    1 => "Milo Greene - Heartless"
    2 => "Dram - Nije sve kao sto izgleda"
  ]
  "favourite-movies" => array:2 [
    0 => "The Prestige"
    1 => "Predestination"
  ]
]
```

### `until()`

The `until(callable $callback)` method allows you to loop a step until a condition of your own making is satisfied. The first parameter you provide to the `until()` method must be a callback which will return either true or false. If the callback returns true, the loop will continue, and returning false will terminate the looping of the step.

The callback you provide to the `until()` method should receive a single argument. This argument represents the answer provided by the step being looped in the current iteration of the loop. It is important to keep in mind here that in the first iteration, before any steps have been executed, the callback will also be checked and it will receive `null` as the value of the answer.

Here is an example of a Wizard that utilizes the `until()` repetition method:

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Steps\TextStep;

class WizardTest extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'evens' => $this->repeat(
               new TextStep('Enter an equation that returns an even number')
            )->until(function ($answer) {
                if ($answer === null) {
                    return true;
                }

                return ! (bool) (eval("return {$answer};") % 2);
            }),
            'odds' => $this->repeat(
                new TextStep('Enter an equation that returns an odd number')
            )->until(function ($answer) {
                if ($answer === null) {
                    return true;
                }

                return (bool) (eval("return {$answer};") % 2);
            }),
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

 Enter an equation that returns an even number:
 > 2

 Enter an equation that returns an even number:
 > 2 + 4

 Enter an equation that returns an even number:
 > 12 / 2

 Enter an equation that returns an even number:
 > 3

 Enter an equation that returns an odd number:
 > 25

 Enter an equation that returns an odd number:
 > 25 / 5

 Enter an equation that returns an odd number:
 > 21 / 3

 Enter an equation that returns an odd number:
 > 3 * 9

 Enter an equation that returns an odd number:
 > 2

array:2 [
  "evens" => array:4 [
    0 => "2"
    1 => "2 + 4"
    2 => "12 / 2"
    3 => "3"
  ]
  "odds" => array:5 [
    0 => "25"
    1 => "25 / 5"
    2 => "21 / 3"
    3 => "3 * 9"
    4 => "2"
  ]
]
```

Notice how the first step's loop was ended as soon as 3 was provided as the answer, since the callback did not return true with 3 as its argument. The same rule applies to the looping of the second step, where it ended as soon as it received 2 as an answer and passed it to its callback. As mentioned before, the answer that terminates the loop will be included in the overall answers returned from the loop.

### Looping subwizards

Looping subwizards is possible, of course, however it introduces some implications. As mentioned before, a looped step is treated as a single step, and any [modifier methods](https://github.com/shomisha/laravel-console-wizard/wiki/Modifier-methods) that the parent wizard has for that step will be executed before starting the loop and after ending it, they will not be executed between iterations of a single loop. However, this applies to the modifier methods of the parent wizard. If you are repeating a subwizard, the complete subwizard will be executed on each iteration, which in turn means that the modifier methods that belong to the subwizard will be executed on each iteration as well.

Here is an example of looping a subwizard:

```php
<?php

namespace App\Console\Commands;

use Shomisha\LaravelConsoleWizard\Command\Wizard;
use Shomisha\LaravelConsoleWizard\Contracts\Step;
use Shomisha\LaravelConsoleWizard\Steps\TextStep;

class SubWizard extends Wizard
{
    function getSteps(): array
    {
        return [
            'name'   => new TextStep('Name of the song'),
            'artist' => new TextStep('Name of the artist'),
        ];
    }

    public function takingName(Step $step)
    {
        $this->line("Tell us about your favourite song");
    }

    function completed()
    {}
}

class WizardTest extends Wizard
{
    protected $signature = 'wizard:test';

    protected $description = 'Wizard description';

    function getSteps(): array
    {
        return [
            'songs' => $this->repeat(
                $this->subWizard(new Subwizard())
            )->times(3),
        ];
    }

    public function takingSongs(Step $step)
    {
        $this->line("Enter 3 of your favourite songs:");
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
Enter 3 of your favourite songs:
Tell us about your favourite song

 Name of the song:
 > End of The Affair

 Name of the artist:
 > Ben Howard

Tell us about your favourite song

 Name of the song:
 > Comin' Home

 Name of the artist:
 > City and Color

Tell us about your favourite song

 Name of the song:
 > Time After Time

 Name of the artist:
 > Tuck and Patti

array:1 [
  "songs" => array:3 [
    0 => array:2 [
      "name" => "End of The Affair"
      "artist" => "Ben Howard"
    ]
    1 => array:2 [
      "name" => "Comin' Home"
      "artist" => "City and Color"
    ]
    2 => array:2 [
      "name" => "Time After Time"
      "artist" => "Tuck and Patti"
    ]
  ]
]
```

Take note of how the `Enter 3 of your favourite songs:` line is displayed once, while the `Tell us about your favourite song` is displayed three times. This is because the first line is outputted through a modifier method of the parent wizard, and because all three iterations of the subwizard are treated as a single step its modifier method will get executed only once. The second line is outputted through a modifier of the subwizard, and because everytime it gets executed, the complete subwizard will run, its modifier methods will run on each iteration of the loop, thus outputting the line three times in this example.