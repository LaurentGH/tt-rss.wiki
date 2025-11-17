> [!NOTE]
> This only applies to the built-in search. Search plugins may override this syntax.

A search query consists of one or several keywords.

A keyword can be a _text keyword_. A text keyword is a single word such as `ocean`, or successive words enclosed in quotes such as `"pacific ocean"`. These keywords are searched using PostgreSQL [Full Text Search](#full_text_search) engine. This engine supports [word stemming](#word_stemming), and [logical operators](#logical_operators).

A keyword can also be a _name-value keyword_. They are specific to tt-rss:
- `@{date}` - match by [date](#date_keyword)
- `star:true`, `star:false` - match starred or not starred articles 
- `unread:true`, `unread:false` - match unread or read articles 
- `pub:true`, `pub:false` - match published or unpublished articles
- `title:sometext`, `title:"two words"` - match articles with a title containing the specified text (sub-string match)
- `author:sometext`, `author:"two words"` - match articles with an author containing the specified text (sub-string match)
- `note:true`, `note:false`, `note:sometext`, `note:"two words"` - match articles with a note, no note, or a note containing the specified text (sub-string match)
- `label:true`, `label:false`, `label:somelabel`, `label:"two words"` - match articles with a label, no label, or belonging to the specified label (exact-string match)
- `tag:true`, `tag:false`, `tag:sometag`, `tag:"two words"` - match articles with a tag, no tag, or associated to the specified tag (exact-string match)

A keyword starting with "-" is considered a negative match. It can be applied on a _text keyword_ or a _name-value keyword_. For example `-unwanted`, `-"unwanted words"`, `-title:unwanted` or `-tag:"unwanted words"`.

A logical AND operator is applied between keywords. For example `ocean "tree flower" note:true -title:"orange color"` searches for articles containing the word _ocean_ (with [stemming](#word_stemming)) AND the sentence _"tree flower"_ (with [stemming](#word_stemming)) AND a note AND a title not containing the string _"orange color"_. This _AND_ must not be written, it is applied by default.

Other [logical operators](#pg_logic) are only supported around a _text keyword_ (single word or successive words), because they are processed by PostgreSQL [Full Text Search](#full_text_search) engine. A _name-value keyword_ does not support those PostgreSQL [logical operators](#logical_operators).

<a id="full_text_search"></a>
# PostgreSQL Full Text Search

Tiny Tiny RSS uses a PostgreSQL database, providing a [Full Text Search](https://www.postgresql.org/docs/current/textsearch-intro.html) engine.

It supports two main features:
- [Word stemming](#word_stemming)
- [Logical operators](#logical_operators)

<a id="word_stemming"></a>
## Word stemming

Word stemming is a process to find the stem (root) of a word. For example, in English the words _security_, _secure_ and _secured_ all share the same stem: _secur_. PostgreSQL names this stem a _lexeme_. A _lexeme_ is a normalized string so that different forms of the same word are made alike.

Here is a full example. A RSS feed provides an article containing the word _security_. If the user has configured the language of this feed as English, then this word _security_ is stored in the database as its lexeme _secur_. Later, the user opens the search form, selects the English language, and searches for _secured_. Tiny Tiny RSS sends _secured_ to PostgreSQL, which converts this query to the lexeme _secur_. As both lexemes are identical, the article containing _security_ matches the search query _secured_.

Word stemming is powerful, but has one drawback: both languages of the feed and of the search query have to be well configured. Indeed, the word stemming process depends on the language: French and English words are not stemmed in the same way, so comparing them may lead to unexpected results.

On the Tiny Tiny RSS interface, there is a special language named _Simple_. Word stemming in the _Simple_ language is equivalent to exact string matching. The power of word stemming is thus not applied, but it works well in usages with multiple languages.

The user can also manually set a prefix in the search query using the syntax `secu:*` which matches every word starting by `secu`.

<a id="logical_operators"></a>
## Logical operators

A _text keyword_ can be surrounded by logical operators provided by the PostgreSQL [Full Text Search](#full_text_search) engine.

⚠️ These logical operators cannot be applied on a _name-value keyword_.

PostgreSQL provides:
- `!` : logical NOT
- `&` : logical AND, which is the default operator between _text keywords_
- `|` : logical OR
- `(` and `)` : parentheses can be used to control nesting of operators. Without parentheses, `|` binds least tightly, then `&`, and `!` most tightly.

For example: `ocean & ( pacific | atlantic ) & ! sea )`
**TODO: Make this work**

⚠️ Due to current parser limitations, please surround operators by spaces, in order to have the words highlighted. 
**TODO: check this highlighting => multiple words?**

<a id="date_keyword"></a>
# Date name-value keyword

For example, `@yesterday` or `@2024-11-03`. Please note that due to incomplete implementation, special date keywords like yesterday might not match all articles if user timezone is different from tt-rss internal timezone. **TODO Look at this**


# Quoting



