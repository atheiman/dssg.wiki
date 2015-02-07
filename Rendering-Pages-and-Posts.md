dssg template rendering uses the [Django Template System](https://docs.djangoproject.com/en/1.7/topics/templates/). Because of this, all Django template tags and filters are available to the user when writing templates.

In short, dssg sets up a Django application for your static site, fakes requests to each possible url (pages, category pages, and posts), and records the response html in a file in the output directory.


### Templating and Context

Posts are rendered with the post templates that exist in each category directory. Every post in a category is rendered with every file that matches `POST_TEMPLATES_MATCH`, which defaults to `post.*`, in the category source directory (this is performed by [fnmatch](https://docs.python.org/2/library/fnmatch.html)).

Each template (page templates, category page templates, and post templates) is rendered with a context and dropped into the output directory. All contexts include certain global context variables:

- `URL_PREFIX` which represents the `URL_PREFIX` configuration variable.
- `categories` which represents all `Category` objects.

Category pages are also rendered with the variable `c` which represents the `Category` object. Posts are also rendered with the variable `c` representing the `Category` object, and `p` representing the `Post` object.

Additional context variables can be used in rendering with the `GLOBAL_CONTEXT` configuration variable.


### URLs

URLs to category pages and posts can be generated in templates using Django's `{% url %}` template tag. This will return the absolute url of a page, category page, or post with the URL Prefix prepended. There are two views that can be looked up using `{% url %}`:

-   Look up page and category page urls with the `page` view, which accepts one required and one optional argument:
    1.  `template` (required): the name of the template as a string.
    1.  `category_str` (optional): the name of the category directory or the category slug as a string. Defaults to `None`, for pages outside of categories.

    A few examples:
    -   `{% url 'page' 'index.html' %}` will return the URL of `source-dir/index.html`
    -   `{% url 'page' template='about.html' %}` will return the URL of `source-dir/about.html`
    -   `{% url 'page' 'index.html' 'technology' %}` will return the URL of `source-dir/technology/index.html`
    -   `{% url 'page' template='gadgets.html' category_str='tech' %}` will return the URL of `source-dir/technology/gadgets.html` (provided that the `technology` category slug is `'tech'`)

-   Look up post urls with the `post` view, which accepts two required arguments:
    1.  `category_str` (required): the name of the category directory or the category slug as a string.
    1.  `post_str` (required): a string to identify the post. This could be the name of the post markdown source file, the post title, or the post slug.

    A few examples:
    -   `{% url 'post' 'tech' 'google-nexus-6' %}` will return the URL of the `Post` instance created from `source-dir/technology/google-nexus-6.md` (provided that the `technology` category slug is `'tech'`)
    -   `{% url 'post' category_str='technology' post_str='Nvidia Shield' %}` will return the URL of `source-dir/technology/nvidia-shield.md` (provided that the `nvidia-shield.md` post markdown source title attribute is `Nvidia Shield`)

For both of the above URL resolutions, it would be best practice to look up categories by the name of their category source directory and posts by the name of their markdown source file.

In addition to looking up URLs with the `{% url %}` template tag, both `Category` and `Post` objects have a `url` attribute that returns the absolute url of the object with the `URL_PREFIX` prepended. So `{{ c.url }}` would return `/<category-slug>`. `{{ p.url }}` would `/<category-slug>/<post-slug>` with the post file extension applied (generated from `DEFAULT_POST_FILE_EXTENSION` or the only post template in the category).

