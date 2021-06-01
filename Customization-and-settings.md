You can customize all the aspects of FormHelper plugin by publishing and editing various components:

## Configuration
Publish configuration files with `php artisan vendor:publish --provider="Plokko\FormHelper\FormHelperServiceProvider" --tag=config`

This will publish the configuration file to `/config/form-helper.php` and should contain this options:
* **form-template** - view used to render the form, defaults to `'form-helper::vuetify.form'`
* **form-component** - form component name, defaults to 'form-helper' (for example if set to 'lorem-ipsum' the component will be `<x-lorem-ipsum>` )
* **components** - maps field type (as key) to Vue component (ex: `{text:'my-custom-input','textarea':'my-textarea'}` ) **Note**: the default field type if none are found is always 'text' and should be always defined.

## Vue component
Publish the Vue components with `php artisan vendor:publish --provider="Plokko\FormHelper\FormHelperServiceProvider" --tag=components`; you should now see all the Vue components in `/resource/js/components/vendor/plokko/form-helper/`.

## Blade views
Publish the Blade files with `php artisan vendor:publish --provider="Plokko\FormHelper\FormHelperServiceProvider" --tag=views`


## Translations
Publish the translation files with `php artisan vendor:publish --provider="Plokko\FormHelper\FormHelperServiceProvider" --tag=translations`
