In the folder ~/.config/rabbitvcs, edit settings.conf.

In the section [HideItem], add the line hg = True.

### example

```
[general]
    enable_attributes = True
    enable_emblems = True
    enable_recursive = True
    enable_highlighting = True
    enable_colorize = True
    show_debug = False
    datetime_format = ""
    default_commit_message = ""
[external]
    diff_tool = /usr/bin/meld
    diff_tool_swap = False
    merge_tool = ""
[cache]
    number_repositories = 30
    number_messages = 30
[logging]
    type = Both
    level = Error
[HideItem]
    svn = True
    hg = True
    git = False


```