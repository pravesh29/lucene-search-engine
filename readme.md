# Lucene search engine

A full-text search engine over 10,000 Amazon Kindle product reviews (about 50 MB), built on Apache Lucene with a small PHP web interface.

## Features

- Case-insensitive full-text search
- Wildcard queries: `Amazo?`, `Kind*`
- Fuzzy queries: `Kinle~1` finds *Kindle*
- Phrase queries: `"Amazon Kindle"`
- Highlighted result snippets, like a web search results page

The index is about 5.5 MB for the 50 MB corpus. Results use Lucene's default scoring (TF-IDF with length normalisation).

## Layout

```
src/LuceneBasic.java          builds the index from files/
src/LuceneBasicSearch.java    runs a query passed on the command line
src/lucene/                   indexer and search classes
web.php                       web interface (PHP, Bootstrap, jQuery AJAX)
files.tar                     review corpus
Search.jar                    runnable jar with all dependencies
```

## Run it

1. Unpack the corpus: `tar -xf files.tar` (creates `files/`).
2. Run `LuceneBasic` to index the documents; this creates an `index/` directory.
3. Run `LuceneBasicSearch` with a query as its argument, for example `"kindle battery"`.

`Search.jar` bundles the compiled code with all dependencies; `build.xml` builds it with Ant.

For the web interface, serve the folder that holds `web.php` and the `index/` directory with Apache and PHP.

## Ideas for next steps

- Proximity-based ranking
- Grouping reviews into positive and negative clusters using opinion words
