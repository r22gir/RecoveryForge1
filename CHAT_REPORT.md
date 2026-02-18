# RecoveryForge Project Planning Document

**Document Version**: 1.0  
**Last Updated**: February 2026  
**Project Status**: Phase 1 - Foundation

---

## Executive Summary

RecoveryForge is an AI-powered data recovery toolkit designed to run as a bootable USB solution. It combines three industry-standard recovery engines (The Sleuth Kit, PhotoRec, Scalpel) with advanced AI/ML capabilities to provide intelligent, automated file recovery with a modern dark-themed PyQt6 GUI.

**Key Objectives**:
- **One-Click Recovery**: Complete automated pipeline from scan to organized output
- **AI Intelligence**: Smart classification, image analysis, predictive health monitoring
- **Professional-Grade**: Triple-engine recovery with fragment reassembly
- **User-Friendly**: Modern GUI with live preview, search, and organization tools

**Total Development Timeline**: 28-38 weeks (7-9.5 months)  
**Total Cost**: $0 (all open-source dependencies)

---

## Technical Architecture

### 1. Core Recovery Pipeline

The unified recovery pipeline orchestrates three recovery engines in sequence:

```
User Input → Unified Scanner
    ↓
1. TSK (The Sleuth Kit)
   - Filesystem-level analysis
   - Recovers files WITH original names, paths, timestamps
   - Analyzes filesystem metadata (inodes, directory entries)
   - Fastest, most accurate for intact filesystems
    ↓
2. PhotoRec
   - Signature-based file carving
   - Recovers files WITHOUT original names (generic naming)
   - Scans sectors TSK couldn't recover
   - 300+ file type signatures
    ↓
3. Scalpel
   - Deep/custom carving
   - User-defined signatures
   - Recovers remaining fragments
   - Header/footer matching
    ↓
Deduplication (SHA-256 exact + ssdeep fuzzy)
    ↓
AI Analysis (Classification + Tagging)
    ↓
Image Intelligence (EXIF + YOLOv8 + OCR + Scene Recognition)
    ↓
Validation (Integrity + Quality Scoring)
    ↓
Organization (Auto-organize by type/date/tags/quality)
    ↓
Database Indexing (SQLite FTS5)
    ↓
GUI Display
```

**Key Design Decision**: Sequential engine execution (not parallel) to avoid duplicate work and maximize recovery rate.

---

## Feature Categories (15 Total)

### 1. AI Predictive & Anomaly Detection

**Modules**: `ai/predictive.py`, `ai/anomaly_detector.py`

**Features**:
- SMART data analysis for failure prediction (pySMART)
- Anomaly detection for ransomware/malware patterns
- AI-powered scan optimization (prioritize high-probability sectors)
- Behavioral pattern matching

**Implementation**:
- scikit-learn for SMART trend analysis
- PyTorch for anomaly detection neural networks
- Entropy analysis for ransomware detection
- CPU-first design with optional GPU acceleration

### 2. Ransomware & Encrypted File Recovery

**Modules**: `ransomware/detector.py`, `ransomware/shadow_copy.py`, `ransomware/encryption_id.py`

**Features**:
- Ransomware detection via entropy analysis
- Windows Volume Shadow Copy (VSS) extraction
- Orphaned file detection
- Encryption type identification
- Reference to No More Ransom Project (informational, not API)

**Implementation**:
- Entropy calculation on file headers/content
- VSS parsing using `vssadmin` subprocess calls
- Pattern matching for known ransomware extensions
- File header analysis for encryption algorithms

**Correction from Original Plan**: No More Ransom is used as documentation reference, NOT as an API endpoint (bootable USB has no guaranteed network).

### 3. Advanced Drive Health Monitoring

**Modules**: `health/smart_monitor.py`, `health/sector_mapper.py`, `health/temperature.py`

**Features**:
- Real-time SMART analysis via pySMART
- Bad sector mapping with workaround strategies
- Drive lifespan prediction
- Sector recovery prioritization (healthy first, damaged last)
- Temperature monitoring
- SSD TRIM detection

