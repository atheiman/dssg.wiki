Category configurations files should exist in each category directory alongside the `posts/` directory and any category pages. A category configuration file is a JSON file with keys and values. To configure an option, just assign its key a value. For example, to configure the category contained in the `technology/` directory, you would create `technology/category-config.json` with the following content:

```JSON
{
    "verbose_name": "Technology",
    "slug": "tech",
    "description": "Posts and pages relating to the newest technology."
}
```

Below are all the keys that can be set in a category configuration JSON file. Each of these keys is available when rendering a `Category` object in a template.


#### `verbose_name`
Should be set to a human readable name of the category. Only purpose is to be available to the user when writing templates.


#### `slug`
Used in generating URLs for pages and posts in the category. By default, this is generated with Django's [slugify](https://docs.djangoproject.com/en/1.7/ref/utils/#django.utils.text.slugify) from the category directory name.


#### `description`
Should be set to a longer description of the category. Only purpose is to be available to the user when writing templates.


### Extra Items
Extra items are stored in `Category.extras()`, which returns a dictionary object. Simply define more key value pairs in you category config JSON, and access them in a template with code like `{{ c.my_extra_key }}`. Note that all keys are converted to lowercase when they are parsed in from the category config JSON.
