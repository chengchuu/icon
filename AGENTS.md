# Contributor guide

This repository stores static images for other websites. The checked-in image files are the assets consumers use; there is no application to install or start.

## Repository layout

```text
avatar/   JPEG avatars
base/     Shared images, such as the update placeholder
fav/      Favicons, touch icons, app icon variants, and social preview artwork
org/      Organization banners and logos
sizes/    Sample JPEGs named by pixel dimensions
startup/  Device launch images, not application startup code
tsj/      Numbered GIFs
```

## Entry points and asset flow

Start with [README.md](README.md) for public asset URLs and HTML examples. There is no executable entry point; consumers reference individual asset URLs.

When a consuming page loads, the browser reads an image's `src` or an icon link's `href` and requests that URL from the asset host. For example, the favicon link in the README maps `fav/logo-dark-circle-transparent-32x32.png` to `https://i.mazey.net/icon/fav/logo-dark-circle-transparent-32x32.png`. The browser uses the returned image directly; this repository has no runtime components that transform it.

## Configuration

- `.gitignore` excludes local files and common tool output. Its build and test directory entries do not indicate an active toolchain.
- `.vscode/settings.json` sets editor preferences, including LF line endings, a final newline, and trimming trailing whitespace. It does not configure asset delivery.

## Build and publishing

Add or edit the final image directly in its asset folder. This checkout has no package manifest, build step, automated test suite, CI workflow, or deployment configuration. The README shows where assets are served, but this checkout does not define how updates reach that host. Do not assume that a Git push publishes an image.

## Change and verify an asset

1. Put the image in the matching folder and follow its naming pattern. If the name includes `WIDTHxHEIGHT`, make sure it matches the image's pixel dimensions.
2. Preserve existing filenames and paths unless the URL change is intentional and coordinated with consumers. Update README examples if their paths, formats, or declared dimensions change.
3. Check the file type with `file` and open the image to verify its appearance and dimensions. After publication, load any changed public URL over HTTPS and confirm that it returns the intended image.
