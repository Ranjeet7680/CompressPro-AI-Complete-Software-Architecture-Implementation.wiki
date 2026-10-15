# 06 — PDF Processing Engine

The PDF engine relies on PyMuPDF (`fitz`) and PyPDF to handle structural stream optimization, compression presets, and multi-document page operations.

---

## 1. PDF Optimization & Compression Presets

```mermaid
flowchart TD
    InPDF[Source PDF Document] --> CheckEnc{Is Encrypted?}
    CheckEnc -->|Yes| PwdError[Error: PASSWORD_REQUIRED]
    CheckEnc -->|No| Open[Open PyMuPDF Document]
    
    Open --> PresetCheck{Preset Profile}
    PresetCheck -->|Screen| ScreenP[Raster Downsample 72 DPI, Quality 65]
    PresetCheck -->|Balanced| BalP[Raster Downsample 150 DPI, Quality 80]
    PresetCheck -->|Print| PrintP[Preserve 300 DPI Vectors & Fonts]
    
    ScreenP & BalP & PrintP --> Garbage[Garbage Collection Level 4]
    Garbage --> Deflate[Deflate Object Streams]
    Deflate --> Linear[Linearize for Fast Web View]
    Linear --> OutPDF[Write Compressed PDF Artifact]
```

---

## 2. PDF Multi-File Operations

```mermaid
flowchart LR
    subgraph Merging [PDF Merge]
        P1[Doc 1: Pages 1-3]
        P2[Doc 2: Pages 1-5]
        P1 & P2 --> MergeProc[Preserve Sequential Order]
        MergeProc --> MergedOut[Merged Doc: 8 Pages]
    end

    subgraph Splitting [PDF Split & Extract]
        Src[Source Doc: 10 Pages] --> RangeParser[Parse Range '1-3, 7']
        RangeParser --> SplitOut[Extracted Doc: 4 Pages]
    end
```\n