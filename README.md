# RecoveryForge

**AI-Powered Bootable Recovery Toolkit**

RecoveryForge is a comprehensive data recovery solution that combines cutting-edge AI/ML capabilities with professional-grade recovery tools in a modern, intuitive dark-themed GUI. Designed to run as a bootable USB toolkit, it provides automated, intelligent file recovery with advanced features like ransomware detection, image intelligence, and predictive drive health monitoring.

![Version](https://img.shields.io/badge/version-0.1.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Python](https://img.shields.io/badge/python-3.9+-blue)

---

## 🌟 Key Features

### 🔍 **Unified Recovery Pipeline**
- **Triple-Engine Recovery**: Orchestrates The Sleuth Kit (TSK), PhotoRec, and Scalpel sequentially
- **One-Click Recovery**: Complete automated pipeline from scanning to organized output
- **Smart Deduplication**: SHA-256 exact + ssdeep fuzzy matching
- **Fragment Reassembly**: Graph-based intelligent file reconstruction

### 🤖 **AI & Machine Learning**
- **AI File Classifier**: PyTorch/scikit-learn based intelligent file categorization
- **Predictive Analysis**: SMART data-driven failure prediction
- **Anomaly Detection**: Automatic ransomware/malware pattern recognition
- **OCR Engine**: Tesseract-powered text extraction from images

### 📸 **Image Intelligence System**
- **Complete Metadata Extraction**: EXIF, IPTC, XMP parsing with GPS reverse geocoding
- **YOLOv8 Object Detection**: People, animals, vehicles, documents, nature, etc.
- **Scene Recognition**: Indoor/outdoor, beach, office, urban classification
- **Face Detection**: Privacy-focused face counting (no facial recognition)
- **Color Analysis**: Dominant palette extraction for visual search
- **Quality Scoring**: Blur detection, resolution, exposure analysis
- **Smart Categorization**: AI-powered auto-organization by content and context
- **Perceptual Hashing**: Find similar/duplicate images
- **Full-Text Search**: SQLite FTS5 across all metadata and AI-generated tags

### 🛡️ **Ransomware & Security**
- **Ransomware Detection**: Entropy analysis + pattern matching
- **Shadow Copy Recovery**: Windows Volume Shadow Copy extraction
- **Encryption Identification**: Detect encryption types
- **Orphaned File Detection**: Find files without parent references

### 💊 **Drive Health Monitoring**
- **Real-Time SMART Analysis**: pySMART integration for comprehensive drive diagnostics
- **Bad Sector Mapping**: Intelligent workaround strategies
- **Temperature Monitoring**: Prevent thermal damage during recovery
- **Lifespan Prediction**: AI-driven failure forecasting
- **Priority Recovery**: Healthy sectors first, damaged last

### ☁️ **Cloud Integration**
- **Cloud Cache Parsing**: Google Drive, OneDrive, Dropbox local cache analysis
- **Path Reconstruction**: Rebuild original cloud folder structures
- **Version Recovery**: Restore previous file versions from cloud remnants
- **Backup Detection**: Identify and recover from backup artifacts

### 🔬 **Advanced Features**
- **Content-Defined Chunking**: CDC-based deduplication
- **Cross-Drive Dedup**: Eliminate duplicates across multiple sources
- **Regex Filtering**: Pattern-based content search
- **Preview Before Recovery**: Visual inspection before committing
- **File Repair Toolkit**: Fix corrupted documents, images, PDFs
- **Quality Scoring**: 0-100% recovery confidence rating
- **Timeline Reconstruction**: Deletion/creation event timeline
- **Risk Assessment**: Future data loss prediction

### 📊 **Reporting & Analytics**
- **HTML/CSV Reports**: Comprehensive recovery documentation
- **Recovery Statistics**: Success rates, type breakdown, duplicate analysis
- **Timeline Visualization**: Graphical event reconstruction
- **Drive Analysis**: Full health and performance reports
- **Storage Savings**: Calculate deduplication benefits

### 🎨 **Modern GUI (PyQt6)**
- **Dark Theme**: Eye-friendly professional interface
- **Live Preview Pane**: Images, documents, videos
- **Thumbnail Browser**: Visual file scanning
- **Tag Cloud Widget**: Clickable interactive tags
- **Image Detail Panel**: Metadata, AI results, GPS map
- **Progress Dashboard**: Real-time stats, ETA, file counts
- **Search Autocomplete**: Intelligent suggestion engine
- **Batch Operations**: Multi-select, drag-and-drop
- **Recovery Wizard**: Step-by-step guided process

### 🗄️ **Database & History**
- **SQLite Recovery DB**: Track all files, scans, metadata
- **Scan History**: Repeat/modify previous operations
- **Comparison Mode**: Current vs. previous scan analysis
- **Audit Trail**: Complete compliance logging
- **Source Tracking**: Per-file recovery source attribution

### ⚙️ **Automation**
- **Scheduled Scans**: APScheduler integration
- **Workflow Configurations**: Save and reuse settings
- **Batch Recovery**: Queue multiple jobs
- **Automatic Rules**: Recovery actions by file type
- **Alert Notifications**: On-screen warnings + log export

### 🚀 **Performance**
- **Multi-Threaded Scanning**: Parallel processing
- **Optional GPU Acceleration**: CPU fallback default
- **Incremental Scanning**: Resume interrupted operations
- **Sector Caching**: Smart memory management for large drives
- **Priority Zones**: Critical areas first

### 🔐 **Security & Privacy**
- **Encrypted Database**: Cryptography-protected recovery data
- **Secure Deletion**: Wipe original data after recovery
- **Privacy Mode**: Filter sensitive files automatically
- **Data Segregation**: Isolated recovered file storage
- **Full Audit Logging**: Compliance-ready tracking

---

## 🚀 Quick Start

### System Requirements

- Python 3.9+
- Linux-based bootable USB (recommended) or standalone installation
- 4GB+ RAM (8GB+ recommended for AI features)
- System dependencies:
  - The Sleuth Kit (`sleuthkit` package)
  - PhotoRec/TestDisk (`testdisk` package)
  - Scalpel (`scalpel` package)
  - Tesseract OCR (`tesseract-ocr` package)

### Installation

#### 1. Install System Dependencies (Debian/Ubuntu)

```bash
sudo apt-get update
sudo apt-get install -y \
    sleuthkit \
    testdisk \
    scalpel \
    tesseract-ocr \
    python3-dev \
    build-essential
```

#### 2. Install Python Dependencies

```bash
# Clone repository
git clone https://github.com/r22gir/RecoveryForge1.git
cd RecoveryForge1

# Create virtual environment (recommended)
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install Python packages
pip install -r requirements.txt
```

#### 3. Run RecoveryForge

```bash
python -m src.main
```

Or install as package:

```bash
pip install -e .
recoveryforge
```

---

## 📖 Usage Guide

### Basic Recovery Workflow

1. **Launch Application**: Start RecoveryForge GUI
2. **Select Source Drive**: Choose the drive/partition to recover from
3. **Configure Options**: 
   - Select recovery engines (TSK, PhotoRec, Scalpel)
   - Enable AI features (classification, image intelligence)
   - Set output directory
4. **Start Recovery**: Click "Start Recovery" button
5. **Monitor Progress**: Real-time dashboard with ETA and statistics
6. **Browse Results**: 
   - Use thumbnail browser for images
   - Preview files before recovery
   - Search with tags and metadata
7. **Organize & Export**: Auto-organized by type/date/quality or manual organization
8. **View Reports**: HTML/CSV reports with complete analytics

### Advanced Features

#### Image Search
```
Search: "beach sunset people"
Filters: Date: 2023-06-01 to 2023-08-31, Quality: >70%, Camera: Canon
```

#### Ransomware Detection
Enable ransomware detection to automatically identify encrypted files and attempt Shadow Copy recovery.

#### Scheduled Scans
Configure automatic daily/weekly scans with alert notifications.

#### Cloud Recovery
Point to cloud sync folders to recover deleted cloud files from local cache.

---

## 📐 Architecture

### Recovery Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                    UNIFIED SCANNER                          │
└─────────────────┬───────────────────────────────────────────┘
                  │
         ┌────────┴────────┐
         │                 │
    ┌────▼────┐      ┌────▼────┐      ┌─────────┐
    │   TSK   │──────▶│PhotoRec │──────▶│ Scalpel │
    │ Engine  │      │ Engine  │      │ Engine  │
    └────┬────┘      └────┬────┘      └────┬────┘
         │                │                 │
         └────────┬───────┴─────────────────┘
                  │
         ┌────────▼────────┐
         │  Deduplication  │ (SHA-256 + ssdeep)
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │  AI Analysis    │ (Classify + Tag + OCR)
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │ Image Intel     │ (EXIF + YOLOv8 + Scene + Faces)
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │   Validation    │ (Integrity + Quality Score)
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │  Organization   │ (Auto-organize + Folder Tree)
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │  Database Index │ (SQLite FTS5)
         └────────┬────────┘
                  │
         ┌────────▼────────┐
         │   GUI Display   │
         └─────────────────┘
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for detailed architecture documentation.

---

## 🗺️ Development Roadmap

### ✅ Phase 1: Foundation (Week 1-8)
- Project scaffolding ✓
- Core recovery modules (TSK, PhotoRec, Scalpel integration)
- Basic GUI with dark theme
- File scanning and deduplication
- SQLite database foundation

### 🚧 Phase 2: Intelligence Layer (Week 9-16)
- AI file classifier
- Image intelligence system (EXIF, YOLOv8, OCR)
- Smart categorization
- Full-text search engine
- Drive health monitoring

### 📋 Phase 3: Advanced Features (Week 17-28)
- Ransomware detection and recovery
- Cloud integration
- Fragment reassembly
- File repair toolkit
- Timeline reconstruction
- Comprehensive reporting

### 🎯 Phase 4: Production Ready (Week 29-38)
- Performance optimization (GPU, multi-threading)
- Security hardening
- Automation & scheduling
- Bootable USB creation scripts
- Comprehensive testing
- Documentation finalization

**Estimated Total Development Time**: 28-38 weeks

---

## 🤝 Contributing

We welcome contributions! Please follow these guidelines:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes**: Follow existing code style and add tests
4. **Commit your changes**: `git commit -m 'Add amazing feature'`
5. **Push to branch**: `git push origin feature/amazing-feature`
6. **Open a Pull Request**

### Development Setup

```bash
# Install development dependencies
pip install -r requirements.txt
pip install pytest pytest-cov black flake8 mypy

# Run tests
pytest tests/

# Code formatting
black src/ tests/

# Linting
flake8 src/ tests/
mypy src/
```

### Code Style

- Follow PEP 8
- Use type hints
- Write docstrings for all public functions/classes
- Add unit tests for new features

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **The Sleuth Kit (TSK)**: Filesystem analysis foundation
- **PhotoRec/TestDisk**: Signature-based carving
- **Scalpel**: Deep file carving
- **YOLOv8**: Object detection (Ultralytics)
- **PyTorch**: ML framework
- **PyQt6**: Modern GUI framework
- **No More Ransom Project**: Ransomware identification resources (informational)
- All open-source contributors

---

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/r22gir/RecoveryForge1/issues)
- **Documentation**: [docs/](docs/)
- **Discussions**: [GitHub Discussions](https://github.com/r22gir/RecoveryForge1/discussions)

---

## ⚠️ Disclaimer

RecoveryForge is provided "as is" without warranty. Always maintain regular backups. Data recovery is not guaranteed and depends on drive condition and data overwrite status.

---

**Built with ❤️ by the RecoveryForge team**
