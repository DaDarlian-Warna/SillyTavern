# PR: Clear embedded character book when world book association is removed

## Problem

When a user removes a world book association from a character card in the UI and saves,
the embedded `character_book` data in the PNG is not cleared. This causes the old world info
to persist in API responses and be served to the AI even after the user explicitly unlinked it.

The symptom appears as if there's a stubborn cache — the world info entries keep showing up
no matter how many times you unlink and re-save.

## Root Cause

In `src/endpoints/characters.js`, `charaFormatData()` function (line 567):

1. Starts by parsing the old `json_data` from the request body, which contains the old
   embedded `character_book` with all world info entries
2. When `data.world` is truthy (world book is linked), it processes and updates the
   `character_book` accordingly
3. **When `data.world` is falsy** (user unlinked the world), the old `character_book`
   from step 1 is **never removed** from `char`, so it gets written back to the PNG
   unchanged

## Fix

Added an `else` clause after the `if (data.world)` block to clear the embedded
`character_book` when the world association is removed:

```diff
     if (data.world) {
         try {
             const file = readWorldInfoFile(directories, data.world, false);
             if (file && file.originalData) {
                 _.set(char, 'data.character_book', file.originalData);
             }
             if (file && file.entries) {
                 _.set(char, 'data.character_book', convertWorldInfoToCharacterBook(data.world, file.entries));
             }
         } catch {
             console.warn(`Failed to read world info file: ${data.world}. Character book will not be available.`);
         }
+    } else {
+        // User removed the world book association - clear the embedded character book
+        _.unset(char, 'data.character_book');
     }
```

## Files Changed

- `src/endpoints/characters.js` — 3 lines added

## Testing

1. Link a world book to a character → save → verify `character_book` appears in API response
2. Unlink the world book → save → verify `character_book` is cleared from API response
3. Re-link a different world book → save → verify new entries appear correctly

## Branch

`fix/clear-character-book-on-world-unlink`
