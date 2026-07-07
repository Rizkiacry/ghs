# ghs: README Search + Anchored Term Matching Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add `--readme` flag to search README content and `^`/`$` anchored term syntax to ghs.

**Architecture:** Single bash script (`~/bin/ghs`). Terms parsed with anchor markers before passing to awk. README fetched via `gh api` on demand for repos that pass star/date but fail name+description AND check. README cached to `$CACHE_DIR/readme/`.

**Tech Stack:** bash, jq, awk, gh CLI

**File:** `~/bin/ghs` (single-file script, all changes in-place)

---

### Task 1: Parse `-r`/`--readme` flag and anchor term syntax

**Files:**
- Modify: `~/bin/ghs:26-57` (option parsing) and variable init area

- [ ] **Step 1: Add readme_mode variable**

After line 18 (`use_cache=1`):
```bash
readme_mode=0
```

- [ ] **Step 2: Add `-r`/`--readme` case to option loop**

After `--pipe)` case (line 30):
```bash
    --readme|-r) readme_mode=1 ;;
```

- [ ] **Step 3: Add anchor parsing after terms extracted**

After line 57 (`esac` closing option loop), before line 59 (term count check):
```bash
term_texts=()
term_types=()
for term in "${terms[@]}"; do
    if [[ "$term" == '\^'* ]]; then
        term_texts+=("${term:2}")
        term_types+=("substring")
    elif [[ "$term" == ^*'$' ]] && [ ${#term} -gt 2 ]; then
        term_texts+=("${term:1:${#term}-2}")
        term_types+=("whole-word")
    elif [[ "$term" == ^* ]]; then
        term_texts+=("${term:1}")
        term_types+=("word-start")
    elif [[ "$term" == *'$' ]]; then
        term_texts+=("${term:0:${#term}-1}")
        term_types+=("word-end")
    else
        term_texts+=("$term")
        term_types+=("substring")
    fi
done
terms=("${term_texts[@]}")
```

- [ ] **Step 4: Verify parsing**

Run: `~/bin/ghs --help` — no errors, help unchanged.

---

### Task 2: Modify API search for README mode

**Files:**
- Modify: `~/bin/ghs:87-89`

- [ ] **Step 1: Add `--match` flag to search command**

Replace lines 87-89:
```bash
  for term in "${terms[@]}"; do
    result=$(gh search repos "$term" --sort "$sort_field" --limit "$SEARCH_LIMIT" \
      --json fullName,description,url,stargazersCount,pushedAt || echo '[]')
```
With:
```bash
  for term in "${terms[@]}"; do
    match_flag=""
    [ "$readme_mode" -eq 1 ] && match_flag="--match name,description,readme"
    result=$(gh search repos "$term" --sort "$sort_field" --limit "$SEARCH_LIMIT" \
      $match_flag --json fullName,description,url,stargazersCount,pushedAt || echo '[]')
```

---

### Task 3: Implement anchored term matching in awk

**Files:**
- Modify: `~/bin/ghs:110-127`

- [ ] **Step 1: Pass term_types to awk**

Add `types` variable to awk invocation (line ~110):
```bash
' "$data_file" | awk -F'\t' -v terms="${terms[*]}" -v types="${term_types[*]}" -v min_stars="$min_stars" -v since="$since" -v verbose="$verbose" '
```

- [ ] **Step 2: Replace AND logic in awk BEGIN block**

In awk, after the `ts[i] = ts[i]` split (line ~113), add:
```awk
  split(types, tys, " ")
```

Replace `and_ok` check loop (lines 118-119):
```awk
  and_ok = 1
  txt = $6
  for (i = 1; i <= n; i++) {
    if (tys[i] == "substring") {
      if (index(txt, ts[i]) == 0) { and_ok = 0; break }
    } else if (tys[i] == "word-start") {
      if (match(txt, "(^|[^a-zA-Z0-9])" ts[i]) == 0) { and_ok = 0; break }
    } else if (tys[i] == "word-end") {
      if (match(txt, ts[i] "([^a-zA-Z0-9]|$)") == 0) { and_ok = 0; break }
    } else if (tys[i] == "whole-word") {
      if (match(txt, "(^|[^a-zA-Z0-9])" ts[i] "([^a-zA-Z0-9]|$)") == 0) { and_ok = 0; break }
    }
  }
```

- [ ] **Step 3: Test anchored terms**

```bash
~/bin/ghs ^video -v -p 2>&1
```
Expected: repos where "video" at word start in name/desc. "avid" not match.

---

### Task 4: Implement README fetch + post-processing pipeline

**Files:**
- Modify: `~/bin/ghs` (add function, restructure output pipeline)

- [ ] **Step 1: Add fetch_readme function**

After `v()` function (line 64), add:
```bash
fetch_readme() {
  local repo="$1"
  local cache_key="${repo//\//_}"
  local cache_dir="$CACHE_DIR/readme"
  local cache_file="$cache_dir/$cache_key"
  mkdir -p "$cache_dir"
  if [ -f "$cache_file" ] && [ "$(( $(date +%s) - $(stat -f %m "$cache_file") ))" -le "$CACHE_TTL" ]; then
    cat "$cache_file"; return
  fi
  local content
  content=$(gh api "repos/$repo/readme" --jq '.content' 2>/dev/null) || return 1
  echo "$content" | base64 -d 2>/dev/null | tr '[:upper:]' '[:lower:]' > "$cache_file.tmp" && mv "$cache_file.tmp" "$cache_file"
  cat "$cache_file" 2>/dev/null || return 1
}
```

- [ ] **Step 2: Restructure output pipeline**

Replace the current pipeline (lines 107-144) with:

