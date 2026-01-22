# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Build and Run
```bash
# Build release binary (optimized)
cargo build --release
# Binary location: target/release/sanity-log-explorer

# Build and run in debug mode
cargo build
cargo run -- <path-to-log.ndjson>

# Run with sample data
./target/release/sanity-log-explorer 1umn9qeh-2026-01-15-2026-01-22.ndjson
```

### Development
```bash
# Check code without building
cargo check

# Run clippy for linting
cargo clippy

# Format code
cargo fmt

# Run tests (if any exist)
cargo test
```

## Architecture

This is a terminal UI application for analyzing Sanity request logs, built with Rust and the ratatui TUI framework.

### Core Structure

**Single-file architecture** (`src/main.rs`):
- **Data Model**: `PathStats` aggregates metrics per URL path from NDJSON logs
- **Display Layer**: `DisplayRow` represents items shown in the UI (can be individual paths or grouped by type)
- **App State**: `App` manages UI state, sorting, view modes, and user interactions
- **View Modes**:
  - `Path`: Shows individual asset paths with their metrics
  - `Type`: Groups assets by type (Images, Files, Queries, Other) with extension breakdowns

### Data Flow

1. **Log Parsing** (`load_stats`):
   - Reads NDJSON file line by line
   - Extracts `body.url`, `body.requestSize`, `body.responseSize`
   - Aggregates metrics by URL path

2. **View Building** (`build_display_rows`):
   - Transforms raw `PathStats` into `DisplayRow` items based on current view mode
   - Applies sorting (by ID, extension, requests, size, or bandwidth)
   - For Type view: Creates hierarchical display with type groups and extension sub-items

3. **UI Rendering** (`render`):
   - Uses ratatui widgets (Table, Tabs, Paragraph)
   - Calculates visible range for large datasets
   - Shows totals row at bottom of table
   - Handles help popup overlay

### Key Patterns

**Asset Detection**: The app recognizes Sanity URL patterns:
- Images: `/images/:projectId/:dataset/:id-:dimensions.:ext`
- Files: `/files/:projectId/:dataset/:id.:ext`
- Queries: `/:version/data/query/:dataset`

**Responsive Layout**: Column widths and visible rows adjust based on terminal size using `id_column_width` and `visible_row_count` calculations.

**Event Handling**: Keyboard input processed in `handle_key` with immediate UI updates through `rebuild_view` when changing sort or view modes.