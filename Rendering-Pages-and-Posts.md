dssg template rendering uses the [Django Template System](https://docs.djangoproject.com/en/1.7/topics/templates/). Because of this, all Django template tags and filters are available to the user when writing templates.

Posts are rendered with the post templates that exist in each category directory. By default, every post in a category is rendered with every file that matches the name `post.*` (this is performed by [fnmatch](https://docs.python.org/2/library/fnmatch.html)).

Each template is rendered with a context and dropped into the output directory. All contexts include certain global context variables:

- `URL_PREFIX` which represents the `URL_PREFIX` configuration variable.
- `categories` which represents all `Category` objects.

Category pages are also rendered with the variable `c` which represents the `Category` object. Posts are also rendered with the variable `c` representing the `Category` object, and `p` representing the `Post` object.

Additional context variables can be used in rendering with the `GLOBAL_CONTEXT_VARS` configuration variable.