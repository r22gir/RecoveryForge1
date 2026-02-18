# RecoveryForge System Architecture

**Version**: 1.0  
**Last Updated**: February 2026

---

## Table of Contents

1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Module Dependency Map](#module-dependency-map)
4. [Recovery Pipeline Flow](#recovery-pipeline-flow)
5. [Database Schema](#database-schema)
6. [Data Flow Diagrams](#data-flow-diagrams)
7. [Component Specifications](#component-specifications)

---

## Overview

RecoveryForge is built on a modular architecture that separates concerns across distinct layers:

- **Core Layer**: Recovery engines and orchestration
- **Intelligence Layer**: AI/ML analysis and classification
- **Data Layer**: Database, deduplication, indexing
- **Presentation Layer**: PyQt6 GUI
- **Integration Layer**: External tool interfaces (TSK, PhotoRec, Scalpel, Tesseract)

### Design Principles

1. **Modularity**: Each feature is self-contained with minimal dependencies
2. **Graceful Degradation**: Missing dependencies don't crash the application
3. **CPU-First**: GPU acceleration is optional, not required
4. **Read-Only**: Never modify source drive (recovery is non-destructive)
5. **Streaming**: Process large datasets without loading into memory
6. **Async GUI**: Heavy processing in background threads (QThread)

---

## System Architecture

```
┌────────────────────────────────────────────────────────────────────┐
│                         GUI Layer (PyQt6)                          │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────────────┐  │
│  │Dashboard │ File     │ Image    │ Search   │ Recovery         │  │
│  │          │ Browser  │ Browser  │ Bar      │ Wizard           │  │
│  └──────────┴──────────┴──────────┴──────────┴──────────────────┘  │
└────────────────────────────────┬───────────────────────────────────┘
                                 │ QThread Communication
┌────────────────────────────────▼───────────────────────────────────┐
│                      Application Controller                        │
│                         (src/main.py)                              │
└────────────┬───────────────────────────────────┬───────────────────┘
             │                                   │
    ┌────────▼────────┐                 ┌────────▼────────┐
    │  Core Recovery  │                 │   Intelligence  │
    │     Engine      │                 │     Layer       │
    └────────┬────────┘                 └────────┬────────┘
             │                                   │
    ┌────────▼────────────────┐         ┌───────▼──────────────┐
    │ Scanner Orchestrator    │         │ AI Classifier        │
    │  - TSK Engine           │         │ Image Analyzer       │
    │  - PhotoRec Engine      │         │ OCR Engine           │
    │  - Scalpel Engine       │         │ Anomaly Detector     │
    │  - Recovery Pipeline    │         │ Predictive Analysis  │
    └────────┬────────────────┘         └───────┬──────────────┘
             │                                   │
             └───────────────┬───────────────────┘
                             │
                    ┌────────▼────────┐
                    │  Data Layer     │
                    │  - Recovery DB  │
                    │  - Image DB     │
                    │  - Audit Log    │
                    │  - Search Index │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  File System    │
                    │  - Source Drive │
                    │  - Output Dir   │
                    │  - Temp Cache   │
                    └─────────────────┘
```

---

## Module Dependency Map

```
main.py
  ├─> config.py (global configuration)
  ├─> gui/app.py (main application window)
  │    ├─> gui/theme.py
  │    ├─> gui/dashboard.py
  │    ├─> gui/file_browser.py
  │    ├─> gui/image_browser.py
  │    └─> gui/* (other GUI modules)
  │
  └─> core/scanner.py (unified scanner)
       ├─> core/tsk_engine.py
       ├─> core/photorec_engine.py
       ├─> core/scalpel_engine.py
       ├─> core/recovery_engine.py
       │    ├─> dedup/dedup_manager.py
       │    │    ├─> dedup/hash_engine.py
       │    │    └─> dedup/chunker.py
       │    │
       │    ├─> ai/classifier.py
       │    ├─> ai/ocr_engine.py
       │    │
       │    ├─> image/image_tags.py
       │    ├─> image/image_analyzer.py
       │    ├─> image/categorizer.py
       │    │
       │    ├─> validation/integrity.py
       │    ├─> validation/quality_scorer.py
       │    │
       │    └─> organization/smart_organizer.py
       │         ├─> organization/folder_tree.py
       │         └─> organization/name_reconstructor.py
       │
       ├─> database/recovery_db.py
       ├─> database/audit_log.py
       │
       └─> reporting/report_generator.py
```

**Key Dependencies**:
- `core/scanner.py` orchestrates all recovery engines
- `core/recovery_engine.py` orchestrates post-recovery processing
- `database/recovery_db.py` is used by almost all modules for data persistence
- GUI modules communicate via Qt signals/slots

---

## Recovery Pipeline Flow

### Phase 1: Initial Scan

```
[User Input]
    ↓
┌───────────────────────┐
│ Select Source Drive   │ → /dev/sda1, disk.img, etc.
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Configure Options     │ → Enable TSK/PhotoRec/Scalpel, AI features
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Start Recovery        │ → Click "Start Recovery" button
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Drive Health Check    │ → SMART analysis, bad sector detection
│ (health/smart_monitor)│
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Create Database       │ → SQLite recovery database
│ (database/recovery_db)│
└──────────┬────────────┘
           ↓
     [Scanner Start]
```

### Phase 2: TSK Recovery

```
┌───────────────────────┐
│ TSK Engine Start      │
│ (core/tsk_engine)     │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Filesystem Analysis   │ → Parse inodes, directory entries, metadata
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Deleted File Detection│ → Find deleted but recoverable files
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ File Extraction       │ → Copy files to output directory
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Record to Database    │ → Store file paths, metadata, source=TSK
└──────────┬────────────┘
           ↓
   [TSK Complete]
```

### Phase 3: PhotoRec Recovery

```
┌───────────────────────┐
│ PhotoRec Engine Start │
│ (core/photorec_engine)│
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Sector Mapping        │ → Map sectors already recovered by TSK
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Signature Scanning    │ → Scan remaining sectors for file signatures
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ File Carving          │ → Extract files based on header/footer patterns
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Record to Database    │ → Store files, source=PhotoRec
└──────────┬────────────┘
           ↓
  [PhotoRec Complete]
```

### Phase 4: Scalpel Recovery

```
┌───────────────────────┐
│ Scalpel Engine Start  │
│ (core/scalpel_engine) │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Custom Signatures     │ → Load user-defined file signatures
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Deep Carving          │ → Scan remaining sectors with custom patterns
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Fragment Assembly     │ → Attempt to reassemble fragmented files
│ (core/fragment_       │
│  assembler)           │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Record to Database    │ → Store files, source=Scalpel
└──────────┬────────────┘
           ↓
   [Scalpel Complete]
```

### Phase 5: Deduplication

```
┌───────────────────────┐
│ Hash Generation       │ → SHA-256 for all recovered files
│ (dedup/hash_engine)   │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Exact Match Detection │ → Find files with identical SHA-256
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Fuzzy Hash Generation │ → ssdeep for near-duplicate detection
│ (dedup/hash_engine)   │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Near-Duplicate        │ → Find similar files via ssdeep comparison
│ Detection             │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Quality Scoring       │ → Score each duplicate version (0-100)
│ (validation/quality_  │
│  scorer)              │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Keep Best Version     │ → Delete lower-quality duplicates
│ (dedup/dedup_manager) │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Update Database       │ → Mark duplicates, update stats
└──────────┬────────────┘
           ↓
  [Deduplication Complete]
```

### Phase 6: AI Analysis

```
┌───────────────────────┐
│ File Type Detection   │ → Magic number + extension analysis
│ (core/file_analyzer)  │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ AI Classification     │ → PyTorch/scikit-learn file categorization
│ (ai/classifier)       │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Is Image?             │
└──────────┬────────────┘
           │
         Yes│            No
           │             └──> [Skip Image Analysis]
           ↓
┌───────────────────────┐
│ EXIF/IPTC/XMP Extract │ → Metadata extraction
│ (image/image_tags)    │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ GPS Reverse Geocoding │ → Lat/Lon → Location name
│ (image/image_tags)    │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ YOLOv8 Object         │ → Detect people, objects, animals
│ Detection             │
│ (image/image_analyzer)│
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Scene Recognition     │ → Indoor/outdoor, beach, office, etc.
│ (image/image_analyzer)│
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Face Detection        │ → Count faces (privacy-focused)
│ (image/image_analyzer)│
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Color Palette         │ → Extract dominant colors
│ Extraction            │
│ (image/color_analyzer)│
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Quality Scoring       │ → Blur, resolution, exposure analysis
│ (image/image_analyzer)│
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Smart Categorization  │ → Auto-categorize by content
│ (image/categorizer)   │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Store in Image DB     │ → SQLite with FTS5 index
│ (image/image_db)      │
└──────────┬────────────┘
           ↓
     [AI Analysis Complete]
```

### Phase 7: OCR (Text Extraction)

```
┌───────────────────────┐
│ Has Text Content?     │ → Check if file likely contains text
└──────────┬────────────┘
           │
         Yes│            No
           │             └──> [Skip OCR]
           ↓
┌───────────────────────┐
│ Tesseract OCR         │ → Extract text from images/PDFs
│ (ai/ocr_engine)       │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Store Extracted Text  │ → Add to FTS5 search index
│ (database/recovery_db)│
└──────────┬────────────┘
           ↓
     [OCR Complete]
```

### Phase 8: Validation

```
┌───────────────────────┐
│ File Integrity Check  │ → Magic number validation, header check
│ (validation/integrity)│
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Corruption Detection  │ → Identify corrupted files
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Repair Attempt        │ → Try to repair corrupted files
│ (validation/repair)   │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Quality Scoring       │ → 0-100 score for recovery quality
│ (validation/quality_  │
│  scorer)              │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Update Database       │ → Store validation results
└──────────┬────────────┘
           ↓
   [Validation Complete]
```

### Phase 9: Organization

```
┌───────────────────────┐
│ Folder Tree           │ → Reconstruct original directory structure
│ Reconstruction        │
│ (organization/folder_ │
│  tree)                │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Filename              │ → AI-based filename recovery
│ Reconstruction        │
│ (organization/name_   │
│  reconstructor)       │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Smart Organization    │ → Auto-organize by type/date/tags/quality
│ (organization/smart_  │
│  organizer)           │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Conflict Resolution   │ → Handle multi-version files
│ (organization/        │
│  conflict_resolver)   │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Move Files to Final   │ → Organize into output directory
│ Locations             │
└──────────┬────────────┘
           ↓
  [Organization Complete]
```

### Phase 10: Reporting

```
┌───────────────────────┐
│ Generate Statistics   │ → Recovery rate, file type breakdown
│ (reporting/report_    │
│  generator)           │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Timeline              │ → Deletion/creation event timeline
│ Reconstruction        │
│ (reporting/timeline)  │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Risk Assessment       │ → Future data loss prediction
│ (reporting/risk_      │
│  assessment)          │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Generate HTML Report  │ → Comprehensive recovery report
│ (reporting/report_    │
│  generator)           │
└──────────┬────────────┘
           ↓
┌───────────────────────┐
│ Export CSV Data       │ → Data for external analysis
└──────────┬────────────┘
           ↓
    [Recovery Complete]
         ↓
┌───────────────────────┐
│ Display Results in    │ → Show in GUI with preview, search, browse
│ GUI                   │
└───────────────────────┘
```

---

## Database Schema

### 1. Recovery Database (`recovery.db`)

#### Table: `files`

```sql
CREATE TABLE files (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    file_path TEXT NOT NULL,
    file_name TEXT NOT NULL,
    file_size INTEGER,
    file_type TEXT,
    mime_type TEXT,
    sha256_hash TEXT,
    ssdeep_hash TEXT,
    recovery_source TEXT,  -- 'TSK', 'PhotoRec', 'Scalpel'
    recovery_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    quality_score INTEGER,  -- 0-100
    is_duplicate BOOLEAN DEFAULT 0,
    is_corrupted BOOLEAN DEFAULT 0,
    date_created TIMESTAMP,
    date_modified TIMESTAMP,
    original_path TEXT,
    category TEXT,
    tags TEXT,  -- JSON array
    scan_id INTEGER,
    FOREIGN KEY (scan_id) REFERENCES scans(id)
);

CREATE INDEX idx_files_sha256 ON files(sha256_hash);
CREATE INDEX idx_files_source ON files(recovery_source);
CREATE INDEX idx_files_type ON files(file_type);
CREATE INDEX idx_files_scan ON files(scan_id);
```

#### Table: `scans`

```sql
CREATE TABLE scans (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    scan_name TEXT,
    source_device TEXT,
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    total_files INTEGER DEFAULT 0,
    total_size INTEGER DEFAULT 0,
    config TEXT,  -- JSON configuration
    status TEXT  -- 'running', 'complete', 'failed', 'paused'
);
```

#### Table: `audit_log`

```sql
CREATE TABLE audit_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    event_type TEXT,  -- 'scan_start', 'file_recovered', 'scan_complete', etc.
    details TEXT,  -- JSON details
    scan_id INTEGER,
    FOREIGN KEY (scan_id) REFERENCES scans(id)
);
```

#### FTS5 Virtual Table: `files_fts`

```sql
CREATE VIRTUAL TABLE files_fts USING fts5(
    file_name,
    file_path,
    tags,
    ocr_text,
    category,
    content=files,
    content_rowid=id
);
```

### 2. Image Database (`images.db`)

#### Table: `images`

```sql
CREATE TABLE images (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    file_id INTEGER,  -- Foreign key to files table
    width INTEGER,
    height INTEGER,
    camera_make TEXT,
    camera_model TEXT,
    lens_model TEXT,
    iso INTEGER,
    aperture REAL,
    shutter_speed TEXT,
    focal_length REAL,
    flash TEXT,
    date_taken TIMESTAMP,
    gps_latitude REAL,
    gps_longitude REAL,
    gps_altitude REAL,
    location_name TEXT,
    orientation INTEGER,
    software TEXT,
    rating INTEGER,  -- 0-5 stars
    color_label TEXT,
    keywords TEXT,  -- JSON array
    caption TEXT,
    copyright TEXT,
    creator TEXT,
    detected_objects TEXT,  -- JSON array: [{"label": "person", "confidence": 0.9}]
    scenes TEXT,  -- JSON array: [{"scene": "beach", "confidence": 0.85}]
    face_count INTEGER,
    ocr_text TEXT,
    dominant_colors TEXT,  -- JSON array: ["#3498db", "#e74c3c", ...]
    quality_score INTEGER,  -- 0-100
    perceptual_hash TEXT,  -- imagehash
    average_hash TEXT,
    FOREIGN KEY (file_id) REFERENCES files(id)
);

CREATE INDEX idx_images_camera ON images(camera_model);
CREATE INDEX idx_images_date ON images(date_taken);
CREATE INDEX idx_images_location ON images(location_name);
CREATE INDEX idx_images_rating ON images(rating);
```

#### FTS5 Virtual Table: `images_fts`

```sql
CREATE VIRTUAL TABLE images_fts USING fts5(
    file_name,
    tags,
    detected_objects,
    scenes,
    ocr_text,
    location_name,
    camera_model,
    keywords,
    caption,
    content=images,
    content_rowid=id
);
```

### 3. Deduplication Database (`dedup.db`)

#### Table: `duplicates`

```sql
CREATE TABLE duplicates (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    sha256_hash TEXT,
    file_ids TEXT,  -- JSON array of file IDs
    best_file_id INTEGER,  -- File ID of best quality version
    duplicate_count INTEGER,
    total_wasted_space INTEGER
);
```

---

## Data Flow Diagrams

### GUI to Core Communication

```
┌─────────────┐
│ User Action │ (Click "Start Recovery")
└──────┬──────┘
       │ Qt Signal
       ↓
┌─────────────┐
│ GUI Handler │ (dashboard.py)
└──────┬──────┘
       │ Create QThread
       ↓
┌─────────────┐
│ Worker      │ (background thread)
│ Thread      │
└──────┬──────┘
       │ Call
       ↓
┌─────────────┐
│ Core Engine │ (scanner.py)
└──────┬──────┘
       │ Progress Updates
       ↓
┌─────────────┐
│ Qt Signal   │ (emit progress)
└──────┬──────┘
       │
       ↓
┌─────────────┐
│ GUI Update  │ (progress bar, stats)
└─────────────┘
```

### Database Write Flow

```
┌─────────────┐
│ Recovery    │
│ Engine      │
└──────┬──────┘
       │
       ↓
┌─────────────┐
│ Database    │ (recovery_db.py)
│ Manager     │
└──────┬──────┘
       │ SQL INSERT/UPDATE
       ↓
┌─────────────┐
│ SQLite DB   │ (recovery.db)
└──────┬──────┘
       │ Trigger FTS5 update
       ↓
┌─────────────┐
│ FTS5 Index  │ (files_fts)
└─────────────┘
```

---

## Component Specifications

### Core Recovery Components

#### `core/scanner.py` - Unified Scanner

**Purpose**: Orchestrate all recovery engines sequentially

**Key Methods**:
- `scan(source_device, config)`: Start recovery pipeline
- `run_tsk()`: Execute TSK engine
- `run_photorec()`: Execute PhotoRec engine
- `run_scalpel()`: Execute Scalpel engine
- `emit_progress(percent, message)`: Update GUI

**State Management**:
- Track recovered sectors to avoid duplicate work
- Maintain scan state for pause/resume
- Progress calculation across all engines

#### `core/tsk_engine.py` - The Sleuth Kit Integration

**Purpose**: Filesystem-level recovery

**Key Methods**:
- `analyze_filesystem(device)`: Parse filesystem structure
- `find_deleted_files()`: Identify deleted files
- `extract_file(inode, output_path)`: Recover file
- `get_metadata(inode)`: Extract filesystem metadata

**External Dependencies**: `pytsk3` library, TSK command-line tools

#### `core/photorec_engine.py` - PhotoRec Integration

**Purpose**: Signature-based file carving

**Key Methods**:
- `configure(file_types, sector_map)`: Set recovery parameters
- `run_carving(device, output_dir)`: Execute PhotoRec
- `parse_output()`: Parse PhotoRec results
- `skip_recovered_sectors(sector_map)`: Avoid duplicate recovery

**External Dependencies**: `photorec` command-line tool

#### `core/scalpel_engine.py` - Scalpel Integration

**Purpose**: Deep custom carving

**Key Methods**:
- `load_signatures(config_file)`: Load custom signatures
- `run_carving(device, output_dir)`: Execute Scalpel
- `parse_results()`: Parse Scalpel output

**External Dependencies**: `scalpel` command-line tool

### AI Components

#### `ai/classifier.py` - AI File Classifier

**Purpose**: Intelligent file categorization

**Key Methods**:
- `load_model()`: Load pre-trained PyTorch model
- `classify_file(file_path)`: Predict file category
- `get_confidence()`: Return confidence score (0-1)

**Models**: PyTorch neural network or scikit-learn classifier

#### `image/image_analyzer.py` - Image Analysis

**Purpose**: YOLOv8 object detection, scene recognition

**Key Methods**:
- `detect_objects(image_path)`: YOLOv8 object detection
- `recognize_scene(image_path)`: Scene classification
- `detect_faces(image_path)`: Face counting
- `analyze_quality(image_path)`: Quality scoring

**Models**: 
- YOLOv8 (Ultralytics)
- ResNet50 (torchvision)
- OpenCV Haar Cascades

### Database Components

#### `database/recovery_db.py` - Recovery Database

**Purpose**: Central database for all recovery operations

**Key Methods**:
- `create_database()`: Initialize schema
- `insert_file(file_info)`: Add recovered file
- `update_file(file_id, updates)`: Update file metadata
- `search(query, filters)`: FTS5 search
- `get_scan_history()`: List previous scans

**Technology**: SQLite with FTS5 extension

#### `database/audit_log.py` - Audit Trail

**Purpose**: Complete compliance logging

**Key Methods**:
- `log_event(event_type, details)`: Record audit event
- `get_audit_trail(scan_id)`: Retrieve complete audit log
- `export_audit_log(format)`: Export as JSON/CSV

### GUI Components

#### `gui/app.py` - Main Application

**Purpose**: PyQt6 main window

**Key Methods**:
- `init_ui()`: Initialize GUI layout
- `connect_signals()`: Connect Qt signals/slots
- `show_dashboard()`: Display main dashboard
- `start_recovery()`: Launch recovery in QThread

#### `gui/theme.py` - Dark Theme

**Purpose**: Consistent dark theme styling

**Key Data**:
- Color palette (background, foreground, accent)
- QSS stylesheet definitions
- Font specifications

---

## Performance Considerations

### Multi-Threading Strategy

1. **GUI Thread**: PyQt6 main thread (no blocking operations)
2. **Recovery Thread**: Core recovery pipeline (QThread)
3. **AI Thread Pool**: ThreadPoolExecutor for AI analysis (parallel processing of multiple files)
4. **Database Thread**: Separate thread for database writes (async)

### Memory Management

1. **Streaming Processing**: Don't load entire drive into memory
2. **LRU Cache**: Cache recently accessed sectors (performance/cache.py)
3. **Incremental Processing**: Process files in batches of 1000
4. **Lazy Loading**: Load image thumbnails on demand

### Disk I/O Optimization

1. **Sequential Reads**: Avoid random seeks when possible
2. **Read-Ahead Buffer**: Pre-fetch sectors for faster processing
3. **Write Batching**: Batch database writes to reduce I/O

---

## Security Architecture

### Data Protection

1. **Read-Only Source**: Never write to source drive
2. **Encrypted Database**: AES-256 encryption (security/encryption.py)
3. **Secure Temp Files**: `/tmp` with 0600 permissions
4. **No Network**: All processing is local (no cloud uploads)

### Privacy Features

1. **No Facial Recognition**: Only face counting (privacy-focused)
2. **Privacy Mode**: Filter sensitive files by pattern
3. **Data Segregation**: Recovered files isolated from system

---

## Error Handling Strategy

### Graceful Degradation

```python
try:
    import torch
    HAS_PYTORCH = True
except ImportError:
    HAS_PYTORCH = False
    logger.warning("PyTorch not available, AI features disabled")
```

### External Tool Failure

```python
try:
    result = subprocess.run(['photorec', ...], check=True)
except FileNotFoundError:
    logger.warning("PhotoRec not installed, skipping")
except subprocess.CalledProcessError as e:
    logger.error(f"PhotoRec failed: {e.stderr}")
```

### User-Facing Errors

- Non-blocking warnings for missing optional dependencies
- Clear error messages in GUI
- Audit log for debugging

---

## Testing Strategy

### Unit Tests

- Test each module independently
- Mock external dependencies (TSK, PhotoRec, Scalpel)
- Test edge cases (corrupted files, missing metadata)

### Integration Tests

- Test full recovery pipeline
- Test GUI interactions (QTest)
- Test database operations

### Performance Tests

- Benchmark large drive recovery
- Memory profiling
- Thread safety testing

---

## Future Architecture Enhancements

1. **Plugin System**: Allow third-party recovery engines
2. **Distributed Recovery**: Network-based multi-machine recovery
3. **Cloud Backup**: Optional cloud storage for recovered files
4. **API Server**: REST API for remote monitoring
5. **Mobile Client**: Remote status monitoring app

---

**Document End**
