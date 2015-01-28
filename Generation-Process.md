An overview of the process of a dssg static site generation. If an exception is encountered at any time, dssg will attempt to clean up and provide a useful message to fix the problem.

1.  User executes `dssg <source-dir>` from the command line.

1.  Several checks and setup steps are performed on the filesystem:
    -   If `OUTPUT_DIR` exists and is not empty, it is moved to `OUTPUT_BACKUP_DIR`.
    -   If `TEMP_DB` exists it is removed.
    -   `source-dir` is checked for the following:
        -   Default configuration variables are overridden by `config.py` if it exists.
        -   For each category in `CATEGORIES_DIR`:
            -   If there is a `POSTS_DIR`, there must be at least one template that matches `POST_TEMPLATES_MATCH`.
            -   All files in the category source directory must have unique names to prevent output files being overwritten.

1.  A sqlite database, `TEMP_DB`, is created with the Django `makemigrations` and `migrate` management commands.

1.  The db is populated with `Category` instances generated from directories in `CATEGORIES_DIR`.

1.  The db is populated with `Post` instances generated from posts in `POSTS_DIR`.

1.  An output directory, `OUTPUT_DIR`, is constructed.

1.  A Django application for the static site is set up

1.  Requests are faked to each possible url (pages, category pages, and posts), and the response html is recorded in a file in the output directory.

    -   Templates in `PAGES_DIR` are run through the Django Template System and placed in the top level of `OUTPUT_DIR`.

    -   A directory for each `Category` instance is created in the top level `OUTPUT_DIR`.

    -   Templates in each category source directory (excluding `CATEGORY_CONFIG_FILE`) are run through the Django Template System and placed in their category output directory.

    -   `Post` instances are rendered with each template matching `POST_TEMPLATES_MATCH` in the category source directory and placed in their category output directory.

1.  The sqlite database is destroyed.

1.  `STATIC_DIR` is copied into the top level of `OUTPUT_DIR`.