# Project Fixes Log

This document tracks all issues encountered and fixes applied to get the project running.

## Environment Validation
- Checked Node.js version: **Missing**.
- checked NPM version: **Missing**.
- **Action:** Installing Node.js LTS via `winget`.
- **Note:** You MUST restart your terminal (or VSCode) after installation for `npm` to work.

## 1. Dependency Installation Issues

### Issue: Legacy Peer Dependencies
**Cause:** The project uses older React libraries (`react-scripts` v4) which have strict peer dependency requirements that conflict with newer NPM versions (v7+).
**Details:** `npm install` fails because modern NPM tries to automatically install peer dependencies, but finds version mismatches (e.g., React 17 vs React 18 expectations).
**Fix:**
- Ran `npm install --legacy-peer-deps` to bypass strict peer dependency matching.
- **Status:** In Progress.

### Issue: node-sass Compatibility (Anticipated)
**Cause:** `node-sass` is deprecated and requires specific Node.js versions. It usually fails to compile on Node 18+.
**Fix Implementation:**
- Valdiated `package.json` uses `sass` (Dart Sass) instead of `node-sass`, so no action needed.
- **Status:** Completed.

### Issue: Invalid Start Script
**Cause:** The `start` script used a pipe (`|`) to run the backend and frontend. This doesn't work correctly for parallel execution of persistent servers in many shells and often hangs the frontend start.
**Fix Implementation:**
- Installed `concurrently` package.
- Updated `package.json` start script to use `concurrently \"npm run app:pre\" \"npm run react-start\"`.
- **Status:** Completed.