**Implementation**:
- pySMART for SMART attribute reading
- `badblocks` integration for sector mapping
- `hdparm` for temperature monitoring
- Priority queue for sector access ordering

**Correction from Original Plan**: Uses pySMART (NOT PyDrive - PyDrive is for Google Drive API).

### 4. Intelligent Deduplication & Fingerprinting

**Modules**: `dedup/hash_engine.py`, `dedup/chunker.py`, `dedup/dedup_manager.py`

**Features**:
- SHA-256 exact matching
- Content-defined chunking (CDC)
- ssdeep fuzzy hashing for near-duplicates
- Smart consolidation (keep best quality)
- Metadata-based dedup
- Cross-drive dedup

**Implementation**:
- `hashlib` for SHA-256
- `ssdeep` library for fuzzy hashing
- Rolling hash for CDC (Rabin fingerprinting)
- Quality scoring to keep best version

### 5. Cloud & Backup Integration

**Modules**: `cloud/metadata_parser.py`, `cloud/path_reconstructor.py`, `cloud/version_recovery.py`

**Features**:
- Parse Google Drive, OneDrive, Dropbox local caches
- Backup remnant detection
- Version history recovery
- Cloud path reconstruction
- Synced file tracking

**Implementation**:
- SQLite database parsing for cloud cache files
- JSON/XML parsing for cloud metadata
- Filesystem timestamp correlation
- Path reconstruction from partial metadata

### 6. Advanced Fragmentation Recovery

**Modules**: `core/fragment_assembler.py`

**Features**:
- Graph-based reassembly with AI fragment ordering
- Content-aware reassembly (file format headers/footers)
- Partial file recovery
- Entropy-based boundary detection
- Cross-validation of assembled fragments

**Implementation**:
- Graph algorithms (Dijkstra/A*) for fragment ordering
- Magic number validation
- Entropy analysis for fragment boundaries
- PyTorch for fragment ordering neural network

### 7. Advanced Filtering & Search

**Modules**: `search/search_engine.py`, `search/filters.py`, `search/preview.py`

**Features**:
- Pattern-based content search
- Regex filtering
- Metadata range filters (date, size, creator)
- Content preview before recovery
- Similar file grouping
- Corruption detection warnings

**Implementation**:
- SQLite FTS5 full-text search
- Python `re` module for regex
- Pillow/OpenCV for image preview generation
- File signature validation

### 8. Recovery Validation & Verification

**Modules**: `validation/integrity.py`, `validation/repair.py`, `validation/quality_scorer.py`

**Features**:
- Automatic integrity checking
- Hash validation against known good values
- File repair toolkit (docs, images, PDFs)
- Recovery quality scoring (0-100%)
- Partial recovery flagging

**Implementation**:
- Magic number validation
- CRC/checksum verification
- Document repair via partial parsing
- Image repair (JPEG/PNG header reconstruction)
- PDF repair using PyPDF2

### 9. Comprehensive Reporting & Analytics

**Modules**: `reporting/report_generator.py`, `reporting/timeline.py`, `reporting/risk_assessment.py`

**Features**:
- HTML/CSV recovery reports
- Recovery statistics (rate %, type breakdown)
- Drive analysis reports
- Timeline reconstruction (deletion/creation)
- Duplicate analysis with storage savings
- Risk assessment for future data loss

**Implementation**:
- Jinja2 templating for HTML reports
- CSV writer for data export
- Timeline visualization with matplotlib
- Statistical analysis with pandas

### 10. Smart Organization

**Modules**: `organization/smart_organizer.py`, `organization/name_reconstructor.py`, `organization/folder_tree.py`, `organization/conflict_resolver.py`

**Features**:
- Auto-organize by type → date → tags → quality
- Intelligent grouping by project/contact/event
- Multi-version conflict resolution
- AI filename reconstruction
- Metadata restoration (timestamps, authors, permissions)
- Full directory tree reconstruction

