# ghs: README Search + Anchored Term Matching

## Summary

Add `--readme` flag to ghs to search repo name, description, and README content.
Add anchored term syntax (`^`/`$`) for word-boundary control in search terms.

## Motivation

ghs currently searches only repo name + description with substring matching.
Users need to find repos where terms appear in README, and control whether
matches are substrings or word-boundary anchored.

## Design

### Anchored term syntax

Terms parsed in script before passing to awk filter:

| Syntax   | Meaning        | Implementation                     |
|----------|----------------|-------------------------------------|
| `foo`    | substring      | `index(txt, "foo")` (current)      |
| `^foo`   | word starts    | `match(txt, "(^|[^a-zA-Z0-9])" term)` |
| `foo$`   | word ends      | `match(txt, term "([^a-zA-Z0-9]|$)")` |
| `^foo$`  | whole word     | `match(txt, "(^|[^a-zA-Z0-9])" term "([^a-zA-Z0-9]|$)")` |
| `\^foo`  | literal `^foo` | strip backslash, substring match   |

Backward compatible — `ghs video ass` unchanged.

### README search (`-r` / `--readme`)

**Server-side:**
- Add `--match name,description,readme` to each `gh search repos "$term"` call
- GitHub API returns repos matching term in any of the 3 fields

**Client-side AND filtering:**
1. For each repo: check AND on name+description first (fast path)
2. If all terms match name+description → pass (no API call)
3. If some terms missing → fetch README via `gh api repos/{owner}/{repo}/readme`
4. Base64-decode README content, check missing terms against decoded text
5. Cache decoded README text to `$CACHE_DIR/readme/{owner}_{repo}`

Minimizes API calls — only fetches README for repos that need it.

### Cache

- README cache dir: `$CACHE_DIR/readme/`
- Key: `{owner}_{repo}` (slashes replaced with `_`)
- TTL: same 300s as main cache
- Storage: decoded plaintext
- Eviction: cleaned with main cache sweep

### Verbose output

```
ghs:  repo/name       AND[desc] ✓ stars ✓ date ✓
ghs:  repo/name       AND[readme] ✓ stars ✓ date ✓
ghs:  repo/name       AND[✗]     stars ✓ date ✓
```

`AND[src]` where src = `name`, `desc`, `readme`, or `✗`.

### Error handling

- README fetch 404/no-README → treat as no match
- Rate limit → stderr warning (if `-v`), fallback to name+desc only
- Timeout per README fetch → 5s, skip
- Empty README → no match

## Implementation

Steps (in order):
1. Add `readme_mode=0` flag, parse `-r`/`--readme` in option loop
2. Parse each term for `^`/`$` anchors — store term text and match type per term
3. When `-r`, append `--match name,description,readme` to `gh search repos` calls
4. Replace awk `index()` with per-term conditional logic (portable, no gawk deps):
   - substring → `index(txt, term)`
   - word-starts → `match(txt, "(^|[^a-zA-Z0-9])" term)`
   - word-ends → `match(txt, term "([^a-zA-Z0-9]|$)")`
   - whole-word → `match(txt, "(^|[^a-zA-Z0-9])" term "([^a-zA-Z0-9]|$)")`
5. After awk pipeline produces filtered list, compute failures that pass star+date
6. For each failure (when `-r`):
   a. Check README cache; if miss, fetch and store
   b. Check missing terms against README text with anchoring rules
   c. If all found, add to results
7. Update verbose output to show match source
