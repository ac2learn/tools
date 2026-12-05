# Tools

- `/docker`: Various Dockerfiles
- `/.github/workflows/reusable-*`: Reusable Workflows

## Container files Repository

This is a repo to hold various container files for images I create.

### TeX Live 2026

- Auto update **the 1st day in every month**
- Based on Debian **testing-slim** image
  - Not Debian latest image (Copy for texlive Official image base debian image)
- Platform: **amd64**
- Languages: **Chinese**, **English**
- Only support **LaTeX**, not ConTeXt

You can use command `docker pull ghcr.io/ac2learn/texlive:latest` to pull the latest version.

_Note_: If you wish to use the latest version of TeXLive **Official Image**, you can pull it by running `docker pull texlive/texlive:latest`.

### Typst

- Auto update **the 1st day in every month**
- Based on Debian **testing-slim** image
- Platform: **amd64**
- Fonts: **Noto fonts (Include CJK font)**, **TeX Gyre fonts**
- Languages: **Chinese**, **English**

You can use command `docker pull ghcr.io/ac2learn/typst:latest` to pull the latest version.

_Note_: If you wish to use the latest version of Typst **Official Image**, you can pull it by running `docker pull ghcr.io/typst/typst:latest`.

## Reusable Workflows
