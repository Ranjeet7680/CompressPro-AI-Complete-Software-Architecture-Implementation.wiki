# 11 — Frontend UX Architecture

The frontend is designed as a responsive Single Page Application with accessible controls, real-time stage monitoring, and visual before/after comparators.

---

## 1. Component Hierarchy & State Flow

```mermaid
flowchart TD
    Root[Workspace Root] --> Header[Header & Realtime DB Status Pill]
    Root --> Stats[Aggregated Stats Bar: Jobs, Artifacts, MB Saved]
    Root --> Tabs[Domain Selector Tabs: Image, PDF, Video]
    Root --> Dropzone[Universal Drag & Drop Upload Zone]
    Root --> Config[Dynamic Settings Panel]
    Root --> Progress[Real-Time Progress Card]
    Root --> Results[Results & Visual Comparison Card]
    Root --> History[Database Job Ledger Table]

    Dropzone -->|Files Uploaded| Config
    Config -->|Start Processing| Progress
    Progress -->|Status Succeeded| Results
    Results -->|Update DB| History
```

---

## 2. Real-Time Polling Engine

```mermaid
sequenceDiagram
    autonumber
    participant UI as Frontend State
    participant Timer as Poll Timer (500ms)
    participant API as /api/v1/jobs/{id}

    UI->>Timer: Start polling loop
    loop While status in [validating, queued, running]
        Timer->>API: GET /api/v1/jobs/{activeJobId}
        API-->>UI: Update stage message & progress percentage
        UI->>UI: Animate progress bar width
    end
    Timer->>API: Status is SUCCEEDED
    API-->>UI: Artifact payload
    UI->>Timer: Clear interval
    UI->>UI: Render Before/After Preview & Download Button
```\n