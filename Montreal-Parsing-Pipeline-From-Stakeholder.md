# Montreal CCU Documents Transformation Pipeline

This document is the Stakeholder's existing pipeline for the Montreal Municipality and is not part of PermitParser. This is provided for reference only.

## Overview

This pipeline transforms raw PDF pages from Montreal City Council documents into structured, analyzable datasets. It processes two types of documents:
- **ODJ (Ordre du jour)**: Meeting agendas with detailed dossiers
- **PV (Procès-verbal)**: Meeting minutes with resolutions

The transformation occurs in three stages: **Source → Staging → Intermediate**

---

## Pipeline Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    SOURCE LAYER                              │
│             documents_staging.pages                          │
│                                                              │
│  Raw PDF pages extracted with pymupdf4llm                    │
│  • Text content (markdown & plain text)                      │
│  • Images with metadata                                      │
│  • Tables with bounding boxes                                │
│  • Metadata (PDF properties)                                 │
│  • TOC items (table of contents)                             │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────┐
│                  STAGING LAYER                               │
│           staging.documents.montreal_ccu                     │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 1. pages_montreal_ccu_clean                            │  │
│  │    • Clean & normalize text                            │  │
│  │    • Join with documents metadata                      │  │
│  │    • Calculate content metrics                         │  │
│  │    Output: Cleaned pages for all document types        │  │
│  └──────────────────┬─────────────────────────────────────┘  │
│                     │                                        │
│                     ├───────────────┬────────────────────────┤
│                     │               │                        │
│                     ▼               ▼                        │
│  ┌──────────────────────────┐  ┌────────────────────────┐    │
│  │ 2a. (ODJ Processing)     │  │ 2b. (PV Processing)    │    │
│  │                          │  │                        │    │
│  │ pages_montreal_ccu_      │  │ (Processed directly    │    │
│  │ odj_extract_metadata     │  │  in intermediate)      │    │
│  │                          │  │                        │    │
│  │ • Extract dossier IDs    │  │                        │    │
│  │ • Propagate metadata     │  │                        │    │
│  │ • Group pages            │  │                        │    │
│  │ • Clean markdown         │  │                        │    │
│  │ • Detect sections        │  │                        │    │
│  └──────────────────────────┘  └────────────────────────┘    │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────┐
│              INTERMEDIATE LAYER                              │
│         intermediate.documents.montreal_ccu                  │
│                                                              │
│  ┌─────────────────────────┐  ┌─────────────────────────┐    │
│  │ ODJ PIPELINE            │  │ PV PIPELINE             │    │
│  │                         │  │                         │    │
│  │ 1. montreal_ccu_odj_    │  │ 1. montreal_ccu_pv_     │    │
│  │    dossiers_aggregated  │  │    pages_aggregated     │    │
│  │    • Aggregate pages    │  │    • Aggregate pages    │    │
│  │    • Calculate metrics  │  │      by document        │    │
│  │    • Flag construction  │  │    • Detect instance    │    │
│  │                         │  │                         │    │
│  │ 2. montreal_ccu_odj_    │  │ 2. montreal_ccu_pv_     │    │
│  │    dossiers_sections    │  │    resolutions          │    │
│  │    • Extract H2/H3      │  │    • Extract resolution │    │
│  │      sections           │  │      IDs & bodies       │    │
│  │    • Structure content  │  │    • Link to dossiers   │    │
│  └─────────────────────────┘  └─────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

---

## Detailed Transformation Steps

### Stage 1: Source Layer
**Table**: `documents_staging.pages`

Raw data from PDF extraction. Each row represents a single page.

**Key Fields**:
- `document_path`: GCS path to source PDF
- `page`: Page number (1-indexed)
- `text`: Markdown-formatted text
- `text_no_markdown`: Plain text
- `images[]`: Array of image metadata
- `tables[]`: Array of table metadata
- `toc_items[]`: Table of contents entries
- `metadata`: PDF metadata (author, dates, etc.)

---

### Stage 2: Staging Layer

#### 2.1 Common Processing: `pages_montreal_ccu_clean`

**Purpose**: Clean and enrich pages with document metadata

**Transformations**:
1. **Text Cleaning**
   ```sql
   clean_string('text') AS text
   normalize_whitespaces(clean_markdown(clean_string('text'))) AS text_no_markdown
   ```

