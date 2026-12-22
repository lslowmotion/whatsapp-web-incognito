# Upstream Merge Notes (tomer8007)

This file documents what **must not be changed** when pulling new changes from the
tomer upstream (`origin` → `https://github.com/tomer8007/whatsapp-web-incognito.git`)
into this fork (`lslowmotion`).

The goal is to prevent regressions that have already bitten us once. When merging,
review the items below and keep the local versions where noted.

---

## 1. `manifest.json` — keep local modifications

Tomer's upstream `manifest.json` differs from ours. **Do not take tomer's version
wholesale.** Preserve these local fields:

- **`version`** — keep our own versioning (do not blindly adopt tomer's bump).
- **`background.scripts`** — keep the `"scripts": ["background.js"]` entry alongside
  `service_worker`. Tomer removed it; we keep it for Firefox compatibility.
- **`browser_specific_settings.gecko`** — keep the gecko block:
  - `id`
  - `strict_min_version`
  - `data_collection_permissions`

When merging, apply tomer's changes to the other files but **exclude `manifest.json`**
(or re-apply our local fields after the merge).

---

## 2. `core/parsing/protobuf/WAProto.js` and `core/parsing/protobuf/WhisperTextProtocol.js` — keep UTF-8/ASCII encoding

Tomer's updated protobuf bundles were once committed in **UTF-16 LE encoding**
(with a `fffe` byte-order mark). UTF-16 `.js` files are **not valid JavaScript** and
fail validation.

**Before accepting tomer's protobuf bundles, verify the encoding.** The first bytes
must be plain ASCII/UTF-8 (e.g. `27 75 73 65` = `'use`), **not** `fffe`.

Check with:

```sh
git show origin/master:core/parsing/protobuf/WAProto.js | head -c 8 | xxd
```

- If the output starts with `fffe`, the file is UTF-16 and will break validation.
  **Do not merge it.** Keep the previous UTF-8/ASCII version instead.
- If it starts with `27 75 73 65` (`'use`), the encoding is fine.

The protobuf *content* is otherwise the same; only the encoding was broken in tomer's
copies. If tomer's bundle is genuinely newer and valid, you may take it — but always
confirm the encoding first.

---

## 3. General merge workflow

1. `git fetch origin`
2. Review the changed files: `git diff --stat HEAD origin/master`
3. Check `manifest.json` and the protobuf files against the rules above.
4. Apply tomer's changes to all other files, keeping the local versions of the
   protected files:
   ```sh
   git checkout origin/master -- <other changed files...>
   ```
   (do **not** include `manifest.json` or the protobuf files unless verified)
5. Commit and push to `lslowmotion`:
   ```sh
   git push lslowmotion master
   ```

---

## History / reference

- `b2cd0cc` — picked tomer upstream changes, kept local `manifest.json`.
- `ed6b632` — bumped version to 3.0.0, kept local gecko settings and `scripts` entry.
- `af20aab` — reverted protobuf bundles to UTF-8/ASCII versions that pass validation
  (tomer's copies were UTF-16 LE and errored).