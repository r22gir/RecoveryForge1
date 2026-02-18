# RecoveryForge UI Design Specification

**Version:** 1.0  
**Last Updated:** 2024  
**Framework:** PyQt6  
**Design Philosophy:** Dark theme, modern, accessibility-first, data-dense but clean

---

## Table of Contents

1. [Design System](#design-system)
2. [Layout Wireframes](#layout-wireframes)
3. [UX Flow](#ux-flow)
4. [Accessibility](#accessibility)
5. [Component Library](#component-library)
6. [Icon Design](#icon-design)
7. [Animation & Transitions](#animation--transitions)

---

## Design System

### Color Palette (Dark Theme)

#### Primary Colors
```
Background (Primary):    #1E1E2E  (rgb: 30, 30, 46)
Background (Secondary):  #2A2A3E  (rgb: 42, 42, 62)
Background (Tertiary):   #363650  (rgb: 54, 54, 80)
Surface (Elevated):      #3D3D56  (rgb: 61, 61, 86)
```

#### Accent Colors
```
Primary Accent:          #7AA2F7  (Blue - primary actions, links)
Success:                 #9ECE6A  (Green - success states, health)
Warning:                 #E0AF68  (Yellow - warnings, attention)
Error:                   #F7768E  (Red - errors, critical alerts)
Info:                    #7DCFFF  (Cyan - information, tips)
```

#### Text Colors
```
Text (Primary):          #C0CAF5  (rgb: 192, 202, 245)
Text (Secondary):        #9AA5CE  (rgb: 154, 165, 206)
Text (Disabled):         #565F89  (rgb: 86, 95, 137)
Text (Muted):            #787C99  (rgb: 120, 124, 153)
```

#### Status Colors
```
Recovered (Complete):    #9ECE6A  (Green)
Recovering (Progress):   #7AA2F7  (Blue)
Failed:                  #F7768E  (Red)
Pending:                 #9AA5CE  (Gray)
Encrypted/Damaged:       #E0AF68  (Yellow)
```

#### Semantic Colors
```
Link:                    #7AA2F7
Link (Hover):            #89B4FA
Border:                  #4A4A62
Divider:                 #33334A
Shadow:                  rgba(0, 0, 0, 0.3)
Overlay:                 rgba(0, 0, 0, 0.6)
```

### Typography

#### Font Stack
```
Primary Font:    'Inter', 'Segoe UI', 'Roboto', system-ui, sans-serif
Monospace Font:  'JetBrains Mono', 'Fira Code', 'Consolas', monospace
```

#### Font Sizes
```
Hero (h1):       32px / 2.0rem   (weight: 700)
Title (h2):      24px / 1.5rem   (weight: 600)
Heading (h3):    20px / 1.25rem  (weight: 600)
Subheading (h4): 18px / 1.125rem (weight: 500)
Body:            14px / 0.875rem (weight: 400)
Caption:         12px / 0.75rem  (weight: 400)
Label:           13px / 0.8125rem(weight: 500)
Code:            13px / 0.8125rem(weight: 400, monospace)
```

#### Line Heights
```
Tight:   1.25
Normal:  1.5
Relaxed: 1.75
Loose:   2.0
```

### Spacing System (8px base)

```
xs:   4px   (0.25rem)
sm:   8px   (0.5rem)
md:   16px  (1rem)
lg:   24px  (1.5rem)
xl:   32px  (2rem)
2xl:  48px  (3rem)
3xl:  64px  (4rem)
```

### Border & Radius

```
Border Width:    1px (standard), 2px (focus)
Border Radius:
  - Small:       4px  (buttons, inputs)
  - Medium:      8px  (cards, panels)
  - Large:       12px (modals, containers)
  - Circle:      50% (avatars, badges)
```

### Elevation (Shadows)

```
Level 0:  none
Level 1:  0 1px 3px rgba(0, 0, 0, 0.2)
Level 2:  0 4px 6px rgba(0, 0, 0, 0.25)
Level 3:  0 10px 15px rgba(0, 0, 0, 0.3)
Level 4:  0 20px 25px rgba(0, 0, 0, 0.35)
```

---

## Layout Wireframes

### 1. Dashboard (Main View)

```
┌─────────────────────────────────────────────────────────────────────────┐
│ RecoveryForge                                    [?] [Settings] [Min][X]│
├─────────────────────────────────────────────────────────────────────────┤
│┌───────────┐┌──────────────────────────────────────────────────────────┐│
││           ││  Search: [🔍 Search files, tags, metadata...        ] [🔽]││
││  [Home]   ││                                                            ││
││           ││  ┌──────────────────┐  ┌──────────────────┐              ││
││  [Files]  ││  │   Total Files    │  │  Recovery Status │              ││
││           ││  │                  │  │                  │              ││
││ [Images]  ││  │   12,847 Files   │  │   ███████░░  78% │              ││
││           ││  │   42.3 GB        │  │                  │              ││
││ [Recover] ││  └──────────────────┘  └──────────────────┘              ││
││           ││                                                            ││
││ [History] ││  ┌──────────────────────────────────────────────────────┐││
││           ││  │  Recent Activity                                      │││
││ [Health]  ││  │  ───────────────                                      │││
││           ││  │  ✓ Completed scan of /dev/sda1       2 mins ago       │││
││ [Reports] ││  │  ⟳ Processing AI classification...   In progress      │││
││           ││  │  ✓ Recovered 3,421 images            15 mins ago      │││
│└───────────┘│  └──────────────────────────────────────────────────────┘││
│             │                                                            ││
│             │  ┌─────────────────┬─────────────────┬─────────────────┐ ││
│             │  │  File Types     │  Drive Health   │  Top Tags       │ ││
│             │  │  ─────────────  │  ───────────    │  ─────────      │ ││
│             │  │  Images:  7,234 │  Status: GOOD   │  #vacation 234  │ ││
│             │  │  Docs:    2,109 │  Temp:   42°C   │  #family   189  │ ││
│             │  │  Videos:  1,876 │  Health: 95%    │  #beach    156  │ ││
│             │  │  Audio:     892 │  Read Err: 0    │  #sunset   142  │ ││
│             │  └─────────────────┴─────────────────┴─────────────────┘ ││
│             └────────────────────────────────────────────────────────────┘│
├─────────────────────────────────────────────────────────────────────────┤
│ Status: Ready | Last Scan: 2024-01-15 14:32 | 42.3 GB / 128 GB Free    │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2. File Browser

```
┌─────────────────────────────────────────────────────────────────────────┐
│ File Browser                                    [View: Grid] [Sort: Date]│
├─────────────────────────────────────────────────────────────────────────┤
│ Path: /recovery/2024-01-15/documents/              [↑] [⌂] [Filter ▾]  │
├─────────────────────────────────────────────────────────────────────────┤
│┌─────────┬───────────────────────────────────────┬──────────┬──────────┐│
││[✓] Name │ Type                                  │ Size     │ Modified ││
│├─────────┼───────────────────────────────────────┼──────────┼──────────┤│
││[ ] 📄 report.pdf                                │ 2.4 MB   │ 2024-01  ││
││[ ] 📊 spreadsheet.xlsx                          │ 856 KB   │ 2024-01  ││
││[✓] 📝 document.docx                             │ 124 KB   │ 2023-12  ││
││[ ] 🖼️ photo.jpg                                  │ 3.2 MB   │ 2023-11  ││
││[ ] 📁 subfolder/                                │ --       │ 2023-10  ││
││[ ] 📄 invoice.pdf [⚠️ Partial]                   │ 512 KB   │ 2023-09  ││
││[ ] 🎵 audio.mp3                                 │ 4.8 MB   │ 2023-08  ││
││[✓] 🎬 video.mp4                                 │ 45.2 MB  │ 2023-07  ││
││[ ] 📄 resume.pdf [✓ Perfect]                    │ 89 KB    │ 2023-06  ││
││[ ] 📊 data.csv                                  │ 1.2 MB   │ 2023-05  ││
│└─────────┴───────────────────────────────────────┴──────────┴──────────┘│
│                                                                           │
│ Selected: 2 files (45.3 MB)                                              │
│ [Recover Selected] [Preview] [Delete] [Export List]          [Page 1/42]│
└─────────────────────────────────────────────────────────────────────────┘
```

### 3. Image Browser (Grid View)

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Image Browser                      [Grid] [List] | Quality: All ▾       │
├─────────────────────────────────────────────────────────────────────────┤
│ Filters: [Date ▾] [Camera ▾] [Location ▾] [Tags ▾] [Quality ▾] [Clear] │
├─────────────────────────────────────────────────────────────────────────┤
│┌─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┐ │
││┌───────┐│┌───────┐│┌───────┐│┌───────┐│┌───────┐│┌───────┐│┌───────┐│ │
│││ [IMG] ││││ [IMG] ││││ [IMG] ││││ [IMG] ││││ [IMG] ││││ [IMG] ││││ [IMG] ││ │
│││       ││││       ││││       ││││       ││││       ││││       ││││       ││ │
│││  [✓]  ││││       ││││       ││││       ││││  [✓]  ││││       ││││       ││ │
││└───────┘││└───────┘││└───────┘││└───────┘││└───────┘││└───────┘││└───────┘│ │
││ 95%  3MB││ 87%  2MB││ 92%  4MB││ 78%  1MB││ 99%  5MB││ 65%  2MB││ 88%  3MB│ │
│├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┤ │
││┌───────┐│┌───────┐│┌───────┐│┌───────┐│┌───────┐│┌───────┐│┌───────┐│ │
│││ [IMG] ││││ [IMG] ││││ [IMG] ││││ [IMG] ││││ [IMG] ││││ [IMG] ││││ [IMG] ││ │
│││       ││││       ││││       ││││       ││││       ││││       ││││       ││ │
│││       ││││       ││││  [✓]  ││││       ││││       ││││       ││││       ││ │
││└───────┘││└───────┘││└───────┘││└───────┘││└───────┘││└───────┘││└───────┘│ │
││ 91%  2MB││ 73%  1MB││ 96%  6MB││ 82%  2MB││ 89%  3MB││ 94%  4MB││ 76%  2MB│ │
│└─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┘ │
│                                                                           │
│ Showing 1-14 of 7,234 images | Selected: 3 (12 MB)    [◀ Prev] [Next ▶]│
│ [Recover Selected] [View Details] [Slideshow] [Export]                  │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4. Recovery Wizard

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Recovery Wizard                                              Step 2 of 5 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ●───────●───────○───────○───────○                                      │
│  Source  Options  Scan    Review  Complete                               │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  Configure Recovery Options                                     │    │
│  │  ──────────────────────────────                                 │    │
│  │                                                                  │    │
│  │  Recovery Engines (Select one or more):                         │    │
│  │    [✓] The Sleuth Kit (TSK)     - Filesystem-aware recovery    │    │
│  │    [✓] PhotoRec                 - Signature-based carving      │    │
│  │    [✓] Scalpel                  - Deep file carving            │    │
│  │                                                                  │    │
│  │  AI Features:                                                   │    │
│  │    [✓] File Classification      - Auto-categorize files        │    │
│  │    [✓] Image Intelligence       - EXIF, objects, faces         │    │
│  │    [✓] OCR Text Extraction      - Extract text from images     │    │
│  │    [ ] Ransomware Detection     - Entropy & pattern analysis   │    │
│  │                                                                  │    │
│  │  Output Directory:                                              │    │
│  │    [/mnt/recovery/output              ] [Browse...]            │    │
│  │                                                                  │    │
│  │  Advanced Options:                                              │    │
│  │    [✓] Deduplication            Quality Threshold: [70%]       │    │
│  │    [✓] Auto-organize            [ ] Skip encrypted files       │    │
│  │                                                                  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                           │
│  [◀ Back]                                          [Skip]  [Next: Scan ▶]│
└─────────────────────────────────────────────────────────────────────────┘
```

### 5. Settings Panel

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Settings                                                          [X]    │
├───────────┬─────────────────────────────────────────────────────────────┤
│ General   │  Theme                                                      │
│ Recovery  │    ● Dark Theme  ○ Light Theme  ○ System Default           │
│ AI/ML     │                                                             │
│ Display   │  Language                                                   │
│ Storage   │    [English (US)              ▾]                            │
│ Security  │                                                             │
│ Advanced  │  Notifications                                              │
│           │    [✓] Show desktop notifications                           │
│           │    [✓] Play sound on completion                             │
│           │    [ ] Email alerts (requires SMTP setup)                   │
│           │                                                             │
│           │  ──────────────────────────────────────────────────────────│
│           │                                                             │
│           │  Recovery Settings                                          │
│           │    Default Output Directory:                                │
│           │      [/mnt/recovery/            ] [Browse...]              │
│           │                                                             │
│           │    [ ] Auto-start recovery on drive detection               │
│           │    [✓] Save recovery history                                │
│           │    [✓] Verify recovered files                               │
│           │                                                             │
│           │  Performance                                                │
│           │    Thread Count: [Auto (8 cores)  ▾]                        │
│           │    Memory Limit: [4096 MB        ▾]                         │
│           │    [ ] Enable GPU acceleration (experimental)               │
│           │                                                             │
│           │                                                             │
│           │                              [Restore Defaults] [Apply] [OK]│
└───────────┴─────────────────────────────────────────────────────────────┘
```

### 6. Image Detail Panel (Split View)

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Image Details                                    IMG_2847.jpg      [X]  │
├─────────────────────────────────────────┬───────────────────────────────┤
│                                         │ Metadata                      │
│                                         │ ────────                      │
│                                         │ File: IMG_2847.jpg            │
│           ┌─────────────────┐           │ Size: 3.2 MB                  │
│           │                 │           │ Dimensions: 4032×3024         │
│           │                 │           │ Quality Score: 95%            │
│           │   [PREVIEW]     │           │                               │
│           │                 │           │ EXIF Data                     │
│           │     IMAGE       │           │ ─────────                     │
│           │                 │           │ Camera: Canon EOS 5D Mark IV  │
│           │                 │           │ Lens: EF 24-70mm f/2.8        │
│           │                 │           │ Date: 2023-07-15 14:23:17     │
│           │                 │           │ ISO: 400                      │
│           └─────────────────┘           │ Aperture: f/5.6               │
│                                         │ Shutter: 1/250s               │
│  [◀ Prev] [Slideshow] [Zoom] [Next ▶] │ Focal Length: 50mm            │
│                                         │                               │
│                                         │ Location                      │
│                                         │ ────────                      │
│                                         │ GPS: 33.8688° N, 151.2093° E  │
│                                         │ 📍 Sydney, NSW, Australia     │
│                                         │ [View on Map]                 │
│                                         │                               │
│                                         │ AI Analysis                   │
│                                         │ ───────────                   │
│                                         │ Scene: Beach, Outdoor, Sunset │
│                                         │ Objects: Person(2), Dog(1),   │
│                                         │          Ocean, Sky           │
│                                         │ Colors: #FF7F50 #4682B4       │
│                                         │         #FFD700 #2E8B57       │
│                                         │                               │
│                                         │ Tags                          │
│                                         │ ────                          │
│                                         │ #vacation #beach #sunset      │
│                                         │ #family #sydney #summer       │
│                                         │ [+Add Tag]                    │
│                                         │                               │
│                                         │ Recovery Info                 │
│                                         │ ─────────────                 │
│                                         │ Source: PhotoRec              │
│                                         │ Status: ✓ Complete            │
│                                         │ Confidence: 98%               │
├─────────────────────────────────────────┴───────────────────────────────┤
│ [Recover] [Delete] [Export Metadata] [Similar Images]           [Close] │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7. Tag Cloud Widget

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Tag Explorer                                           [Refresh] [Edit]  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│   #vacation (234)          #family (189)         #beach (156)            │
│                                                                           │
│        #sunset (142)   #summer (128)   #birthday (112)                   │
│                                                                           │
│   #wedding (98)    #travel (87)    #nature (76)    #food (65)           │
│                                                                           │
│        #portrait (54)  #landscape (48)  #city (42)  #night (38)         │
│                                                                           │
│   #macro (31)  #wildlife (28)  #architecture (24)  #sports (22)         │
│                                                                           │
│        #pet (19)  #party (16)  #concert (14)  #art (12)                 │
│                                                                           │
│   #winter (10)  #autumn (9)  #spring (8)  #documents (7)                │
│                                                                           │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │ Selected: #beach (156 items)                                     │  │
│  │ Common co-tags: #vacation #sunset #summer #ocean                 │  │
│  │ [View All] [Create Smart Collection]                             │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  Search tags: [🔍 Filter tags...                              ]          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8. Search Bar (Expanded with Autocomplete)

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🔍 [beach sunset people 2023                                     ] [⌕] │
├─────────────────────────────────────────────────────────────────────────┤
│  Suggestions:                                                             │
│  ────────────                                                             │
│  🏷️  #beach (156 matches)                                                │
│  🏷️  #sunset (142 matches)                                               │
│  🏷️  #people (89 matches)                                                │
│                                                                           │
│  Recent Searches:                                                         │
│  ────────────────                                                         │
│  🕐  vacation photos 2023                                                │
│  🕐  documents pdf invoice                                               │
│  🕐  camera:canon quality:>90                                            │
│                                                                           │
│  Smart Filters:                                                           │
│  ──────────────                                                           │
│  📅  Date: [2023-01-01] to [2023-12-31]                                  │
│  📷  Camera: [All ▾]         Quality: [All ▾]                            │
│  📊  File Type: [Images ▾]   Size: [Any ▾]                               │
│  📍  Location: [             ]                                            │
│                                                                           │
│  Advanced Query Builder: [Click to expand]                               │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## UX Flow

### Complete Recovery Session Flow

```
START
  │
  ├─► Launch Application
  │     │
  │     ├─► Dashboard loads with system status
  │     └─► Check for connected drives
  │
  ├─► Drive Selection
  │     │
  │     ├─► User clicks "New Recovery" or "Recovery Wizard"
  │     ├─► System scans for available drives
  │     ├─► Display drive list with health info
  │     └─► User selects source drive → NEXT
  │
  ├─► Configuration (Wizard Step 2)
  │     │
  │     ├─► Select recovery engines (TSK/PhotoRec/Scalpel)
  │     ├─► Enable AI features (optional)
  │     ├─► Choose output directory
  │     ├─► Set filters (file types, dates, size)
  │     └─► Configure advanced options → NEXT
  │
  ├─► Pre-Scan Validation
  │     │
  │     ├─► Check output directory space
  │     ├─► Verify drive read permissions
  │     ├─► Display estimated time & space required
  │     └─► User confirms → START SCAN
  │
  ├─► Recovery Process
  │     │
  │     ├─► Real-time progress dashboard
  │     │     ├─► Overall progress bar
  │     │     ├─► Current engine status
  │     │     ├─► Files found counter (live)
  │     │     ├─► ETA display
  │     │     └─► Pause/Resume/Cancel buttons
  │     │
  │     ├─► Stage 1: Filesystem scan (TSK)
  │     ├─► Stage 2: Signature carving (PhotoRec)
  │     ├─► Stage 3: Deep carving (Scalpel)
  │     ├─► Stage 4: Deduplication
  │     ├─► Stage 5: AI classification (if enabled)
  │     ├─► Stage 6: Image intelligence (if enabled)
  │     └─► Stage 7: Database indexing
  │
  ├─► Results Review
  │     │
  │     ├─► Automatic navigation to results view
  │     ├─► Summary statistics displayed
  │     │     ├─► Total files recovered
  │     │     ├─► Success rate percentage
  │     │     ├─► File type breakdown
  │     │     └─► Quality distribution
  │     │
  │     ├─► User browses results
  │     │     ├─► Grid view for images
  │     │     ├─► List view for documents
  │     │     ├─► Preview panel
  │     │     └─► Filter & search
  │     │
  │     └─► User selects files to recover
  │
  ├─► File Selection & Recovery
  │     │
  │     ├─► User marks files (checkboxes)
  │     ├─► Bulk actions available
  │     │     ├─► Select by type
  │     │     ├─► Select by quality
  │     │     ├─► Select by date range
  │     │     └─► Select by tag
  │     │
  │     ├─► User clicks "Recover Selected"
  │     ├─► Choose final output location
  │     ├─► Confirm organization structure
  │     └─► Files copied to destination
  │
  ├─► Post-Recovery
  │     │
  │     ├─► Verification step (optional)
  │     ├─► Generate recovery report
  │     │     ├─► HTML report with stats
  │     │     ├─► CSV export of file list
  │     │     └─► PDF summary
  │     │
  │     ├─► Save recovery session to history
  │     └─► User prompted for next action
  │           ├─► Start new recovery
  │           ├─► Browse recovered files
  │           └─► Exit application
  │
END
```

### Image Browser Interaction Flow

```
User opens Image Browser
  │
  ├─► Initial view: Grid of thumbnails
  │     │
  │     ├─► Hover: Show quick info tooltip
  │     │     ├─► Filename
  │     │     ├─► Size & dimensions
  │     │     ├─► Quality score
  │     │     └─► Primary tags
  │     │
  │     └─► Click thumbnail
  │           │
  │           ├─► Single click: Select (checkbox)
  │           └─► Double click: Open detail view
  │
  ├─► Detail View opens
  │     │
  │     ├─► Large preview on left
  │     ├─► Metadata panel on right
  │     ├─► Navigation: Prev/Next buttons
  │     ├─► Actions: Recover/Delete/Export
  │     │
  │     └─► User can:
  │           ├─► View full EXIF data
  │           ├─► See AI-detected objects
  │           ├─► Browse location on map
  │           ├─► Add/remove tags
  │           ├─► Find similar images
  │           └─► Start slideshow
  │
  ├─► Filtering & Search
  │     │
  │     ├─► User applies filters
  │     │     ├─► Date range picker
  │     │     ├─► Camera/lens selector
  │     │     ├─► Quality slider
  │     │     ├─► Location filter
  │     │     └─► Tag selector
  │     │
  │     ├─► Results update in real-time
  │     └─► Filter count shown in UI
  │
  └─► Batch Operations
        │
        ├─► Select multiple images
        ├─► Right-click context menu
        │     ├─► Recover selected
        │     ├─► Add to collection
        │     ├─► Bulk tag editing
        │     ├─► Export metadata
        │     └─► Delete selected
        │
        └─► Confirm action → Execute
```

---

## Accessibility

### WCAG 2.1 Level AA Compliance

#### Color Contrast
- **Text on Background**: Minimum 4.5:1 ratio
- **Large Text (18px+)**: Minimum 3:1 ratio
- **UI Components**: Minimum 3:1 ratio against adjacent colors
- **Status indicators**: Never rely on color alone (use icons + text)

#### Keyboard Navigation
```
Tab:            Navigate forward through interactive elements
Shift+Tab:      Navigate backward
Enter/Space:    Activate buttons, checkboxes, links
Arrow Keys:     Navigate within lists, grids, menus
Escape:         Close modals, cancel operations
Ctrl+F:         Focus search bar
Ctrl+S:         Quick save/recover
Ctrl+A:         Select all items
Ctrl+Z:         Undo last action
F1:             Open help/documentation
```

#### Screen Reader Support
- **Semantic HTML**: Proper heading hierarchy (h1 → h2 → h3)
- **ARIA Labels**: All interactive elements labeled
- **Live Regions**: Announce status changes
  - Recovery progress updates
  - File count changes
  - Error messages
- **Alt Text**: All images have descriptive alternatives
- **Focus Management**: Logical tab order, visible focus indicators

#### Visual Accessibility
- **Font Scaling**: Support 200% zoom without content loss
- **Focus Indicators**: 2px solid border, high contrast color
- **Animation Control**: Respect prefers-reduced-motion
- **Adjustable UI**: User can increase font size in settings
- **Icon Labels**: Always pair icons with text labels

#### Cognitive Accessibility
- **Clear Language**: Avoid jargon, provide tooltips
- **Consistent Layout**: Same elements in same locations
- **Error Prevention**: Confirmation dialogs for destructive actions
- **Progress Indicators**: Always show operation status
- **Undo/Redo**: Support for reversible actions

#### Internationalization (i18n)
- **RTL Support**: Layout adapts for right-to-left languages
- **Date/Time Formats**: Locale-aware formatting
- **Number Formats**: Respect regional preferences
- **String Externalization**: All UI text in language files

---

## Component Library

### Buttons

#### Primary Button
```python
Style:
  Background: #7AA2F7
  Text: #FFFFFF
  Border: none
  Radius: 4px
  Padding: 8px 16px
  Font: 13px, weight 500
  
States:
  Hover:   Background: #89B4FA, Elevation: Level 1
  Active:  Background: #6B8FD6
  Focus:   Outline: 2px solid #7DCFFF
  Disabled: Background: #565F89, Text: #787C99
```

#### Secondary Button
```python
Style:
  Background: transparent
  Text: #7AA2F7
  Border: 1px solid #4A4A62
  Radius: 4px
  Padding: 8px 16px
  
States:
  Hover:   Background: #2A2A3E, Border: #7AA2F7
  Active:  Background: #363650
  Focus:   Outline: 2px solid #7DCFFF
```

#### Icon Button
```python
Style:
  Size: 32×32px
  Icon: 20×20px
  Background: transparent
  Radius: 4px
  
States:
  Hover:   Background: #2A2A3E
  Active:  Background: #363650
```

### Input Fields

#### Text Input
```python
Style:
  Background: #2A2A3E
  Border: 1px solid #4A4A62
  Text: #C0CAF5
  Placeholder: #787C99
  Radius: 4px
  Padding: 8px 12px
  Height: 36px
  
States:
  Focus:   Border: 2px solid #7AA2F7
  Error:   Border: 2px solid #F7768E
  Success: Border: 2px solid #9ECE6A
  Disabled: Background: #363650, Text: #565F89
```

#### Search Input
```python
Style:
  Icon: 🔍 on left, 16×16px
  Clear button: × on right (when text present)
  Autocomplete dropdown: Opens below
  Background: #2A2A3E
  Height: 40px
```

### Cards & Panels

#### Card
```python
Style:
  Background: #2A2A3E
  Border: 1px solid #4A4A62
  Radius: 8px
  Padding: 16px
  Elevation: Level 1
  
Variants:
  Elevated: Elevation: Level 2
  Interactive: Hover: Elevation: Level 3
  Outlined: No elevation, 1px border
```

#### Panel
```python
Style:
  Background: #363650
  Border: none
  Radius: 8px
  Padding: 20px
  Elevation: Level 2
```

### Progress Indicators

#### Linear Progress Bar
```python
Style:
  Height: 8px
  Background: #363650
  Fill: #7AA2F7
  Radius: 4px
  
With Label:
  Show percentage above bar
  Font: 12px, weight 500
```

#### Circular Progress (Spinner)
```python
Style:
  Size: 24×24px (small), 40×40px (medium), 64×64px (large)
  Color: #7AA2F7
  Thickness: 3px
  Animation: Smooth rotation
```

### Tables

#### Data Table
```python
Style:
  Header:
    Background: #2A2A3E
    Text: #9AA5CE, weight 600
    Border-bottom: 2px solid #4A4A62
    Height: 44px
    
  Row:
    Background: #1E1E2E (alternate: #2A2A3E)
    Height: 52px
    Border-bottom: 1px solid #33334A
    
  Cell:
    Padding: 12px 16px
    Text: #C0CAF5
    
  States:
    Hover: Background: #363650
    Selected: Background: #3D3D56, Border-left: 3px solid #7AA2F7
    
  Sorting:
    Clickable headers
    Arrow indicator: ▲ ascending, ▼ descending
```

### Modals & Dialogs

#### Modal
```python
Style:
  Overlay: rgba(0, 0, 0, 0.6)
  Container: Background: #2A2A3E
  Border: 1px solid #4A4A62
  Radius: 12px
  Elevation: Level 4
  Max-width: 600px
  
Header:
  Padding: 20px
  Border-bottom: 1px solid #4A4A62
  Title: 20px, weight 600
  
Body:
  Padding: 20px
  Max-height: calc(100vh - 200px)
  Overflow: auto
  
Footer:
  Padding: 16px 20px
  Border-top: 1px solid #4A4A62
  Buttons: Right-aligned
```

### Tooltips

#### Standard Tooltip
```python
Style:
  Background: #3D3D56
  Text: #C0CAF5, 12px
  Padding: 6px 10px
  Radius: 4px
  Elevation: Level 3
  Arrow: 6px triangle
  
Behavior:
  Delay: 500ms
  Position: Auto (prefer top/bottom)
  Max-width: 250px
```

### Badges & Tags

#### Badge
```python
Style:
  Height: 20px
  Padding: 2px 8px
  Radius: 10px (pill shape)
  Font: 11px, weight 500
  
Variants:
  Default: Background: #4A4A62, Text: #C0CAF5
  Primary: Background: #7AA2F7, Text: #FFFFFF
  Success: Background: #9ECE6A, Text: #1E1E2E
  Warning: Background: #E0AF68, Text: #1E1E2E
  Error:   Background: #F7768E, Text: #FFFFFF
```

#### Tag (Clickable)
```python
Style:
  Height: 28px
  Padding: 4px 12px
  Radius: 4px
  Background: #363650
  Border: 1px solid #4A4A62
  Font: 13px
  
States:
  Hover: Background: #3D3D56, Border: #7AA2F7
  Active: Background: #7AA2F7, Text: #FFFFFF
  
With Close:
  × button on right, 16×16px
```

---

## Icon Design

### Icon System Specifications

#### Grid & Sizing
```
Base Grid:    24×24px
Stroke Width: 2px (standard), 1.5px (fine detail)
Padding:      2px internal padding from edge
Sizes:        16px (small), 20px (medium), 24px (large), 32px (xlarge)
```

#### Style Guidelines
- **Line-based**: Outline style, not filled
- **Rounded Corners**: 2px radius on line ends
- **Consistent Weight**: 2px stroke throughout
- **Optical Balance**: Adjust for visual weight
- **Pixel-Perfect**: Aligned to pixel grid

#### Icon Categories & Examples

```
Navigation Icons:
  home       ⌂   House outline
  folder     📁  Folder outline
  image      🖼️   Picture frame
  file       📄  Document corner-fold
  search     🔍  Magnifying glass
  settings   ⚙️   Gear
  
Action Icons:
  play       ▶   Right triangle
  pause      ‖   Two vertical bars
  stop       ■   Square
  refresh    ⟳   Circular arrow
  download   ↓   Down arrow to tray
  upload     ↑   Up arrow from tray
  delete     🗑️   Trash can
  edit       ✎   Pencil
  save       💾  Floppy disk
  
Status Icons:
  check      ✓   Checkmark
  cross      ✗   X mark
  warning    ⚠️   Triangle with !
  info       ℹ️   Circle with i
  error      ⊗   Circle with X
  
File Type Icons:
  image      🖼️   Mountain landscape
  video      🎬  Film clapperboard
  audio      🎵  Musical note
  document   📄  Paper with lines
  pdf        📕  Red document
  archive    📦  Box
```

#### Color Usage
```
Default State:   #9AA5CE (secondary text color)
Hover State:     #C0CAF5 (primary text color)
Active State:    #7AA2F7 (primary accent)
Disabled State:  #565F89 (disabled text color)

Semantic Colors:
  Success: #9ECE6A
  Warning: #E0AF68
  Error:   #F7768E
  Info:    #7DCFFF
```

---

## Animation & Transitions

### Timing Functions

```css
ease-out:        cubic-bezier(0.0, 0.0, 0.2, 1)    /* Fast start, slow end */
ease-in:         cubic-bezier(0.4, 0.0, 1, 1)      /* Slow start, fast end */
ease-in-out:     cubic-bezier(0.4, 0.0, 0.2, 1)    /* Smooth both ends */
linear:          cubic-bezier(0.0, 0.0, 1, 1)      /* Constant speed */
```

### Duration Scale

```
instant:    0ms     (no animation)
fast:       100ms   (micro-interactions)
normal:     200ms   (standard transitions)
slow:       300ms   (panel slides, modals)
slower:     500ms   (page transitions)
```

### Common Transitions

#### Button Interactions
```
Property: background-color, transform
Duration: 100ms
Timing:   ease-out

Hover:
  Scale: 1.02
  Elevation: +1 level
  
Active:
  Scale: 0.98
```

#### Panel Slide-In
```
Property: transform, opacity
Duration: 300ms
Timing:   ease-out

From:  translateX(-100%), opacity: 0
To:    translateX(0), opacity: 1
```

#### Modal Fade-In
```
Overlay:
  Property: opacity
  Duration: 200ms
  From: 0
  To: 0.6
  
Container:
  Property: transform, opacity
  Duration: 300ms
  Timing: ease-out
  From: translateY(-20px), opacity: 0
  To: translateY(0), opacity: 1
```

#### Loading Spinner
```
Property: transform (rotate)
Duration: 1000ms
Timing:   linear
Loop:     infinite

Animation: 0deg → 360deg
```

#### Progress Bar Fill
```
Property: width
Duration: 400ms
Timing:   ease-out

Update on value change
Smooth transition between states
```

#### Tooltip Appearance
```
Property: opacity, transform
Duration: 200ms
Timing:   ease-out
Delay:    500ms (before showing)

From: translateY(-5px), opacity: 0
To:   translateY(0), opacity: 1
```

#### Dropdown Menu
```
Property: max-height, opacity
Duration: 250ms
Timing:   ease-out

From: max-height: 0, opacity: 0
To:   max-height: 400px, opacity: 1
```

### Animation Best Practices

1. **Respect User Preferences**
   ```python
   if user_prefers_reduced_motion:
       disable_all_animations()
       use_instant_transitions()
   ```

2. **Performance**
   - Animate `transform` and `opacity` (GPU-accelerated)
   - Avoid animating `width`, `height`, `top`, `left`
   - Use `will-change` for performance hints

3. **Feedback**
   - Every user action should have immediate visual feedback
   - Loading states for operations > 300ms
   - Progress indicators for operations > 2 seconds

4. **Continuity**
   - Maintain spatial relationships during animations
   - Objects should move along logical paths
   - Exit animations should mirror entry animations

5. **Attention Management**
   - Use animation to guide user attention
   - Highlight changes with subtle pulses
   - Don't animate everything simultaneously

### Micro-Interactions

```
Checkbox:
  ☐ → ☑  Scale pulse (1 → 1.1 → 1), 150ms
  
Toggle Switch:
  Handle slides with ease-out, 200ms
  Background color transition, 200ms
  
File Selection:
  Border color change + scale (1 → 1.02), 100ms
  
Tag Click:
  Background change, 150ms
  Ripple effect from click point
  
Drag & Drop:
  Lift: Scale 1.05, elevation +2, 150ms
  Hover: Highlight drop zone, pulsing border
  Drop: Scale back to 1, 200ms
```

---

## Implementation Notes

### PyQt6 Specific Considerations

```python
# QSS (Qt Style Sheet) example for dark theme
app.setStyleSheet("""
    QMainWindow {
        background-color: #1E1E2E;
    }
    QPushButton {
        background-color: #7AA2F7;
        color: #FFFFFF;
        border: none;
        border-radius: 4px;
        padding: 8px 16px;
        font-size: 13px;
        font-weight: 500;
    }
    QPushButton:hover {
        background-color: #89B4FA;
    }
    QPushButton:pressed {
        background-color: #6B8FD6;
    }
    /* ... additional styles ... */
""")
```

### Responsive Breakpoints

```
Small:   < 1024px   (Simplified layout, stack panels)
Medium:  1024-1440px (Standard layout)
Large:   > 1440px   (Expanded layout, more content visible)
```

### Performance Targets

```
Initial Load:      < 2 seconds
Page Transition:   < 300ms
Search Response:   < 100ms (instant feedback)
Thumbnail Load:    Progressive (visible first)
Smooth Scrolling:  60 FPS minimum
```

---

**End of UI Design Specification**
