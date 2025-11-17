> [!NOTE]
> This only applies to the built-in search. Search plugins may override this syntax.

A search query consists of one or several keywords.

A keyword can be a single word such as `ocean`, or successive words enclosed in quotes such as `"pacific ocean"`. These keywords are searched using PostgreSQL [Full Text Search](#pg_fulltext) engine. This engine supports [word stemming](#pg_stemming), and [logical operators](#pg_logic).

A keyword can also be one of the tt-rss keywords:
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



# General syntax

The search query can also contain full-text keywords. 
If no special keywords are specified, search is done using PostgreSQL [Full Text Search](#pg_fulltext) engine. This engine supports [word stemming](#pg_stemming), and [logical operators](#pg_logic). Search can be done on a single word such as `ocean` or successive words enclosed in quotes such as `"pacific ocean"`.
<a id="section_date"></a>
# Pub
. For example, `@yesterday` or `@2024-11-03`. Please note that due to incomplete implementation, special date keywords like yesterday might not match all articles if user timezone is different from tt-rss internal timezone. **⚠️ Look at this**

⚠️

