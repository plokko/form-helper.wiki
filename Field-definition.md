This package uses a Fluent definition meaning that you can define multiple form and field settings in one line

## Field definition
You can define or edit a form field with the *field* method
```php
$form
    ->field('field-name1')
        //Definitions for field-name1 starts...
        ->required() //ex. sets field-name1 as required
        ->fill(User::first())//<--- This will be applied to the Form but will keep field-name1 selected
        ->min(2) //ex. sets field-name1 min attribute
        //...
    ->field('field-name2')
        //Definitions for field-name2 starts...
        ->required(false)
        //...
    ->field('field-name1')//This will return to the field-name1 definition
        ->max(100)
    ;
```
**NOTE:** Even if you're in the field definition you can also edit Form settings by calling Form methods like in the example before; only *field* method can change the scope to another field

## Form settings

### Setting form action and method
You can set form action and method with the *action* method; if action is not specified it defaults to POST
```php
$form->action('/your/destination/url','patch');
```

### Form data
If you're editing an existing object or you want to set default values to the fields you can fill the field values with the **fill** method:

```php
// Fill the form with model data
$form->fill(User::first());
// or anything iterable like an Array
$form->fill([
   'field-name' => 'field-value',
]);
```