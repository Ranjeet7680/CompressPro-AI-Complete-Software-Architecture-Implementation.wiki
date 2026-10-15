# 07 — Video Processing Engine

The video processing engine harnesses bundled FFmpeg v7.1 and ffprobe via strictly constructed argument lists for reliable transcoding and trimming.

---

## 1. Video Probe & Stream Inspection Pipeline

```mermaid
flowchart TD
    InVid[Source Video File] --> Probe[FFmpeg Probe Parser]
    Probe --> Streams{Stream Extractor}
    
    Streams --> VStream[Video Stream: Codec, Width, Height, FPS, Bitrate]
    Streams --> AStream[Audio Stream: Codec, Channels, Sample Rate]
    Streams --> Meta[Container: Duration, Rotation, FastStart]
    
    VStream & AStream & Meta --> Validate{Resource Guard}
    Validate -->|Duration > 1 Hr| ExceedDur[REJECTED: Limit Exceeded]
    Validate -->|Valid Profile| Builder[Build Safe FFmpeg Args]
```

---

## 2. Video Transcoding & Web Optimization

```mermaid
flowchart LR
    InFile[Source Clip] --> PreTrim[Seek -ss and -to]
    PreTrim --> Transcode[libx264 CRF 23 Transcode]
    Transcode --> AudioPol{Audio Setting}
    AudioPol -->|Preserve| AAC[AAC 128kbps Stream]
    AudioPol -->|Remove| Mute[-an Mute Flag]
    
    AAC & Mute --> FastStart[Apply -movflags +faststart]
    FastStart --> PlayableMP4[Web-Playable MP4 Artifact]
```\n