# v1.5.4 Frontend Backup Manifest

## Purpose

This backup captures the current frontend/workbench presentation layer after the v1.5.3 working state, and defines this backup line as the next frontend backup version: v1.5.4.

## Version Definition

- previous visible workbench base version: v1.5.3
- backup version defined now: v1.5.4
- source version file: frontend/workbench/version.json
- source entry: frontend/workbench/index.html
- backup date: 20260606

## Backup Boundary

Included:

- frontend/*.html
- frontend/*.css
- frontend/clean-shell.js if present
- frontend/workbench/**

Not changed by this backup:

- Existing frontend runtime files
- Backend runtime
- Provider credential logic
- Memory / Feishu / database / export / scoring capabilities
- Version metadata in frontend/workbench/version.json

## Archive

$zipRel

## SHA256

$sha

## ZIP_ENTRY_COUNT

$entryCount

## Notes

This archive is a rollback and review package for the current frontend state. It only creates backup artifacts under docs/audit_packages.
