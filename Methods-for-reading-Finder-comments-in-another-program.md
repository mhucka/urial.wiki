Here are some methods for reading the Finder comment field on a file in macOS:

* The Finder, using the Get Info command on a file.
* My program [Urial](https://github.com/mhucka/urial) has an option to print the entire Finder comment, or alternatively, only the URIs found in the comment. To do that, use the `--print` option with a value of `comment` or `uri`.
* [osxmetadata](https://github.com/RhetTbull/osxmetadata) is a command-line program written in Python that lets get and set values of various macOS metadata fields. To print the Finder comment of a file, you can do a command such as the following:
    ```
    osxmetadata -g findercomment /path/to/a/file
    ```
* `/usr/bin/xattr` can print the value when given the `-lp` flags. For example:

    ```
    /usr/bin/xattr -lp /path/to/a/file
    ```
    However, the output format of that command is not very convenient. Per a [user's comment on a Stack Overflow question](https://apple.stackexchange.com/questions/110239/where-is-the-where-from-meta-data-stored-when-downloaded-via-chrome#comment201107_110242), you can also combine the `-p` option of `xattr` with a pipe to other commands to extract the Finder comment in different form:

    ```
    /usr/bin/xattr -p /path/to/a/file | xxd -r -p | plutil -convert xml1 -o - -
    ```
