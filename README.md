# BulkDL — Public Case Study

**Focus:** Browser-assisted download automation and concurrent transfer handling  
**Source code:** Private  
**Status:** Local-only, unfinished engineering prototype

## Overview

BulkDL is a browser-assisted batch downloader for lawful local workflows. It resolves user-supplied links through browser automation and downloads files concurrently with aria2c or an httpx fallback, with CLI and local dashboard interfaces.

## My contribution

This was a pre-existing BulkDL codebase. My work focused on resolver support, failure diagnosis, transfer fallback, launcher correction and verification tooling.

- Extended a Playwright resolver to support HTMX POST and HX-Redirect responses.
- Diagnosed transfer failures to invalid HTTP Content-Range responses and added targeted single-connection recovery with stale resume-metadata cleanup.
- Created an asynchronous FastAPI/WebSocket verification harness with safely stubbed downloads.
- Replaced machine-specific launchers with portable Python selection and loopback-safe dashboard defaults.

## Verified evidence

- **12/12 supplied links resolved** in one live resolver scenario; a sampled direct URL returned HTTP 200
- **12 resolutions and 12 deliberately stubbed downloads** completed with zero failures in the dashboard harness
- A later real job resolved **22/22 links** and reproduced three invalid-range transfer failures

Full end-to-end fallback recovery was not verified. No throughput, adoption or production-reliability claim is made.

## Lawful-use and production boundaries

Use only for content you own or are authorised to download. This showcase intentionally excludes host-specific instructions, private URLs and any access-control bypass material. Authentication, path/filename validation, XSS-safe rendering, persistent jobs, committed tests and CI remain future work.

## Confidentiality

Application source, direct URLs, private pastes, downloaded content, caches and verification scripts containing private links remain private. No open-source licence is granted.