**Implementation**:
- Filesystem structure analysis
- AI-based filename prediction from content
- Duplicate resolution via quality scoring
- Metadata copying via `os` module

### 11. Recovery History & Database

**Modules**: `database/recovery_db.py`, `database/audit_log.py`

**Features**:
- SQLite recovery database tracking all files + metadata
- Scan history with repeat/modify capability
- Per-file source tracking
- Comparison mode (current vs. previous scans)
- Recovery success rate trends
- Complete audit trail

**Implementation**:
- SQLite with FTS5 extension
- Schema versioning with Alembic
- Audit logging for compliance
- JSON storage for complex metadata

### 12. Interactive GUI (PyQt6 Dark Theme)

**Modules**: `gui/*` (13 modules)

**Features**:
- Live preview pane (images, documents, videos)
- Thumbnail browser for visual scanning
- Tag editor for manual organization
- Batch multi-select operations
- Recovery simulator (preview before executing)
- Drag-and-drop recovery to destination
- Progress dashboard with real-time stats, ETA, file count
- Dark mode default
- Tag cloud widget (clickable)
- Image detail panel with metadata + AI results + location map
- Search bar with autocomplete

**Implementation**:
- PyQt6 for GUI framework
- QThread for background processing
- QSS for dark theme styling
- QTableView for file browsing
- QGraphicsView for image thumbnails
- Custom widgets for progress, tag clouds

### 13. Performance Optimization

**Modules**: `performance/threading.py`, `performance/gpu_accel.py`, `performance/cache.py`, `performance/incremental.py`

**Features**:
- Optional GPU acceleration (CPU-first default)
- Multi-threaded scanning
- Incremental scanning (resume interrupted)
- Sector caching for large drives
- Priority zones (critical areas first)
- Background mode (recovery without UI slowdown)

**Implementation**:
- `threading` and `concurrent.futures` for parallelism
- PyTorch CUDA for GPU acceleration (optional)
- LRU cache for sector data
- Checkpoint/resume via SQLite state storage

### 14. Security & Privacy

**Modules**: `security/encryption.py`, `security/secure_delete.py`, `security/privacy.py`

**Features**:
- Encrypted recovery database
- Secure deletion of original data after recovery
- Privacy mode (filter sensitive files)
- Full audit logging for compliance
- Data segregation (recovered files isolated)

**Implementation**:
- `cryptography` library for AES-256 encryption
- Secure wiping via multiple-pass overwrite
- File type filtering for privacy mode
- Audit trail with tamper detection

### 15. Automation & Scheduling

**Modules**: `automation/scheduler.py`, `automation/workflows.py`, `automation/batch_recovery.py`

**Features**:
- Scheduled scans via APScheduler
- Automatic recovery rules by file type
- On-screen alert notifications + log export
- Saved recovery workflow configurations
- Batch recovery job queuing

**Implementation**:
- APScheduler for cron-like scheduling
- YAML configuration for workflows
- Job queue with priority handling
- Notification system (on-screen only, no email/SMS for bootable USB)

**Correction from Original Plan**: Email/SMS notifications removed as bootable USB has no guaranteed network. Replaced with on-screen alerts and log export.

---

## Image Intelligence System (Detailed Specification)

### Architecture

```
Image File
    ↓
┌─────────────────┐
│ Tag Extraction  │ → EXIF, IPTC, XMP
└────────┬────────┘
         ↓
┌─────────────────┐
│ AI Analysis     │ → YOLOv8, Scene Recognition, Face Detection
└────────┬────────┘
         ↓
┌─────────────────┐
│ OCR Engine      │ → Tesseract text extraction
└────────┬────────┘
         ↓
┌─────────────────┐
│ Color Analysis  │ → Dominant palette extraction
└────────┬────────┘
         ↓
┌─────────────────┐
│ Categorization  │ → AI-powered smart categorization
└────────┬────────┘
         ↓
┌─────────────────┐
│ Database Index  │ → SQLite FTS5
└────────┬────────┘
         ↓
┌─────────────────┐
│ Search Engine   │ → Full-text search, perceptual hashing
└─────────────────┘
```

