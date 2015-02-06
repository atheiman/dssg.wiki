Each post source markdown file contained in a `posts/` directory should contain metadata at the top of the file. Parsing this metadata is handled by [Python Markdown's Meta-Data extension](https://pythonhosted.org/Markdown/extensions/meta_data.html). Setting metadata attributes is easy, simply assign each attribute a value with a colon. No need to worry about quoting strings or whether or not to capitalize attributes.

The content of the post should immediately follow the metadata attributes.

Here is an example post markdown source file with all possible metadata attributes set.

```Markdown
author: Austin Heiman
date: Jan 26 2015
title: Why the Pro Bowl is Dumb
slug: why-the-pro-bowl-is-dumb
published: true
preview: There are many reasons to support the argument that the Pro Bowl is the worst part of the NFL.

The Pro Bowl. A disgusting display of capitalistic greed put on by NFL executives. Lorem ipsum dolor sit amet,
ea cum periculis elaboraret, et duo suas omnium appareat, id vis aliquam dissentias persequeris. Viris laoreet
menandri id qui. Qui saperet fabellas argumentum ut...
```

Below are all the attributes that can be set in a post's markdown metadata. Each of these attributes is available when rendering a `Post` object in a template. In the future, support may be added for adding as many attributes as you want, making each key value pair available in the post template.


#### `author`
The name of the creator of the post. A default can be set in a configuration file.


#### `date`
The date the post was written. The format of the date should follow the example here by default. The format string can be overridden in a configuration file.


#### `title`
A human readable title for the post. Only purpose is to be available to the user when writing templates.


#### `slug`
File name to be used in URL. By default, this is generated using Django's [slugify](https://docs.djangoproject.com/en/1.7/ref/utils/#django.utils.text.slugify) on the name of the file combined with the post template file extension. So if `post.html` is used as the template for the category, the output directory will contain `my-category/post-filename.html`.


#### `preview`
A longer description of the post. Only purpose is to be available to the user when writing templates.


#### `published`
Used to store posts that should not be published yet. If posts are not published, they will be ignored in the parsing process, and therefore not be moved to the output directory. The values of this attribute should be `true`, `false`, `yes`, or `no`. A default can be set in a configuration file.
