Category configurations files should exist in each category directory alongside the `posts/` directory and any category pages. A category configuration file is a JSON file with keys and values. To configure an option, just assign its key a value. For example, to configure the category contained in the `technology/` directory, you would create `technology/category-config.json` with the following content:

```JSON
{
    "verbose_name": "Technology",
    "slug": "tech",
    "description": "Posts and pages relating to the newest technology."
}
```

Below are all the keys that can be set in a category configuration JSON file. Each of these keys is available when rendering a `Category` object in a template. In the future, support may be added for adding as many keys as you want, making each key value pair available as an attribute of the category in templates.



#### `verbose_name`
Should be set to a human readable name of the category. Only purpose is to be available to the user when writing templates.



#### `slug`
Used in generating URLs for pages and posts in the category. By default, this is generated with Django's [slugify](https://docs.djangoproject.com/en/1.7/ref/utils/#django.utils.text.slugify) from the category directory name.



#### `description`
Should be set to a longer description of the category. Only purpose is to be available to the user when writing templates.



Extra items are stored in `Category.extras()`. As described in the [python markdown metadata documentation](https://pythonhosted.org/Markdown/extensions/meta_data.html), each value is stored as a list. If the value is only one line, it will be the first element of the list.