### Tag Extraction (`image/image_tags.py`)

**EXIF Tags Extracted**:
- Camera: Make, Model, Lens
- Settings: ISO, Aperture, Shutter Speed, Flash, Focal Length
- Date/Time: Date Taken, Date Modified, Timezone
- GPS: Latitude, Longitude, Altitude
- Orientation: Rotation metadata
- Software: Editing software used

**IPTC Tags Extracted**:
- Keywords, Caption, Copyright
- Creator, Source, Credit
- Category, Urgency
- Headline, Instructions

**XMP Tags Extracted**:
- Ratings (0-5 stars)
- Labels (Color labels)
- Edit History
- Software metadata
- Custom tags

**GPS Reverse Geocoding**:
- Uses `geopy` to convert GPS coordinates to location names
- Example: (37.7749, -122.4194) → "San Francisco, CA, USA"
- Caching to avoid duplicate API calls

**Implementation**:
- `exifread` for EXIF parsing
- `iptcinfo3` for IPTC parsing
- Pillow for XMP extraction
- `geopy` with OpenStreetMap Nominatim for geocoding

### AI Content Analysis (`image/image_analyzer.py`)

**YOLOv8 Object Detection**:
- Detects 80+ object classes: person, car, dog, cat, bicycle, etc.
- Confidence threshold: 0.5 (configurable)
- Returns bounding boxes + labels + confidence scores
- Example output: `[{"label": "person", "confidence": 0.92}, {"label": "dog", "confidence": 0.87}]`

**Scene Recognition**:
- ResNet50 pre-trained on Places365 dataset
- Categories: indoor, outdoor, beach, forest, urban, office, nature, etc.
- Top-3 scene predictions with confidence scores
- Example: `[{"scene": "beach", "confidence": 0.89}, {"scene": "outdoor", "confidence": 0.73}]`

**OCR (Optical Character Recognition)**:
- Tesseract engine for text extraction
- Pre-processing: grayscale, contrast enhancement, deskewing
- Language detection (English default, configurable)
- Example: Extracts "STOP" from a stop sign photo

**Face Detection**:
- OpenCV Haar Cascade or DNN-based face detection
- Count faces only (NO facial recognition for privacy)
- Example: `{"face_count": 3}`

**Color Palette Extraction**:
- K-means clustering on image pixels
- Extracts top 5 dominant colors
- Returns hex codes: `["#3498db", "#e74c3c", "#2ecc71", ...]`

**Image Quality Scoring**:
- Blur detection (Laplacian variance)
- Resolution check (pixels)
- Exposure analysis (histogram)
- Compression artifacts detection
- Score: 0-100 (100 = perfect quality)

**Implementation**:
- `ultralytics` (YOLOv8)
- `torchvision` with ResNet50
- `pytesseract` for OCR
- `opencv-python-headless` for face detection
- `scikit-learn` for K-means color clustering

### Smart Categorization (`image/categorizer.py`)

**Categories**:
- Photos (general photography)
- Screenshots (desktop captures)
- Documents (scanned documents, receipts)
- Art (digital art, drawings)
- Memes (internet memes)
- Nature (landscapes, wildlife)
- People (portraits, group photos)
- Food (meals, cooking)
- Animals (pets, wildlife)
- Architecture (buildings, interiors)
- Events (weddings, parties, concerts)
- Travel (vacation photos)

**Categorization Logic**:
1. Check metadata (if screenshot metadata exists → Screenshot)
2. OCR text analysis (if heavy text content → Document)
3. Object detection (if person objects → People)
4. Scene recognition (if beach/forest → Nature)
5. Aspect ratio analysis (if 16:9 with UI elements → Screenshot)
6. File naming patterns (IMG_*, Screenshot_*, etc.)

**AI-Generated Tags**:
- Combine metadata + object detection + scene recognition
- Example: `["sunset", "beach", "ocean", "people", "vacation", "summer"]`
- Confidence score per tag: `{"tag": "sunset", "confidence": 0.91}`

