# tajuk

Data URI conversion tool: tajuk turns small files into inline data URIs and extracts them back out of stylesheets and HTML.

## When inlining helps

A tiny icon embedded in a stylesheet saves a request, while a large one bloats the file that blocks rendering. The crossover is lower than people expect because base64 adds a third and the result cannot be cached separately. tajuk prints both costs so the choice is made with numbers.

## Usage

```sh
tajuk encode icon.svg
tajuk inline styles.css --under 2kb -o styles.out.css
tajuk extract bundle.css --to assets/
```

The `inline` command replaces `url()` references to local files that fall below the size limit.

## Encoding choices

SVG is text, and percent encoding only the characters that need it is shorter than base64 and compresses better. The tool picks whichever is smaller after compression. Quotes inside the markup are switched so that the result can sit inside a double quoted CSS string.

## Media types

The type is decided from the file's leading bytes and the extension is used only as a fallback. A wrong type makes some browsers ignore the resource with no console message. Text formats receive an explicit charset.

## Extraction

`extract` finds data URIs, writes each decoded payload to a file named by its hash and rewrites the reference. Identical payloads are written once, which often reveals the same image pasted into a stylesheet a dozen times. Malformed values are reported with their position and left in place.

## Report

For each candidate the output shows the original size, the encoded size and the gzipped difference for the containing file. A negative saving is flagged. `--dry-run` prints this and writes nothing.

## Policy considerations

A content security policy without `data:` in the image or font source list will block inlined assets. The tool reminds you, and it does not suggest allowing data URIs for scripts, which would undo much of the policy.

## Exit status

0 on success, 1 when something was skipped and 2 when an input file is missing.

## Source maps

Line numbers in the stylesheet are preserved because each replacement stays on its line, so existing source maps remain roughly correct.

## Installing

It is a single script with no dependencies. Image dimensions are not altered and no recompression takes place; run your image optimiser first.

## Fonts

Web fonts are rarely worth inlining, since even a subset is large and delays every visitor's first paint, including those who already have it cached. The tool excludes them unless `--fonts` is passed.

## Batch encoding

Given a directory, `encode` emits a JSON map from filename to URI, convenient for a build step that generates a module of embedded icons. The keys are sorted so the output does not churn between builds.

## Limits in practice

Some older tools truncate very long attribute values, and email clients vary widely in whether they show inlined images at all. For messages, attached images referenced by content id are the more reliable route.

## Verifying

After rewriting, open the page once with the originals moved aside, which confirms that nothing still points at the old files.

## Encoding check

Each produced URI is decoded again and compared with the source bytes before anything is written.
