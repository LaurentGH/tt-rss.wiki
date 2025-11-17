> [!NOTE]
> This only applies to built-in search, other search plugins may override this syntax.

A search query consists of one or several keywords.

A keyword starting with "-" is considered a negative match.

Several special keywords are available:
- `@{date}` - match by date described in [Section Title](#section_date)
- `star:{true, false}` - match starred or not starred articles 
- `unread:{true, false}` - match unread or read articles 
- `pub:{true, false}` - match published or unpublished articles
- `note:{true, false, sometext}` - match articles with a note, no note, or a note containing the specified text
- `label:{true, false, somelabel}` - match articles with a label, no label, or belonging to the specified label
- `tag:{true, false, sometag}` - match articles with a tag, no tag, or associated to the specified tag
- `title:sometext` - match articles with a title containing the specified text
- `author:sometext` - match articles with an author containing the specified text

When searching by keyword with spaces, use quotes like this: `"title:string with spaces"` or `tag:"multiple words"`.

If no special keywords are specified, search is done using PostgreSQL [Full Text Search](https://www.postgresql.org/docs/current/textsearch-intro.html) engine.

# General syntax


<a id="section_date"></a>
# Pub
. For example, `@yesterday` or `@2024-11-03`. Please note that due to incomplete implementation, special date keywords like yesterday might not match all articles if user timezone is different from tt-rss internal timezone. **⚠️ Look at this**

⚠️