**Implementation**:
- Rule-based categorization with AI fallback
- Tag vocabulary from combined sources
- Fuzzy string matching for similar tags

### Search Engine (`image/search_engine.py`)

**SQLite FTS5 Schema**:
```sql
CREATE VIRTUAL TABLE images_fts USING fts5(
    file_path,
    file_name,
    tags,           -- All tags (metadata + AI)
    objects,        -- Detected objects
    scenes,         -- Scene categories
    ocr_text,       -- Extracted text
    location,       -- Reverse geocoded location
    camera_model,
    date_taken,
    quality_score
);
```

**Search Features**:
- **Full-text search**: `"beach sunset"` → matches tags/OCR/location
- **Boolean queries**: `"beach AND people NOT selfie"`
- **Phrase search**: `"Golden Gate Bridge"` (exact phrase)
- **Wildcard**: `"san*"` → matches "san francisco", "santa cruz", etc.

**Filters**:
- **Date range**: `2023-06-01 to 2023-08-31`
- **Location**: `"San Francisco"` or GPS radius
- **Camera model**: `"Canon EOS 5D"`
- **Detected objects**: `"dog"`, `"car"`
- **Quality score**: `>= 70`
- **Category**: `"Nature"`, `"People"`

**Perceptual Hashing (Similar Images)**:
- `imagehash` library (average hash, perceptual hash, difference hash)
- Hamming distance for similarity calculation
- Example: Find all images similar to a reference image (duplicates, near-duplicates)
- Distance threshold: 10 (configurable)

**Autocomplete**:
- Tag vocabulary from database
- Fuzzy matching with Levenshtein distance
- Example: User types "beac" → suggests "beach", "beacon"

**Implementation**:
- SQLite FTS5 for full-text search
- `imagehash` for perceptual hashing
- Custom autocomplete trie data structure

---

## Development Phases

### Phase 1: Foundation (Weeks 1-8) ✓

**Deliverables**:
- [x] Complete directory structure
- [x] Configuration files (pyproject.toml, requirements.txt, .gitignore)
- [x] LICENSE (MIT)
- [x] Comprehensive README.md
- [x] CHAT_REPORT.md (this document)
- [x] docs/ARCHITECTURE.md
- [x] docs/UI_DESIGN.md
- [ ] Core module stubs with docstrings
- [ ] Basic GUI skeleton
- [ ] SQLite database schema
- [ ] Unit test placeholders

**Status**: In Progress

### Phase 2: Intelligence Layer (Weeks 9-16)

**Deliverables**:
- AI file classifier implementation
- Image intelligence system (full)
- Drive health monitoring (SMART integration)
- Search engine with FTS5
- Deduplication system

**Dependencies**: Phase 1 complete

### Phase 3: Advanced Features (Weeks 17-28)

**Deliverables**:
- Ransomware detection and recovery
- Cloud integration
- Fragment reassembly
- File repair toolkit
- Timeline reconstruction
- Comprehensive reporting

**Dependencies**: Phase 2 complete

### Phase 4: Production Ready (Weeks 29-38)

**Deliverables**:
- Performance optimization (GPU, multi-threading)
- Security hardening
- Automation & scheduling
- Bootable USB creation scripts
- Comprehensive testing
- Documentation finalization
- User manual

**Dependencies**: Phase 3 complete

---

## Technical Decisions & Corrections

### 1. Recovery Engine Execution Order

**Decision**: TSK → PhotoRec → Scalpel (sequential, not parallel)

**Rationale**:
- TSK is fastest and most accurate for intact filesystems
- PhotoRec should only scan sectors TSK couldn't recover (avoid duplicates)
- Scalpel is slowest, used for deep carving only

**Correction from Original Plan**: Original plan suggested parallel execution, but sequential is more efficient.

### 2. SMART Monitoring Library

**Decision**: pySMART (NOT PyDrive)

**Correction from Original Plan**: PyDrive is for Google Drive API, not drive health. pySMART is the correct library for SMART attribute reading.