2. **Document Metadata Join**
   - Joins pages with `documents.documents` table
   - Filters for `scraper = 'montreal_minutes'`
   - Adds: `document_date`, `source_url`, `municipality`, `document_type`

3. **Content Metrics**
   ```sql
   LENGTH(text) AS text_length
   ARRAY_LENGTH(images) AS image_count
   ARRAY_LENGTH(tables) AS table_count
   ```

**Output**: One row per page with cleaned content and metadata

---

#### 2.2a ODJ Processing: `pages_montreal_ccu_odj_extract_metadata`

**Purpose**: Extract dossier structure from agenda documents

**Key Algorithms**:

##### Pattern Extraction

Extracts dossier ID, part type ("Recommandation", "Sommaire décisionnel", etc.) and agenda item index (e.g. "CA: 01.01").

##### Forward-Fill Propagation
Uses window functions to propagate dossier metadata across pages.

##### Reset Group Detection
Creates boundaries when:
- A new dossier ID appears
- A TOC item indicates a new section at the same or higher level

##### Unique ID Generation

Generates unique ID to identify dossier instances, by document and part type.

##### Markdown Hierarchy Normalization
Standardizes markdown headers:
- Level 1 (#): Dossier part types (SOMMAIRE, RECOMMANDATION, etc.)
- Level 2 (##): Content sections (IDENTIFICATION, CONTENU, VALIDATION)
- Level 3 (###): Subsections (DESCRIPTION, JUSTIFICATION, etc.)

**Construction Keyword Detection**:
```sql
-- General construction keywords
REGEXP_CONTAINS(text, r"(construction|batiment|travaux|renovation|demolition|agrandissement)")

-- PPCMOI/PIIA keywords (special permits)
REGEXP_CONTAINS(text, r"(ppcmoi|piia|projets? particuliers?)")

-- Public construction projects
REGEXP_CONTAINS(text, r"(?i)(seao|appel d'offres public)")
```

**Output Fields**:
- `dossier_id`: 10-digit dossier identifier
- `dossier_group_id`: Unique hash for this dossier instance
- `dossier_part_group_id`: Unique hash for this dossier part
- `dossier_part_type`: Type of section (sommaire, recommandation, etc.)
- `agenda_item_index`: Meeting agenda item number (e.g., "40.01")
- `dossier_sequence_in_document`: Order of appearance
- `dossier_part_sequence_in_dossier`: Part order within dossier
- `attachment_sequence_in_dossier`: Attachment order
- `text_markdown`: Normalized markdown with proper headers
- Construction flags

---

#### 2.2b PV Processing

**Note**: Meeting minutes (PV) are processed directly at the intermediate layer. They skip additional staging because they don't require page-level metadata extraction—aggregation happens first.

---

### Stage 3: Intermediate Layer

#### 3.1a ODJ: `montreal_ccu_odj_dossiers_aggregated`

**Purpose**: Aggregate pages into complete dossier parts with metrics

**Aggregation** (by `dossier_group_id`, `dossier_part_group_id`):

**Construction Classification**:
```sql
(
  (contains_construction_keywords OR contains_ppcmoi_piia_keywords)
  AND NOT contains_public_construction_project_keywords
) AS is_construction_related
```

**Output**: One row per dossier part (e.g., one row for "Sommaire", one for "Recommandation", etc.)

---

#### 3.1b ODJ: `montreal_ccu_odj_dossiers_sections`

**Purpose**: Parse structured sections from markdown hierarchy

**Section Extraction**:
1. Split on Level 2 headers (`## SECTION`)
2. For each section, split on Level 3 headers (`### SUBSECTION`)
3. Store as nested array structure

**Output Structure**:
```json
{
  "dossier_id": "1234567890",
  "sections": [
    {
      "title": "IDENTIFICATION",
      "subsections": []
    },
    {
      "title": "CONTENU",
      "subsections": [
        {"title": "DESCRIPTION", "text": "..."},
        {"title": "JUSTIFICATION", "text": "..."}
      ]
    }
  ]
}
```

---

#### 3.2a PV: `montreal_ccu_pv_pages_aggregated`

**Purpose**: Aggregate all pages of a meeting minutes document

**Output**: One row per meeting minutes document

---

#### 3.2b PV: `montreal_ccu_pv_resolutions`

**Purpose**: Extract individual resolutions from meeting minutes

**Algorithm** (Multi-step):

1. **Extract Resolution IDs**
  E.g. `CA24 56 129`

2. **Find Consecutive Groups**
   Uses "gaps and islands" technique to find the longest consecutive sequence:

3. **Build Split Pattern**

4. **Insert Delimiters**

5. **Split and Zip**

6. **Extract Dossier Links**

**Output**: One row per resolution with linked dossier information

---

## Data Quality & Edge Cases

### Incremental Processing

All models support incremental materialization:

```sql
{% if is_incremental() %}
  WHERE loaded_at > (SELECT MAX(loaded_at) FROM {{ this }})
{% endif %}
```

**Behavior**:
- Initial run: Process all data
- Subsequent runs: Only process new/updated pages
- Dossiers are **fully reprocessed** if any of their pages changed

---

### Handling Missing Data

| Scenario | Handling |
|----------|----------|
| Missing dossier ID | Pages are excluded from aggregation (`WHERE dossier_id IS NOT NULL`) |
| Missing document metadata | Left join allows nulls; filtering happens at intermediate layer |
| Empty sections | Filtered out with `WHERE TRIM(text) IS NOT NULL AND TRIM(text) != 'N/A'` |
| No resolutions found | Document still exists in `pv_pages_aggregated`; just won't have entries in `pv_resolutions` |

---

### TOC-Based Propagation

The pipeline uses TOC items to detect section boundaries:

```sql
-- Reset propagation when encountering TOC item at same/higher level
CASE 
  WHEN toc_level IS NOT NULL 
    AND toc_level <= current_propagated_level
  THEN 1  -- Start new propagation group
  ELSE 0
END
```

This prevents dossier metadata from bleeding across unrelated sections.

---

## Performance Optimization

### Partitioning
All models are partitioned by `loaded_at` (daily):
```sql
partition_by = {
  'field': 'loaded_at',
  'data_type': 'timestamp',
  'granularity': 'day'
}
```

### Clustering

**Staging**:
```sql
cluster_by = ['document_path', 'page']
```

**Intermediate**:
```sql
cluster_by = [
  'is_construction_related',
  'dossier_id',
  'dossier_group_id'
]
```

This optimizes queries filtering by construction status and dossier lookups.

---

## Key Metrics

### ODJ Pipeline

**Input**: ~20,000+ pages from agenda PDFs
**Output**: 
- ~5,000+ dossier parts (aggregated)
- ~2,000+ dossier sections (structured)

**Compression Ratio**: ~4:1 (pages to dossier parts)

### PV Pipeline

**Input**: ~5,000+ pages from minutes PDFs
**Output**:
- ~500+ meeting minutes documents
- ~10,000+ individual resolutions

**Extraction Rate**: ~20 resolutions per meeting on average

---

## Usage Examples

### Query All Construction-Related Dossiers

```sql
SELECT 
  dossier_id,
  dossier_part_type,
  agenda_item_index,
  pages_with_construction_keywords,
  total_images
FROM `intermediate.documents.montreal_ccu.montreal_ccu_odj_dossiers_aggregated`
WHERE is_construction_related = TRUE
ORDER BY document_date DESC
```

### Get Structured Sections for a Dossier

```sql
SELECT 
  dossier_id,
  section.title,
  subsection.title AS subsection_title,
  subsection.text
FROM `intermediate.documents.montreal_ccu.montreal_ccu_odj_dossiers_sections`,
UNNEST(sections) AS section,
UNNEST(section.subsections) AS subsection
WHERE dossier_id = '1234567890'
```

### Link Resolutions to Dossiers

```sql
SELECT 
  r.resolution_id,
  r.resolution_body,
  d.dossier_id,
  d.full_text_markdown
FROM `intermediate.documents.montreal_ccu.montreal_ccu_pv_resolutions` r
LEFT JOIN `intermediate.documents.montreal_ccu.montreal_ccu_odj_dossiers_aggregated` d
  ON r.potential_dossier_id = d.dossier_id
WHERE r.contains_construction_keywords = TRUE
```

---

## Dependencies

### dbt Macros Used
- `clean_string()`: Removes null bytes, normalizes Unicode
- `clean_markdown()`: Strips markdown formatting
- `normalize_whitespaces()`: Collapses multiple spaces
- `normalize_characters()`: Normalizes French accents

### External Tables
- `documents_staging.pages`: Source PDF pages
- `documents.documents`: Document metadata registry
