> [!NOTE]
> This only applies to the built-in search. Search plugins may override this syntax.

A search query consists of one or several keywords.

A keyword can be a single word such as `ocean`, or successive words enclosed in quotes such as `"pacific ocean"`. These keywords are searched using PostgreSQL [Full Text Search](#pg_fulltext) engine. This engine supports [word stemming](#pg_stemming), and [logical operators](#pg_logic).

A keyword can also be one of the specific tt-rss keywords:
- `@{date}` - match by [date](#ttrss_date)
- `star:true`, `star:false` - match starred or not starred articles 
- `unread:true`, `unread:false` - match unread or read articles 
- `pub:true`, `pub:false` - match published or unpublished articles
- `note:true`, `note:false`, `note:sometext`, `note:"two words"` - match articles with a note, no note, or a note containing the specified text
- `label:true`, `label:false`, `label:somelabel`, `label:"two words"` - match articles with a label, no label, or belonging to the specified label
- `tag:true`, `tag:false`, `tag:sometag`, `tag:"two words"` - match articles with a tag, no tag, or associated to the specified tag
- `title:sometext`, `title:"two words"` - match articles with a title containing the specified text
- `author:sometext`, `author:"two words"` - match articles with an author containing the specified text

A keyword starting with "-" is considered a negative match. For example `-unwanted`, `-"unwanted words"`, `-title:unwanted` or `-tag:"unwanted words"`.

A logical AND operator is applied between keywords. For example `ocean "tree flower" note:true -title:"orange color"` searches for articles containing the word _ocean_ (with [stemming](#pg_stemming)) AND the sentence _"tree flower"_ (with [stemming](#pg_stemming)) AND a _note_ AND a title not containing the string _"orange color"_. This _AND_ must not be written, it is applied by default.

Other [logical operators](#pg_logic) are only supported around single word or successive words, because they are processed by PostgreSQL [Full Text Search](#pg_fulltext) engine. Specific tt-rss keywords do not support PostgreSQL logical operators.

<a id="pg_fulltext"></a>
# TODO

<a id="pg_stemming"></a>
# TODO

<a id="pg_logic"></a>
# TODO

<a id="ttrss_date"></a>
# TODO
For example, `@yesterday` or `@2024-11-03`. Please note that due to incomplete implementation, special date keywords like yesterday might not match all articles if user timezone is different from tt-rss internal timezone. **⚠️ Look at this**


# Quoting


⚠️

