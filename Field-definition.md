This package uses a Fluent definition meaning that you can define multiple form and field settings in one line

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