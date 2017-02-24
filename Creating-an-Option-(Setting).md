### Creating Options/Settings
* Define a folder with a unique name in `options/modules`.
* Create 3 files: `template.html`, `template.js` and `template.scss`
* Run `gulp`

#### `template.html`
* Create a `<section></section>` tag.
    * Assign it an `id`, preferably the name of your module.
    * Assign it a `class="option"`. This is to assign styles from `options.css`
    * Ideally there should be a wrapper within your `<section>` tag within which there should be a `label` and an `input`.
* Create the rest of your mark up as per your requirements.

* __There should absolutely be an `<input>` tag with `class="saveValue"` and a `data-property`.__
    ```html
        <input class="saveValue" data-property="">
    ```
    * The value in this `input` tag is going to be saved in the settings when the user clicks the Save Button.
    * The `data-property` attribute is the name you would like to assign the property in the settings object. This will help retrieve the setting in various other places.

* There can be any other markup that helps you get the value for the `input` tag.

#### `template.js`
* Scope your script in an IIFE.
* Suggestion:
    * Your IIFE could have objects for each sub-option containing their init() and restore() functions.
    * The restore function should be returned to the global scope so that it is accessible to the modules restore function.
    * Ex: Module name: `ColorSelector`.
    ```javascript
        var ColorSelectorModule =
        (function ($) {
            ... ...
            var subOption1 = {
                init: function () {
                    ...
                },
                
                restore: function (settings) {
                    subOption1.init();
                    ...
                }
            }

            return {
                restoreSubOption1: subOPtion1.restore
            }
        })(window.jQuery);
    ```
    * The `init()` function would ideally have event binders to elements in your markup. Any action on these elements will ultimately lead you to come up for a value in the `input` tag.

* __There should absolutely be a function with the name `yourModuleName_restoreSettings (settings) { ... }`.__
    * Ex: Module name: `ColorSelector`.
    * Restore function:
    ```javascript
        function ColorSelector_restoreSettings (settings) { 
            ...
            ColorSelectorModule.restoreSubOption1(settings);
        }
    ```
    * This function gets the settings from chrome in its argument; You can get the value necessary for your markup and setup your markup when the page is loading.

* There may be any other function that may assist you in handling your markup.
* It's a good idea to preface your functions with the name of your module to avoid clashes with other modules.

#### `template.scss`
* Type your css in this file.
* Scope your css to your module.
    * Ex: If you want `a` tags in your module to be red.
    * Don't do:
    ```css
        a {
            color: red;
        }
    ```
    * Do:
    ```css
        #yourModule {
            a {
                color: red;
            }
        }
    ```
* This is a SASS file so you can use sass priciples like nesting, variables, extend/inheritence, etc.