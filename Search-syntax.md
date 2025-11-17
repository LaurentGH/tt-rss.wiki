> [!NOTE]
> This only applies to the built-in search. Search plugins may override this syntax.

A search query consists of one or several keywords.

A keyword can be a _text keyword_. A text keyword is a single word such as `ocean`, or successive words enclosed in quotes such as `"pacific ocean"`. These keywords are searched using PostgreSQL [Full Text Search](#full_text_search) engine. This engine supports [word stemming](#word_stemming), and [logical operators](#logical_operators).

A keyword can also be a _name-value keyword_. They are specific to tt-rss:
- `star:true`, `star:false` - match starred or not starred articles 
- `unread:true`, `unread:false` - match unread or read articles 
- `pub:true`, `pub:false` - match published or unpublished articles
- `title:sometext`, `title:"two words"` - match articles with a title containing the specified text (sub-string match)
- `author:sometext`, `author:"two words"` - match articles with an author containing the specified text (sub-string match)
- `note:true`, `note:false`, `note:sometext`, `note:"two words"` - match articles with a note, no note, or a note containing the specified text (sub-string match)
- `label:true`, `label:false`, `label:somelabel`, `label:"two words"` - match articles with a label, no label, or belonging to the specified label (exact-string match)
- `tag:true`, `tag:false`, `tag:sometag`, `tag:"two words"` - match articles with a tag, no tag, or associated to the specified tag (exact-string match)

A keyword can also be a _date keyword_. It is specific to tt-rss:
- `@{date}` - match by article publication [date](#date_keyword)

A keyword starting with "-" is considered a negative match. It can be applied on any type of keyword. For example `-unwanted`, `-"unwanted words"`, `-title:unwanted`, `-tag:"unwanted words"` or `-@yesterday`.

A logical AND operator is applied between keywords. For example `ocean "tree flower" note:true -title:"orange color"` searches for articles containing the word _ocean_ (with [stemming](#word_stemming)) AND the sentence _"tree flower"_ (with [stemming](#word_stemming)) AND a note AND a title not containing the string _"orange color"_. This _AND_ must not be written, it is applied by default.

Other [logical operators](#pg_logic) are only supported around a _text keyword_ (single word or successive words), because they are processed by PostgreSQL [Full Text Search](#full_text_search) engine. A _name-value keyword_ or _date keyword_ does not support those PostgreSQL [logical operators](#logical_operators).

<a id="full_text_search"></a>
# PostgreSQL Full Text Search

Tiny Tiny RSS uses a PostgreSQL database, providing a [Full Text Search](https://www.postgresql.org/docs/current/textsearch-intro.html) engine.

It supports two main features:
- [Word stemming](#word_stemming)
- [Logical operators](#logical_operators)

<a id="word_stemming"></a>
## Word stemming

Word stemming is a process to find the stem (root) of a word. For example, in English the words _security_, _secure_ and _secured_ all share the same stem: _secur_. PostgreSQL names this stem a _lexeme_. A _lexeme_ is a normalized string so that different forms of the same word are made alike.

Word stemming is only available for _text keywords_.

Here is a full example. A RSS feed provides an article containing the word _security_. If the user has configured the language of this feed as English, then this word _security_ is stored in the database as its lexeme _secur_. Later, the user opens the search form, selects the English language, and searches for _secured_. Tiny Tiny RSS sends _secured_ to PostgreSQL, which converts this query to the lexeme _secur_. As both lexemes are identical, the article containing _security_ matches the search query _secured_.

Word stemming is powerful, but has one drawback: both languages of the feed and of the search query have to be well configured. Indeed, the word stemming process depends on the language: French and English words are not stemmed in the same way, so comparing them may lead to unexpected results.

On the Tiny Tiny RSS interface, there is a special language named _Simple_. Word stemming in the _Simple_ language is almost equivalent to exact string matching. With the _Simple_ language, only punctuation such as commas are removed. The power of word stemming is thus not applied, but it works well in usages with multiple languages.

The user can also manually set a prefix in the search query using the syntax `secu:*` which matches every word starting by `secu`.

<a id="logical_operators"></a>
## Logical operators

A _text keyword_ can be surrounded by logical operators provided by the PostgreSQL [Full Text Search](#full_text_search) engine.

> [!WARNING]
> Due to current parser limitations, these logical operators cannot be applied on a _name-value keyword_ nor on a _date keyword_.

PostgreSQL provides:
- `!` : logical NOT
- `&` : logical AND
- `|` : logical OR
- `(` and `)` : parentheses can be used to control nesting of operators. Without parentheses, `|` binds least tightly, then `&`, and `!` most tightly.

For example: `ocean & ( pacific | atlantic ) & ! "black sea" )`
**TODO fix the current implementation with the good regexp**

> [!WARNING]
> Due to current parser limitations, please surround operators by spaces. Spaces are **compulsory around words enclosed in quotes** such as `"black sea"`, otherwise the parser does not detect the quotes. Spaces are **recommended around single words** such as `atlantic`, otherwise the word is not highlighted (please also see [highlighting limitations](#highlighting_limitations)).

> [!WARNING]
> Due to current parser limitations, when at least one operator is detected, Tiny Tiny RSS does not apply the default _AND_ operator. Tiny Tiny RSS expects the whole query to be well formatted. For example `one two` works because no operator is detected, so tt-rss adds the _AND_. However, `one two & three` fails because tt-rss detects the `&` operator, so expects the whole query to be well formatted, and does not add the missing `&` between the two first words.

> [!TIP]
> When a search query contains _name-value/date keywords_ and _text keywords using logical operators_, it is recommended to write the _text keywords_ at the end (or the beginning), and to surround them with parenthesis. For example when the user reads `-title:submarine @yesterday (pacific | atlantic)` one can easily understand that the parenthesis contains a complex fragment, that has to be well formatted with no missing operator.

<a id="date_keyword"></a>
# Date keyword

A _date keyword_ can filter articles based on their publication date:
- `@yesterday`
- `@2024-11-03`
- **TODO**

> [!WARNING]
> Please note that due to incomplete implementation, special date keywords like yesterday might not match all articles if user timezone is different from tt-rss internal timezone. **TODO Look at this**

<a id="quoting_variants"></a>
# Quoting variants

When a _text keyword_ contains spaces, and is negated, it can be written in two ways:
- `-"pacific ocean"` - the recommended usage because it is more readable
- `"-pacific ocean"`

When a _name-value keyword_ contains spaces, it can be written in two ways:
- `title:"two words"` - the recommended usage because it is more readable
- `"title:two words"`

The negative expression can be written in two ways:
- `-title:"two words"` - the recommended usage because it is more readable
- `"-title:two words"`

When a _date keyword_ contains spaces, it can be written in two ways:
- `@"two words"` - the recommended usage because it is more readable
- `"@two words"`

The negative expression can be written in two ways:
- `-@"two words"` - the recommended usage because it is more readable
- `"-@two words"`

<a id="highlighting_limitations"></a>
# Highlighting limitations

A _text keyword_ can be a single word such as `ocean`.
> [!WARNING]
> Due to incomplete implementation, the word is not correctly highlighted when a [stemmed](#word_stemming) variant is used.

A _text keyword_ can also be successive words enclosed in quotes such as `"pacific ocean"`.
> [!WARNING]
> Due to incomplete implementation, these successive words are not highlighted.

