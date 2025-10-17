# docs_scraper

A tool to automatically scrape documentation web pages from a given URL, aggregate the content, and convert it to a single Markdown file. This project is helpful for offline reference, documentation auditing, or custom processing of technical docs.

## Features

-   Scrapes all internal documentation links from a given starting URL.
-   Converts the entire set of linked documentation pages into a single Markdown file.
-   Organizes fetched content in a structured local directory.

## Requirements

-   Python >= 3.12

### Dependencies

The following Python packages are required (see `pyproject.toml` for version constraints):

-   `beautifulsoup4` — For HTML parsing and link extraction from documentation pages.
-   `docling` — For converting web pages/documents to Markdown format.

All dependencies can be installed automatically (see Installation).

## Installation

Install dependencies using [uv](https://github.com/astral-sh/uv), `pip`, or another compatible tool:

```bash
uv pip install -r pyproject.toml
# or
pip install -r pyproject.toml
```

## Usage

The main interface is the CLI script. After installation, run:

```bash
python -m docs_scraper.main --url "https://docs.astral.sh/uv/" --path "astral_uv"
```

-   `--url`: Root documentation URL to begin scraping (default: `https://docs.astral.sh/uv/`).
-   `--path`: Output subdirectory and filename base (default: `astral_uv`).

The result will be a single Markdown file located at `docs/<path>/<path>.md`, containing all fetched documentation.

## Project Structure

-   `src/docs_scraper/main.py`: CLI entry point.
-   `src/docs_scraper/webscraper.py`: Collects all internal documentation links from the base URL.
-   `src/docs_scraper/markdown_converter.py`: Converts all discovered docs to Markdown and aggregates them.
-   `pyproject.toml`: Project metadata and dependency listing.

## Example

To scrape the Astral uv documentation (default):

```bash
python -m docs_scraper.main
```

The markdown result will be in `docs/astral_uv/astral_uv.md`.

## License

MIT License

