# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A Hugo blog post (`index.md`) documenting how to backup data to AWS S3 Glacier Deep Archive. The post is a tutorial written in English. It is currently in **draft** status (`draft: true`).

The `attachments/` folder contains shell scripts created alongside the post. The workflow has two stages:

1. **Stage 1 — Archive & Split** (new): Archive source folders into ~100GB tar.gz chunks across two transit disks for transport to a machine with fast internet.
2. **Stage 2 — Upload to S3**: Upload the archives from transit disks to AWS S3 Glacier Deep Archive.

## Directory Structure

- `index.md` — Hugo blog post with frontmatter and tutorial content
- **Stage 1 scripts (archive to transit disks):**
  - `attachments/glacier_archive_split.sh` — Main archiving script: scans folders, builds ~100GB batches, compresses with pigz, verifies, generates manifests
  - `attachments/glacier_archive_status.sh` — Status checker for the archiving process
- **Stage 2 scripts (upload to S3):**
  - `attachments/glacier_upload.sh` — Resumable multipart upload: uploads archives from transit disks to S3 Glacier Deep Archive with per-part state tracking
  - `attachments/glacier_upload_dryrun.sh` — Interactive test script: tests multipart upload with a small archive (~25MB, 5MB parts)
  - `attachments/glacier_status.sh` — Status checker for multipart uploads (per-disk summary, in-progress parts, optional S3 check)
- `attachments/.archive_logs/` — Contains dry-run test logs
- `attachments/.claude/settings.local.json` — Claude Code permissions

## Stage 1: glacier_archive_split.sh

### Purpose
Archives data from a source HDD into ~100GB tar.gz chunks distributed across two transit disks of potentially different sizes. Uses `pigz -1` for fast parallel compression. All I/O is strictly sequential (one archive at a time, no parallel disk operations).

### Configuration (top of script)
```bash
SOURCE_DIR="/mnt/source_hdd/PhotosVideos"
TRANSIT_DISK_1="/mnt/sdd_transit"
TRANSIT_DISK_2="/mnt/sdc_transit"
MAX_ARCHIVE_SIZE=$((100 * 1024 * 1024 * 1024))  # 100GB
SPLIT_FOLDERS=("GoPro:GoPro")  # Large folders to split into subfolders
```

### SPLIT_FOLDERS feature
Folders listed in `SPLIT_FOLDERS` are expanded into their subfolders and batched separately with custom archive naming. Format: `"FolderName:ArchivePrefix"`. Example: GoPro subfolders become `GoPro_1.tar.gz`, `GoPro_2.tar.gz`, etc. Regular folders become `archive_001.tar.gz`, `archive_002.tar.gz`, etc.

### Flags
- `--dry-run` — Show plan and generate `archive_master_manifest_PREVIEW.txt` with full file maps
- `--yes` — Skip confirmation prompt (for background/nohup execution)
- `--cleanup` — Remove all archives, manifests, and state from transit disks

### Pipeline
1. Scan all top-level folders with `du -sb`, natural sort by name
2. Split configured folders (GoPro) into subfolders
3. Sequential batch filling: add folders in order until ~100GB, start new batch
4. Assign batches to disks based on available free space (greedy, largest-first)
5. For each archive sequentially: create with pigz → verify with `tar -tzf` → compute md5 → write manifest
6. Resume via `.archive_state/completed.txt` on each transit disk

### Output files (on each transit disk)
- `archive_NNN.tar.gz` / `GoPro_N.tar.gz` — The archives
- `archive_NNN.manifest.txt` — Per-archive manifest with file listing
- `archive_master_manifest.txt` — Single file with directory structure + full file map for every archive on that disk
- `.archive_state/completed.txt` — Completed archive names (for resume)
- `.archive_state/archive_NNN.log` — Per-archive operation log

### Master manifest format
Each archive entry includes:
- Archive metadata (size, md5, timestamp, compression time)
- Source folders with sizes
- **Directory structure** (directories only, prefixed with archive name)
- **Complete file/folder map** (all files, prefixed with archive name)

File paths are prefixed: `archive_003/20230715 Summer-Trip/IMG_001.JPG`

## Stage 2: glacier_upload.sh

### Purpose
Uploads pre-built archives from transit disks to S3 Glacier Deep Archive using the S3 multipart upload API. Each 100MB part is individually tracked for crash-safe resume.

### Configuration (top of script)
```bash
S3_BUCKET="your-bucket-name"    # Must be changed before use
S3_PREFIX="photo-video-archive"
STORAGE_CLASS="DEEP_ARCHIVE"
TRANSIT_DISK_1="/mnt/sdd_transit"
TRANSIT_DISK_2="/mnt/sdc_transit"
PART_SIZE=$((100 * 1024 * 1024))  # 100MB per part
```

### Flags
- `--dry-run` — Show upload plan, no API calls
- `--yes` — Skip confirmation prompt (for background/nohup execution)
- `--cleanup` — Abort incomplete S3 multipart uploads, clean local state files

### Pipeline per archive
1. Check `completed.txt` → skip if done
2. Initiate or resume S3 multipart upload (validate upload_id still alive)
3. Upload 100MB parts → write ETag to state file after each part
4. `complete-multipart-upload` (send all ETags)
5. Verify via `head-object` size match
6. Mark completed, delete state file, delete local archive

### State files (on each transit disk)
- `.upload_state/completed.txt` — Fully uploaded archive names
- `.upload_state/{archive}.upload` — Per-part state (upload_id, ETags)
- `.upload_state/upload_*.log` — Upload logs

### Two-level resume
- **Whole-archive**: completed.txt tracks fully uploaded archives
- **Per-part**: .upload state files track each 100MB part with immediate append
- After power outage: re-run script, loses at most ~100MB (one part)

### No jq dependency
S3 responses parsed with `--query '...' --output text`. JSON for complete-multipart-upload built with `awk`.

## Post Frontmatter Notes

- Cover image is set to `attachments/cover.png` but this file does not currently exist
- Tags: ai, aws, s3, backup, claudeCode, gemini
- The `relative: false` in cover config means Hugo won't resolve the path relative to the bundle — this may need to be `true` for page bundles
