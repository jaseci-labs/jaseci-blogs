---
date: 2026-11-30
authors:
  - jake_tao
categories:
  - Tutorials
slug: validate-catalog-categories-before-release
draft: true
---

# Validate catalog categories before a release

A resource catalog can look fine at the top of a page while one item points to a category that no longer exists. Another item may share an identifier with a different record. Those problems are easy to miss when a list is edited by hand, and a search interface cannot reliably repair missing relationships after the data has been published.

This tutorial builds a small offline check for a fictional JSON catalog. It reports duplicate identifiers and references to unknown categories without modifying the input. It uses Python's standard library; the example records are synthetic.

<!-- more -->

## Define a small contract

Save this as `catalog.json`:

```json
{
  "categories": [
    {"id": "languages", "label": "Languages"},
    {"id": "creative", "label": "Creative work"},
    {"id": "research", "label": "Research"}
  ],
  "resources": [
    {"id": "english-intro", "title": "English introduction", "category": "languages"},
    {"id": "video-basics", "title": "Video basics", "category": "creative"},
    {"id": "video-basics", "title": "Another video guide", "category": "missing"}
  ]
}
```

The contract here is deliberately small: categories and resources are arrays; each category has a non-empty `id` and `label`; each resource has a non-empty `id`, `title`, and `category`. IDs must be unique within their own type, and the resource's category must refer to a defined category. An unused category is a warning, not an automatic deletion: it might be a planned section.

## Implement the check

Save the following as `check_catalog.py`:

```python
import json
import sys
from collections import Counter
from pathlib import Path


def validate(data):
    errors = []
    warnings = []
    if not isinstance(data, dict):
        return ["The catalog must be an object"], warnings

    categories = data.get("categories")
    resources = data.get("resources")
    if not isinstance(categories, list) or not isinstance(resources, list):
        return ["categories and resources must both be arrays"], warnings

    def field(row, key, where):
        value = row.get(key)
        if not isinstance(value, str) or not value.strip():
            errors.append(f"{where}: {key} must be a non-empty string")
            return None
        return value.strip()

    category_ids = []
    resource_ids = []
    references = []
    for index, row in enumerate(categories, 1):
        where = f"category {index}"
        if not isinstance(row, dict):
            errors.append(f"{where}: expected an object")
            continue
        ident = field(row, "id", where)
        field(row, "label", where)
        if ident is not None:
            category_ids.append(ident)

    for index, row in enumerate(resources, 1):
        where = f"resource {index}"
        if not isinstance(row, dict):
            errors.append(f"{where}: expected an object")
            continue
        ident = field(row, "id", where)
        field(row, "title", where)
        category = field(row, "category", where)
        if ident is not None:
            resource_ids.append(ident)
        if category is not None:
            references.append((where, category))

    for kind, ids in (("category", category_ids), ("resource", resource_ids)):
        for ident, count in Counter(ids).items():
            if count > 1:
                errors.append(f"duplicate {kind} id: {ident}")

    defined = set(category_ids)
    for where, category in references:
        if category not in defined:
            errors.append(f"{where}: unknown category: {category}")
    used = {category for _, category in references}
    for category in sorted(defined - used):
        warnings.append(f"unused category: {category}")
    return errors, warnings


def main(path):
    try:
        data = json.loads(Path(path).read_text(encoding="utf-8-sig"))
    except (OSError, UnicodeError, json.JSONDecodeError) as exc:
        print(f"Cannot read catalog: {exc}", file=sys.stderr)
        return 2
    errors, warnings = validate(data)
    for message in errors:
        print("ERROR:", message)
    for message in warnings:
        print("WARNING:", message)
    print(f"{len(errors)} error(s), {len(warnings)} warning(s)")
    return 1 if errors else 0


if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python check_catalog.py catalog.json", file=sys.stderr)
        raise SystemExit(2)
    raise SystemExit(main(sys.argv[1]))
```

Run `python check_catalog.py catalog.json`. The sample reports two errors: a duplicate `video-basics` identifier and an unknown `missing` category. It also warns that `research` is unused. Fix the source data deliberately, then rerun the command. A nonzero exit code can stop a release workflow; a warning alone does not.

## Make the check useful in practice

Keep a small valid fixture as well as intentionally broken examples. A useful pre-release check should catch both a missing category and duplicate IDs, but it should also allow a deliberately empty category. Keep identifiers stable when renaming display labels; otherwise an editorial change may break links from existing records.

This is a consistency check, not a judgment about the quality, ownership, safety, or online availability of resources. It does not validate URLs, check search-engine indexing, read a cloud drive, or infer whether two titles describe the same material. Large catalogs may also need a formal schema and a separate accessibility review.

The example is motivated by the general maintenance problem behind [Resource Planet](https://resources.packscena.com/), a Chinese-language learning and creative-resource catalog operated by the author. It is a standalone synthetic example and does not expose private files or the site's application source. The article and example were developed with AI assistance; the code was executed against valid and invalid local fixtures.

References: [Python JSON](https://docs.python.org/3/library/json.html) and [collections.Counter](https://docs.python.org/3/library/collections.html#collections.Counter).