### 3. No More Ransom Integration

**Decision**: Reference as documentation only, NOT API integration

**Rationale**: Bootable USB has no guaranteed network connectivity. Use No More Ransom resources for ransomware pattern identification during development, but don't rely on live API calls.

**Correction from Original Plan**: Original plan suggested API integration; changed to informational reference only.

### 4. Notification System

**Decision**: On-screen alerts + log export (NO email/SMS)

**Rationale**: Bootable USB environment has no guaranteed network or email client.

**Correction from Original Plan**: Removed email/SMS notifications; replaced with on-screen alerts and exportable log files.

### 5. GPU Acceleration

**Decision**: CPU-first with optional GPU fallback

**Rationale**: Not all recovery scenarios have GPU available. CPU must be fully functional.

**Implementation**: Use PyTorch with CPU default, check for CUDA availability, fall back gracefully.

### 6. External Tool Integration

**Decision**: Subprocess calls with comprehensive error handling

**Tools**: The Sleuth Kit, PhotoRec, Scalpel, Tesseract

**Implementation**:
```python
try:
    result = subprocess.run(['photorec', ...], capture_output=True, check=True)
except FileNotFoundError:
    logger.warning("PhotoRec not installed, skipping signature-based carving")
except subprocess.CalledProcessError as e:
    logger.error(f"PhotoRec failed: {e.stderr}")
```

### 7. Dependency Graceful Degradation

**Decision**: All optional dependencies have try/except imports

**Example**:
```python
try:
    import torch
    HAS_PYTORCH = True
except ImportError:
    HAS_PYTORCH = False
    logger.warning("PyTorch not available, AI features disabled")
```

**Rationale**: Allow partial functionality even if some dependencies are missing.

---

## Cost Analysis

**Total Cost**: $0

All dependencies are free and open-source:
- The Sleuth Kit: Open-source (GPL/BSD)
- PhotoRec/TestDisk: Open-source (GPL)
- Scalpel: Open-source (GPL)
- PyTorch: Open-source (BSD)
- YOLOv8 (Ultralytics): Open-source (AGPL)
- PyQt6: Open-source (GPL) or commercial license if needed
- All Python libraries: Open-source

**No cloud API costs** (all processing is local).

---

## Risk Assessment

### Technical Risks

1. **GPU Availability**: Mitigation: CPU-first design
2. **External Tool Failures**: Mitigation: Graceful degradation, comprehensive error handling
3. **Large Drive Performance**: Mitigation: Incremental scanning, sector caching
4. **Memory Exhaustion**: Mitigation: Streaming processing, LRU caching

### User Experience Risks

1. **Recovery Time**: Mitigation: Progress dashboard, ETA calculation
2. **False Positives**: Mitigation: Quality scoring, preview before recovery
3. **Overwhelming Results**: Mitigation: Smart organization, filtering, search

### Security Risks

1. **Sensitive Data Exposure**: Mitigation: Privacy mode, encrypted database
2. **Malware in Recovered Files**: Mitigation: Warnings, sandboxed preview
3. **Data Loss**: Mitigation: Read-only recovery, no modification of source drive

---

## Future Enhancements (Post-MVP)

- Network recovery support (when available)
- Remote recovery session monitoring
- Mobile app for status monitoring
- Hardware RAID recovery
- Encrypted drive support (with user key)
- Blockchain-based integrity verification
- Machine learning model fine-tuning with user data
- Community-contributed recovery patterns

---

## Conclusion

RecoveryForge represents a comprehensive, modern approach to data recovery. By combining professional-grade recovery tools with AI/ML intelligence in an intuitive GUI, it provides both novice and expert users with powerful recovery capabilities.

The phased development approach ensures steady progress with working features at each milestone. The emphasis on graceful degradation and CPU-first design ensures broad compatibility across recovery scenarios.

**Next Steps**:
1. Complete Phase 1 module stubs
2. Implement core recovery pipeline
3. Build GUI foundation
4. Begin Phase 2 AI features

---

**Document End**
