# Try the Before-and-After Samples

These files are synthetic examples for learning. Do not use them as a substitute for checking your own file.

## Steps

1. Download one original and its matching `-cleaned` file from [the sample catalog](../samples/README.md).
2. Open the matching RemoveMeta viewer or cleaner linked in the catalog.
3. Inspect the original first. Note the fields the tool reports; a field not shown in a report is not proof that it is absent from the file.
4. If the example has a cleaned pair, process the original in the browser and compare the result with the supplied `-cleaned` file.
5. Check both metadata and what matters to you visually or in playback. The examples document known retained data too—for example, PDF review comments and Word comments/revisions remain in these fixtures.
6. Keep an untouched copy of your own file. Tools can change metadata differently depending on format and file structure.

## Limits

- A result such as “absent in checked EXIF” applies only to the named field and the report's checks; it does not mean every metadata location was examined.
- Removing document properties does not remove visible text, annotations, tracked edits, or hidden content unless the tool explicitly says so.
- The WebM comment comparison comes from an external fixture check, not the browser report shown by the site.
- The product's [privacy page](https://removemeta.app/privacy/) describes how selected file bytes are processed. The public sample assets themselves are hosted as ordinary website files.
