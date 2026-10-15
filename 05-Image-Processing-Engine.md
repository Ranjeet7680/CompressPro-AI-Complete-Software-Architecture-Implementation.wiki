# 05 — Image Processing Engine

Powered by Pillow (PIL) and libvips, the image module delivers deterministic compression, format conversions, and metadata-aware transformations.

---

## 1. Image Processing & Optimization Flow

```mermaid
flowchart TD
    In[Input Image File] --> Decode[Pillow Decoder]
    Decode --> EXIF[Auto-Orient EXIF Orientation]
    EXIF --> OpCheck{Operation Selector}
    
    OpCheck -->|image.compress| Comp[Quantize & WebP/JPEG Quality]
    OpCheck -->|image.resize| Resize[Lanczos Bounded Resampling]
    OpCheck -->|image.convert| Conv[Format & Channel Conversion]
    OpCheck -->|image.crop| Crop[Bounding Box Crop]
    OpCheck -->|image.rotate| Rot[Pixel Rotation 90/180/270]
    
    Comp & Resize & Conv & Crop & Rot --> AlphaCheck{Target Format Has Alpha?}
    AlphaCheck -->|No e.g. JPEG| Flatten[Flatten onto Background Canvas]
    AlphaCheck -->|Yes e.g. PNG/WebP| KeepAlpha[Retain RGBA Channel]
    
    Flatten & KeepAlpha --> StripEXIF[Strip GPS / Private EXIF]
    StripEXIF --> Encode[Save with Format Optimization]
    Encode --> Verify[Re-Decode & Dimension Sanity Gate]
```

---

## 2. Transparency Flattening Architecture

```mermaid
flowchart LR
    RGBA[Source RGBA Image] --> Split[Split Color & Alpha Mask]
    Split --> Canvas[Create Solid RGB Canvas #FFFFFF]
    Canvas --> Paste[Paste Source using Alpha as Mask]
    Paste --> RGB[Output 24-bit JPEG Artifact]
```\n