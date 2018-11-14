# OGER command: `run`

[→ jump to the parameter list](#parameter-index)  
[→ jump to the examples](#command-line-call-examples)

>
> OGER Version: 1.1
>

OGER's `run` command is designed for running a biomedical NER job on a predefined set of documents.

The process is highly configurable on many different levels.
This is a guide about where and how to specify which parameters.

## Settings files
Almost all parameters can be specified in settings files.[<sup>Note</sup>][N1]

[N1]: . "The following command-line options cannot be set through settings files: `-h/--help`, `-V/--version`, `-s/--settings`, `-j/--parallel-workers`."

The files are written in .ini format.
The .ini format allows specifying configurations as key-value pairs organised into sections.
Example:

```ini
[Shared]
# Data root.
root = /home/me/project5/data/

[Main]
input-directory = ${Shared:root}/input/
output-directory = ${Shared:root}/output/

export-format = tsv bioc
```

### Comments
Comments can be entered after a hash character (`#`).
They must be on a line of their own (no in-line comments).

### Sections
Sections are introduced with square brackets.
OGER only considers parameters in the "Main" section, as well as any section whose name starts with "Termlist"; any other sections are ignored.

### Keys
In the "Main" and "Termlist*" sections, all keys must match a valid parameter name.
Other names must be moved to a custom section (see the `Shared:root` example above).
Dashes and underscores are interchangeable, so `export-format` and `export_format` refer to the same parameter.  
Inside the settings file, parameters can be referenced through `${...}` notation.
Parameters from a different section must be prefixed with that section's name and a colon, such as `${Shared:root}` above.

### Values
All values span from the equals sign to the end of the line (no multi-line values).
Surrounding whitespace is stripped, but internal whitespace is kept.
Except for the `${...}` expansion, the values are interpreted literally; so if you add quotes, they will be part of the parameter's value.
The values cannot be empty: a line like `article-format =` is a syntax error.
For parameters that are boolean flags, the values `true`/`false` or `1`/`0` are interpreted as expected.


## Command-line arguments
When invoking OGER's `run` command, one or more settings files can be specified through the `-s`/`--settings` option.
However, using settings files is not strictly necessary, since all parameters can be specified as options in a command-line call.

A number of important parameters have an option of the form `--parameter-name` along with a short form, eg. `-i`/`--input-directory`.[<sup>Note</sup>][N2]
As a special case, the `pointers` parameter is specified as a positional (unnamed) argument.[<sup>Note</sup>][N3]

The `-c`/`--config` option provides a way to specify any parameter from the command line.
It always takes exactly two arguments: the parameter name (key), and its value.
In the key, dashes and underscores mean the same.
If the value contains spaces or other characters that are treated specially by the shell, you need to quote or escape them properly.  
For example:

```sh
oger run ... -c export-format 'tsv bioc' ...
```

However, the `export-format` parameter has a direct option (`-e`/`--export-format`), so this can be shortened to:

```sh
oger run ... -e tsv bioc ...
```
(The quotes are dropped here because `-e` takes multiple arguments.)

>
> **Note:**
> The command-line interface includes some "vanilla" options that cannot be used in the settings file, such as `-v` and `-q`, which increment/decrement the logging level, instead of setting the `log-level` parameter to an absolute value.
>

[N2]: . "To see a list of these parameters, run `oger run -h`."
[N3]: . "In some constellations, it might be mistaken for an argument to another option (eg. `-s`). To be safe, specify `pointers` either as the very first argument, or as the last one after a `--` separator."


## Parameter precedence
Configuration in settings files and command-line options can be freely mixed.
If the same parameter is set both in a settings file and on the command line, the latter takes precedence.
Thus, the configuration specified in a settings file can be overridden through command-line options, which allows quickly testing variations in a saved configuration.
If multiple settings files are specified, they are processed in the order given, ie. each file potentially overrides its predecessor.


## Termlist parameters
**TLDR:** If you only use a single terminology resource ("termlist"), all you need to know is in the following two lines:
- In a settings file, termlist parameters go in a section called `[Termlist]`.
- On the command line, they are prefixed with `termlist-`, eg. `-c termlist-path ./terms.tsv`.

However, OGER supports processing more than one termlist at a time.
Since each termlist has its own set of parameters (`path`, `normalization`, `skip-header` etc.), the termlist parameters are nested.

In a settings file, create a separate section for each termlist.
Enumerate the sections by calling them `[Termlist1]`, `[Termlist2]` etc.
In order to avoid repeated lists of the same parameter values, you may specify a default section.
The default section is called `[Termlist0]` or simply `[Termlist]` (without a number).
It will not be used to load an actual termlist; instead, its configuration is copied to all other termlists, where only the deviating or missing values need to be specified.
If, however, the default section is the only "Termlist*" section in all of the confiration, then it _will_ be used to load a termlist (this is the case in the summary above).

On the command line, options cannot be nested.
Instead, the termlist parameters need to be prefixed with `termlist1-`, `termlist2-` etc., or with `termlist0-`/`termlist-` for the default values, following the same rules as described above.
For example, `-c termlist1-skip-header true` will skip the header line when loading the first termlist.


## Input gathering
OGER supports a wide range of input formats, which have different requirements.
Input documents can be retrieved from the file system or through a remote request, they are identified by a list of IDs or through wildcard matching, and they are processed individually or as a collection of multiple articles.

The way how input documents are retrieved, identified and processed is controlled by the four parameters `article-format`, `pointer-type`, `pointers`, and `iter-mode`.

### Parameter `article-format`
The `article-format` parameter (short CLI option `-f`) is straight-forward: it distinguishes different formats like "txt", "bioc", "pxml" etc.
However, it also controls if the documents are retrieved from the file system or requested from a remote service, such as for the "pubmed" and "pmc" formats.

### Parameters `pointer-type` and `pointers`
These two parameters play together in selecting input files/documents.
The `pointer-type` parameter (short CLI option `-t`) determines how the `pointers` (given as positional (unnamed) argument) are interpreted.  
Allowed `pointer-type` values are `id` and `glob`.
- `id`: Documents are identified through a list of IDs.
  The value of `pointers` is taken as a path to a file containing IDs (one per line), with the special case of "-" for reading the IDs from STDIN.
  Depending on the `article-format`, the IDs are used either to formulate a fetch request, or to construct a path to the document file (see `fn-format-in`).
- `glob`: Documents are identified by expanding a wildcard expression.
  The value of `pointers` is interpreted as a Unix-style wildcard pattern (aka "glob expression"), which defaults to `*`, ie. match all (be sure to escape/quote properly, to avoid premature expansion by the executing shell).
  The pattern is applied to the value of the `input-directory` parameter.[<sup>Note</sup>][N4]

### Parameter `iter-mode`
The `iter-mode` parameter (short CLI option `-m`) controls if documents are processed individually or as a collection.
It takes one of two values: `document` or `collection`.
- `document`: The documents are processed individually, producing one output file per ID/path, even if the input files contained multiple articles (such as for "bioc" and "pxml.gz").
- `collection`: An output file is produced for each _collection_, ie. multiple articles.
  The whole collection is loaded into memory, and is available as such to the `postfilter` hook.  
  What is seen as a collection depends on the `article-format`:
  * "bioc", "pxml.gz", "pubtator", "txt\_json": Each input file corresponds to one collection.
  * "pubmed", "pmc": One single collection is produced for the whole run.
  * all other formats: All files inside the same subdirectory (immediate children to `input-directory`) belong to the same collection.
    The name of the collection is the name of the subdirectory.
    If there are no subdirectories, all articles are interpreted as belonging to a single collection named "unknown".

[N4]: . 'As a special case, if `pointer-type` is `glob` and `pointers` is "-", a list of file names is read from STDIN. These file names are used instead of wildcard matching.'


## Config modules
It is advisable to keep configuration in multiple settings files.
By organising the parameters into units of interdependent configuration subsets in a clever way, these units can be freely combined on the command line without much typing.

For example, it makes sense to have a separate settings file for all input-related parameters for a specific source (such as the [unpacked Medline dumps](ogar)), including format, location, filename pattern etc., and another one for all termlist-related parameters, such as path, normalisation, additional columns.
When invoking `oger run`, specify all desired settings files as arguments to the `-s` option.
Note that order matters: if the same parameter is used in multiple files, the last-seen value will take effect.

When working with multiple termlists, it can be advantageous to use a separate settings file for each of them, so that they can easily be switched on and off.
However, it is still required that each termlist has a unique number (as defined by the section heading `[Termlist1]` etc.), otherwise conflicting options will override each other.


## Parameter index

>
> **Note:**
> If a parameter has a direct command-line option, only the short version is shown (eg. `-i`).
> The long version can be obtained by adding a `--` prefix to the parameter name (eg. `--input-directory`).
>


### Input parameters

| Name              | CLI | Value                       | Default    | Description |
| ----------------- | --- | --------------------------- | ---------- | ----------- |
| pointer-type      | -t  | id, glob                    | id         | how to interpret `pointers` |
| pointers          |  *  | *wildcard or list of IDs*   | *empty*    | pointers to selected input files/documents |
| iter-mode         | -m  | document, collection        | document   | process and output one or many documents at a time |
| article-format    | -f  | bioc, nxml, pxml, pxml.gz, txt, txt\_json, pubmed, pmc, pubtator | pxml | input format and/or source |
| fallback-format   | -b  | pubmed, pmc                 | *none*     | secondary input format for documents that couldn't be loaded (for ID-based pointers only) |
| ignore-load-errors|     | *bool*                      | false      | continue even if something goes wrong during loading (issue a warning instead of raising an exception) |
| input-directory   | -i  | *path*                      | *none*     | the location to which the `pointers` wildcard expression or the `fn-format-in` string is relative |
| fn-format-in      |     | *format string*             | {id}.{ext} | Programmatically construct an input file name (only used with ID-based pointers). The format string must use new-style formatting syntax (`{...}`), and it may contain subdirectories. The `id` field is interpolated to each item given in the `pointers` list, while the `ext` field uses the name of the `article-format` (eg. "pxml"). As a special case, a custom [format conversion type](https://docs.python.org/3/library/string.html#format-string-syntax) `!p` can be used for the `id` field to produce a zero-padded, 8-digit wide version of the ID. This is useful to specify the 4-digit prefix subdirectories as used in the [OG Medline archive](ogar), eg: `{id!p:.4}/{id}.pxml` |
| include-mesh      |     | *bool*                      | false      | include the MeSH list, as a separate section (pxml, pxml.gz, and pubmed only) |
| single-section    |     | *bool*                      | false      | conflate all sections into one section (pxml, pxml.gz, pubmed, and txt only) |
| sentence-split    |     | *bool*                      | false      | rely on given sentence splitting, one sentence per line (txt only) |
| efetch-max-ids    |     | *int*                       | 1000       | maximum number of IDs per request to the efetch API |
| byte-offsets-in   |     | *bool*                      | false      | interpret all explicit offsets wrt. the bytes of UTF-8 encoded text, rather than counting codepoints; see also the [output option](#output-parameters) `byte-offsets-out` (bioc only) |

\*Positional argument (no named option).


### Termlist parameters

>
> **Note:**
> In a settings file, these parameters must be listed in a separate section titled "Termlist" or "Termlist1" etc.
> From the command line, the parameter names need to be prefixed with `termlist-`, `termlist1-` etc., eg. `-c termlist-path ./terms.tsv`.
>

| Name             | Value                          | Default        | Description |
| ---------------- | ------------------------------ | -------------- | ----------- |
| path             | *path*                         | *none*         | Path to a terminology list in TSV format. |
| field-format     | 4, 6, hub                      | hub            | Fields of the termlist TSV: 4 (ID/term/type/pref); 6 (ID/term/type/pref/DB/OG-ID); hub (OG-ID/DB/ID/term/pref/type) |
| skip-header      | *bool*                         | false          | Is the first line a column header that should be skipped? |
| cache            | *path*                         | same as `path` | Location of the cached termlists (pickle files). |
| force-reload     | *bool*                         | false          | Force loading the terms from TSV, even if a cached pickle exists. |
| term-token       | *regexp*                       | <code>\d+&#x7C;[\^\W\d\_]+</code> | Regular expression defining a token, as used in the ER process. If `abbrev-detection` is true, the default is <code>\d+&#x7C;[\^\W\d\_]+&#x7C;[()]</code>. |
| abbrev-detection | *bool*                         | false          | Enable local abbreviation detection (document-wise memory). |
| normalize        | lowercase, greektranslit, stem<i>[-ARG]</i>, unicode<i>[-ARG]</i>, mask<i>[-REPL-TARGET]</i> | lowercase | Normalization for term lookup. This can be a blank-separated list of multiple methods, which are applied sequentially. Some methods take optional arguments followed by a dash; for "stem", this can be "lancaster" (default) or "porter"; for "unicode", there is "NFKC" (default), "NFKD", "NFC", and "NFD"; for "mask", the first argument is the replacement string, followed by a path to a list of target tokens. |
| stopwords        | *path*                         | *none*         | Path to a list of stopwords (ie. terms that are excluded from normalisation). |


### Processing parameters

| Name               | CLI | Value                                  | Default                | Description |
| ------------------ | --- | -------------------------------------- | ---------------------- | ----------- |
| extra-fields       |     | *list of field names*                  | *empty*                | Additional fields in the termlist TSV. |
| field-names        |     | *JSON object*                          | *none*                 | A mapping of field names, eg. `{"original_id": "CID"}`. This mapping is used for renaming fields in the output (eg. BioC, XML) and when importing annotations from BioC input. |
| postfilter         | -p  | *path*, *path:identifier*              | *none*                 | Hook for postfiltering an article or collection. Path to a module, optionally followed by a function name, separated by a colon, eg. "path/to/module.py:exclude_short". This function is called with an Article or Collection object, for modifying it in-place before writing the result. If no function name is given, it defaults to "postfilter". |
| sentence-tokenizer |     | PunktSentenceTokenizer                 | PunktSentenceTokenizer | Sentence splitter imported from NLTK. |
| word-tokenizer     |     | WordPunctTokenizer, PunktWordTokenizer | WordPunctTokenizer     | Tokeniser used for token-based output formats, such as "text\_tsv". This is **not** used by the Entity Recogniser, which has its own tokenisation approach (see the `term-token` termlist parameter). |


### Output parameters

| Name                | CLI | Value                 | Default    | Description |
| ------------------- | --- | --------------------- | ---------- | ----------- |
| output-directory    | -o  | *path*                | *none*     | write output files to this directory |
| fn-format-out       |     | *format string*       | {id}.{ext} | Construct a file name from the ID and format-related extension (eg. "xml" for BioC output). Additional fields are "fmt" (name of the output format, eg "bioc") and "base" (extension-less base name of the input file). Unlike `fn-format-in`, this parameter is used in all `iter-mode`s. |
| export-format       | -e  | tsv, text\_tsv, xml, text\_xml, bioc\_xml, bioc\_json, odin, brat, pubtator, pubanno\_json, becalm\_tsv, becalm\_json | tsv | output format(s) (accepts a space-separated list) |
| include-header      |     | *bool*                | false      | print a header with column titles (tsv and text\_tsv only) |
| sentence-level      |     | *bool*                | false      | BioC format: anchor text at passage (default) or sentence level? |
| bioc-meta           |     | *JSON fragment*       | *empty*    | BioC format: collection-level metadata, given as a JSON object. Keys different from "source", "date", and "key" are put into \<infon\> elements. |
| byte-offsets-out    |     | *bool*                | false      | BioC format: write all offsets wrt. the bytes of UTF-8 encoded text, rather than counting codepoints. See also the [input option](#input-parameters) `byte-offsets-in`. |
| brat-bin-attributes |     | *list of field names* | *empty*    | Brat format: fields that go into attribute annotations, for boolean attributes (only present if true) |
| brat-mv-attributes  |     | *list of field names* | *empty*    | same as above, for multi-valued attributes |


### Diagnosis parameters

| Name        | CLI | Value                                 | Default           | Description |
| ----------- | :-: | ------------------------------------- | ----------------- | ----------- |
| log-level   |  *  | DEBUG, INFO, WARNING, ERROR, CRITICAL | WARNING           | display messages for this level of severity (and higher) |
| log-format  |     | *format string*                       | %(process)d - %(asctime)s - %(levelname)s: %(message)s | how to format the messages (see the [logging docs](https://docs.python.org/3/library/logging.html)) |
| log-datefmt |     | *format string*                       | %Y-%m-%d %H:%M:%S | how to format "asctime" in `log-format` |
| log-file    |     | *path*                                | *STDERR*          | where to write the messages |

\*The `-v`/`--verbose` option lowers and the `-q`/`--quiet` option raises the threshold for displaying messages.
Both `-v` and `-q` can be repeated for further lowering/raising.


## Command-line call examples
>
> **Note:**
> The following examples focus on specific subsets of parameters.
> Many of the examples are incomplete and won't run as such without additional parameters.
> In particular, an explicit value for `output-directory` and for the termlist's `path` is always required.
>

Run verbosely with project settings, using 4 workers:
```sh
oger run -s custom-project-settings.ini -j 4 -v
```

Write debug-level info to a log file:
```sh
oger run -vv -c log-file run-XYZ.log
```

Select input articles through a glob expression:
```sh
oger run -i inpdocs/ -t glob '*.pxml'
```

Select input articles found in subdirectories with a zero-padded, 4-digit prefix of the ID:
```sh
oger run -i inpdocs/ -c fn-format-in '{id!p:.4}/{id}.{ext}'
```

If files are not found on disk, fetch them from PubMed:
```sh
oger run -i inpdocs/ -f pxml -b pubmed ./pmids.list
```

Run a test with 10 random articles, sampled from a list of PMIDs:
```sh
shuf -n 10 ./pmids.list | oger run -t id -
```

Process BioC collections (produces one TSV file per collection):
```sh
oger run -i inpcolls/ -m collection -t glob '*.bioc' -f bioc -e tsv
```

Process Medline chunks (gzipped collections of PXML abstracts):
```sh
oger run -m collection -t glob 'medline17n*.xml.gz' -i medlease/ -f pxml.gz
```

Produce BioC collections, specifying some BioC metadata as a JSON fragment:
```sh
oger run -e bioc -c bioc-meta '{"date": "2017-07-14"}'
```

Specify a termlist file with additional columns:
```sh
oger run -c termlist-path ./terms.tsv -c termlist-extra-fields 'CUI AUI'
```
