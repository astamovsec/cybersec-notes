# OverTheWire Bandit: Level 12 → 13

## Objective
Extract the password for `bandit13` from a heavily compressed file (`data.txt`) stored as a hexdump in the home directory.

## Key Takeaways
- **Permissions & `/tmp`:** Because the home directory is read-only for `bandit12`, all work must be done inside a temporary folder in `/tmp/`. Using `cp` instead of `mv` avoids `Permission denied` errors when copying from restricted directories.
- **Reverting hexdumps:** `xxd -r` converts a text-based hexdump back into a raw binary file.
- **File inspection over extensions:** The `file` command reads magic bytes rather than trusting the filename extension, revealing the actual format at each layer.
- **Compression vs. Archiving:**
  - `gzip` and `bzip2` compress a single file in place, require the matching extension (`.gz` / `.bz2`), and remove the archive extension upon decompression (`-d`).
  - `tar` bundles files with their own names; extracting with `tar -xf` keeps the original archive alongside the newly extracted file.

## Workflow & Commands

1. **Create a workspace and copy the target file:**
   mkdir /tmp/elliotalderson
   cp data.txt /tmp/elliotalderson/
   cd /tmp/elliotalderson

2. **Convert the hexdump back to binary:**
   xxd -r data.txt file.txt
   file file.txt

3. **Decompress layer by layer:**
   Repeatedly inspect the current file with `file` and apply the matching utility until plain ASCII text is reached:
   - `gzip`: `mv <file> <file>.gz && gzip -d <file>.gz`
   - `bzip2`: `mv <file> <file>.bz2 && bzip2 -d <file>.bz2`
   - `tar`: `tar -xf <file>` (followed by `ls` to identify the newly extracted file)

   **Layer sequence:** `hexdump` → `gzip` → `bzip2` → `gzip` → `tar` → `tar` → `bzip2` → `tar` → `gzip` → `ASCII text`

4. **Read the final output:**
   cat data8

*(Note: Actual level passwords are intentionally omitted.)*
