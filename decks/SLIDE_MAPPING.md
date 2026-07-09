# Slide Number Mapping System

## Overview

The presentation pipeline uses a **slide number mapping system** to ensure video narration stays synchronized with slides. This is necessary because markdown slides don't map 1:1 to HTML sections in the Reveal.js presentation.

## The Problem

When `md_to_revealjs.py` converts markdown slides to HTML:
- **Content slides without figures** → 1 HTML section
- **Content slides with figures** → 2 HTML sections (main slide + zoom companion)
- **Section slides with figures** → 2 HTML sections (main slide + zoom companion)

This means:
- Markdown Slide 1 → HTML index 0 (if it has a figure, also index 1 for zoom)
- Markdown Slide 2 → HTML index 2 (no figure, single section)
- Markdown Slide 3 → HTML index 3 (if it has a figure, also index 4 for zoom)
- etc.

Without a mapping, the video builder would use naive `slide_number - 1` calculation, causing slides to be out of sync with narration.

## The Solution

### 1. HTML Generation (`md_to_revealjs.py`)

When building the HTML presentation, the script:
- Adds `data-markdown-slide="N"` attribute to every `<section>` tag
- Tracks the mapping of markdown slide numbers → HTML section indices
- Exports `presentation_slide_mapping.json` alongside the HTML file

**Example HTML:**
```html
<section data-markdown-slide="1" data-background-color="#1a1a2e" class="slide-content-with-figure" data-auto-animate>
  <!-- Main slide content -->
</section>

<section data-markdown-slide="1" data-background-color="#1a1a2e" class="slide-figure-zoom" data-auto-animate>
  <!-- Zoom companion slide -->
</section>

<section data-markdown-slide="2" data-background-color="#1a1a2e" class="slide-content">
  <!-- Next slide -->
</section>
```

**Example mapping JSON:**
```json
{
  "1": 0,
  "2": 2,
  "3": 3,
  "4": 5,
  "5": 7
}
```

### 2. Video Generation (`build_presenter_video.py`)

When capturing slide screenshots, the script:
- Loads the `*_slide_mapping.json` file from the same directory as the HTML
- Uses the mapping to convert markdown slide numbers to HTML indices
- Navigates to the correct HTML section using `#/{html_index}`

**Before (broken):**
```python
slide_hash = max(entry.slide_number - 1, 0)  # Naive: assumes 1:1 mapping
url = f"{html_url}#/{slide_hash}"
```

**After (fixed):**
```python
# Load mapping: {"1": 0, "2": 2, "3": 3, "4": 5, ...}
slide_mapping = load_slide_mapping_json()

# Use mapping to get correct HTML index
slide_hash = slide_mapping[entry.slide_number]
url = f"{html_url}#/{slide_hash}"
```

## File Locations

For each presentation directory (e.g., `conferences/neurips2025/decks/01_tools_and_open_source/`):

- **Input:** `5_draft_slides_with_images.md` (markdown slides)
- **Output 1:** `presentation.html` (Reveal.js HTML with `data-markdown-slide` attributes)
- **Output 2:** `presentation_slide_mapping.json` (slide number mapping)

## Usage

### Regenerating a Presentation

```bash
python3 scripts/presentations/md_to_revealjs.py \
  -i conferences/neurips2025/decks/01_tools_and_open_source/5_draft_slides_with_images.md \
  -o conferences/neurips2025/decks/01_tools_and_open_source/presentation.html
```

This automatically creates both `presentation.html` and `presentation_slide_mapping.json`.

### Building a Video

```bash
python3 scripts/presentations/build_presenter_video.py \
  --script-md conferences/neurips2025/decks/01_tools_and_open_source/6_presenter_script.md \
  --slides-html conferences/neurips2025/decks/01_tools_and_open_source/presentation.html
```

The script automatically loads `presentation_slide_mapping.json` to ensure correct slide sync.

## Verification

To verify the mapping is working correctly:

```bash
# Check the mapping file exists
ls conferences/neurips2025/decks/01_tools_and_open_source/presentation_slide_mapping.json

# View the mapping
cat conferences/neurips2025/decks/01_tools_and_open_source/presentation_slide_mapping.json

# Count HTML sections
grep -c '<section' conferences/neurips2025/decks/01_tools_and_open_source/presentation.html

# Count markdown slides
grep -c '^## Slide' conferences/neurips2025/decks/01_tools_and_open_source/5_draft_slides_with_images.md

# Check data-markdown-slide attributes
grep 'data-markdown-slide=' conferences/neurips2025/decks/01_tools_and_open_source/presentation.html | head -10
```

## Notes

- The mapping JSON uses **string keys** (e.g., `"1"`, `"2"`) but the video builder converts them to integers
- Both the main slide and its zoom companion share the same `data-markdown-slide` value
- The mapping is automatically regenerated whenever the HTML is rebuilt
- PDFs are unaffected by the metadata attributes (they're non-visual)
- If the mapping JSON is missing, the video builder falls back to naive calculation with a warning

## Implementation Date

- **Implemented:** 2026-02-15
- **Scripts modified:**
  - `scripts/presentations/md_to_revealjs.py`
  - `scripts/presentations/build_presenter_video.py`
- **Presentations regenerated:** All 22 presentations (topics 01-20 + executive_summary + master_presentation)
