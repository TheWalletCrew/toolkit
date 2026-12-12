---
name: media
applies: always
group: tenant
files: 
calls: twc_config_files_list
---

# Ruleset: Media & Public Assets

> Verifies that files in the `public/` folder meet size, count, type, naming, and dimension constraints before go-live.

## Rules

| ID | Name | Description | How to verify | Type |
|----|------|-------------|---------------|------|
| MED-1 | All media files are under 1 MB | No file in `public/` may exceed 1 048 576 bytes. Large assets hurt wallet loading performance. | Use `twc_config_files_list` with prefix `public/` and inspect the `size` field for each entry. When the entries carry no `size`, mark `BLOCKED` ("the file list returns no size"). Otherwise mark `FAILED` and report any file whose size exceeds 1 048 576 bytes. | automated |
| MED-2 | Public folder contains fewer than 20 files | The total number of files in `public/` must be less than 20 to avoid excessive pass-bundle bloat. | Use `twc_config_files_list` with prefix `public/` and count the files directly in `public/` (not in subfolders, which hold pass and theme assets). Mark `FAILED` if the count is 20 or more. | automated |
| MED-3 | Only image files are present in `/public` | Non-image assets (fonts, scripts, PDFs, etc.) must not be stored in `public/`. Allowed extensions: `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`. | Use `twc_config_files_list` with prefix `public/` and check each file's extension against the allowed list. Mark `FAILED` and report any file whose extension is not in that list. | automated |
| MED-4 | No SVG files in `/public` | SVG files can carry embedded scripts and must not be served as static assets. | Use `twc_config_files_list` with prefix `public/`, keeping the names that end in `.svg`. Mark `FAILED` if any results are returned. | automated |
| MED-5 | Filenames are URL-safe | Filenames must not contain spaces, accents, or special characters that require percent-encoding in URLs. | Use `twc_config_files_list` with prefix `public/` and check each filename for characters outside `[a-zA-Z0-9._-]`. Mark `FAILED` and report any non-conforming names. | automated |
| MED-6 | No duplicate or near-duplicate filenames | Files that differ only in casing (e.g. a logo and the same name with different capitals) cause unpredictable behaviour across case-sensitive CDNs. | Use `twc_config_files_list` with prefix `public/`, normalise all filenames to lowercase, and mark `FAILED` if any collisions exist. Report every collision. | automated |