```bash
# Convert to TSV
tsv_file="$temp_dir/data.tsv"
jq -r '
  .[] | [.fullName, (.description // ""), .stargazersCount, .pushedAt, .url, (.fullName + " " + (.description // "") | ascii_downcase)]
  | @tsv
' "$data_file" > "$tsv_file"

# awk: output star+date passing repos with AND flag
# format: stars|fullName|description|url|and_ok
candidates="$temp_dir/candidates.txt"
awk -F'\t' -v terms="${terms[*]}" -v types="${term_types[*]}" -v min_stars="$min_stars" \
  -v since="$since" -v verbose="$verbose" '
BEGIN {
  n = split(tolower(terms), ts, " ")
  split(types, tys, " ")
}
{
  and_ok = 1
  txt = $6
  for (i = 1; i <= n; i++) {
    if (tys[i] == "substring") {
      if (index(txt, ts[i]) == 0) { and_ok = 0; break }
    } else if (tys[i] == "word-start") {
      if (match(txt, "(^|[^a-zA-Z0-9])" ts[i]) == 0) { and_ok = 0; break }
    } else if (tys[i] == "word-end") {
      if (match(txt, ts[i] "([^a-zA-Z0-9]|$)") == 0) { and_ok = 0; break }
    } else if (tys[i] == "whole-word") {
      if (match(txt, "(^|[^a-zA-Z0-9])" ts[i] "([^a-zA-Z0-9]|$)") == 0) { and_ok = 0; break }
    }
  }
  star_ok = ($3 + 0 > min_stars + 0)
  date_ok = ($4 >= since)
  if (verbose) {
    and_src = and_ok ? "✓" : "✗"
    printf "ghs:  %-42s AND[%s] stars %s date %s\n", $1, and_src, (star_ok ? "✓" : "✗"), (date_ok ? "✓" : "✗") > "/dev/stderr"
  }
  if (star_ok && date_ok) print $3 "|" $1 "|" $2 "|" $5 "|" and_ok
}' "$tsv_file" > "$candidates"

# Process candidates: pass immediate AND-passers, fetch README for failures
results="$temp_dir/results.txt"
> "$results"
n=${#terms[@]}

while IFS='|' read -r stars fullName desc url and_ok; do
  if [ "$and_ok" -eq 1 ]; then
    echo "$stars|$fullName|$desc|$url" >> "$results"
    continue
  fi
  [ "$readme_mode" -eq 1 ] || continue
  [ "$verbose" -eq 1 ] && echo "ghs:  fetching README $fullName" >&2
  readme=$(fetch_readme "$fullName") || continue
  all_ok=1
  for ((i=0; i<n; i++)); do
    term="${terms[$i]}"
    type="${term_types[$i]}"
    case "$type" in
      substring)
        if [[ "$readme" != *"$term"* ]]; then all_ok=0; break; fi ;;
      word-start)
        if ! echo "$readme" | awk "{ if (match(\$0, \"(^|[^a-zA-Z0-9])$term\")) exit 0; exit 1 }"; then all_ok=0; break; fi ;;
      word-end)
        if ! echo "$readme" | awk "{ if (match(\$0, \"$term([^a-zA-Z0-9]|\\$)\")) exit 0; exit 1 }"; then all_ok=0; break; fi ;;
      whole-word)
        if ! echo "$readme" | awk "{ if (match(\$0, \"(^|[^a-zA-Z0-9])$term([^a-zA-Z0-9]|\\$)\")) exit 0; exit 1 }"; then all_ok=0; break; fi ;;
    esac
  done
  if [ "$all_ok" -eq 1 ]; then
    [ "$verbose" -eq 1 ] && echo "ghs:  README match ✓ $fullName" >&2
    echo "$stars|$fullName|$desc|$url" >> "$results"
  fi
done < "$candidates"

t1=$(date +%s)
fzfc=$(wc -l < "$results" | tr -d ' ')
[ "$verbose" -eq 1 ] && echo "ghs: results: $fzfc repos passed ($(($(date +%s)-t1))s)" >&2

# Format output
sort -t'|' -k1 -rn "$results" | head -"$limit" | awk -F'|' '{n++; printf "  #%d  ★%s  %s  %s\t%s\n", n, $1, $2, $3, $4}' > "$fzf_data"

# Output
if [ "$json_mode" -eq 1 ]; then
  cat "$data_file"
elif [ "$pipe_mode" -eq 1 ]; then
  awk -F'\t' '{print $1}' "$fzf_data"
else
  while true; do
    selected=$(fzf --ansi --with-nth=1..4 < "$fzf_data")
    [ -n "$selected" ] || break
    url=$(echo "$selected" | awk -F'\t' '{print $2}')
    gh repo view --web "$url" 2>/dev/null || open "$url" 2>/dev/null || true
  done
fi
```

- [ ] **Step 3: Test full flow**

```bash
~/bin/ghs video ass -v -p 2>&1
~/bin/ghs -r video ^ass -v -p 2>&1
~/bin/ghs -r '^class$' -v -p 2>&1
```
Expected: README mode includes repos matching in README. Anchored terms filter correctly.

---

### Task 5: Self-review

- [ ] **Verify spec coverage:** anchored parsing (Task 1), `--match` in API (Task 2), awk anchored logic (Task 3), README fetch+cache+post-processing (Task 4), verbose output (built into Tasks 3-4), help text update (built into Task 1 flag parsing).
- [ ] **Placeholder scan:** No TBD/TODO/placeholder code in any task.
- [ ] **Consistency check:** term_types values (`substring`/`word-start`/`word-end`/`whole-word`) consistent across Tasks 1, 3, 4. Variable names match (`readme_mode`, `term_texts`, `term_types`, `terms`). `fetch_readme` returns lowercased text. README cache dir uses `$CACHE_DIR/readme`.
