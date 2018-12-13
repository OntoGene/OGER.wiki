# Path Templates

Through the parameters `fn-format-in` and `fn-format-out`, OGER provides a method for programmatical path construction.

For both parameters, the value is a path template using Python's new-style formatting syntax, ie. using `{...}` notation.
For typical usage it is enough to only specify the field name, eg. `report_{id}.{ext}`; however, the full syntax of the [formatting mini-language][1] is supported, which can be useful for padding or restricting length.

The path template may contain subdirectories.
It is interpreted relative to the `input-directory`/`output-directory`.


## Parameter `fn-format-in`
This parameter is only used in combination with `pointer-type` "id".
It supports the fields `id` and `ext`, which are both used by default.
The `id` field is interpolated to each item given in the `pointers` list, while the `ext` field uses the name of the `article-format` (eg. "pxml").

As a special case, a custom format conversion type `!p` can be used for the `id` field to produce a zero-padded, 8-digit wide version of the ID.
This is useful to specify the 4-digit prefix subdirectories as used in the OG Medline archive, eg: `{id!p:.4}/{id}.pxml`

## Parameter `fn-format-out`
This parameter is always used for constructing output files, regardless of `pointer-type` and `iter-mode`.
Supported fields are `id`, `base`, `ext`, and `fmt`.
The `id` value is taken from the processed document/collection.
The `base` is the base name of the corresponding input file, ie. with parent directories and extension stripped.
Unlike `fn-format-in`, `ext` is a common file-name extension specific to the output format (eg. "tsv", "xml", "json").
The name of the `export-format` (eg. "bioc_json") is obtained through the `fmt` field.

[1]: https://docs.python.org/3/library/string.html#format-string-syntax
