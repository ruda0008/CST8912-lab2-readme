# CST8917 Lab 2 – Smart Image Analyzer with Azure Durable Functions  


## Project Title  
Smart Image Analyzer using Durable Functions (Fan-Out/Fan-In Pattern)

## Youtube Link
### https://youtu.be/RxpQrTQ8b3M


## Overview  
This lab implements an automated image analysis pipeline using **Azure Durable Functions** with the **Fan-Out/Fan-In** pattern.  

When an image is uploaded to the `images` container in Azure Blob Storage (or Azurite locally), the system:

1. Automatically triggers via Blob trigger
2. Starts a Durable Orchestrator
3. Runs **four independent analyses in parallel** (colors, objects, text, metadata)
4. Waits for all analyses to complete (Fan-In)
5. Generates a combined report
6. Stores the result in **Azure Table Storage**
7. Exposes results via a clean HTTP GET endpoint

**Core pattern learned**: Fan-Out/Fan-In + hybrid chaining


## Architecture Diagram 

```mermaid
---

---
flowchart LR
```

```mermaid
---
title: "Lab 2 — Fan-Out/Fan-In + Chaining (Hybrid)"
---
flowchart LR
    F1["F1"] --> F2a["F2a"] & F2b["F2b"] & F2c["F2c"] & F2d["F2d"]
    F2a & F2b & F2c & F2d --> F3["F3"]
    F3 --> F4["F4"]

    style F1 fill:#9b59b6,stroke:#7d3c98,color:#fff
    style F2a fill:#2ecc71,stroke:#27ae60,color:#fff
    style F2b fill:#2ecc71,stroke:#27ae60,color:#fff
    style F2c fill:#2ecc71,stroke:#27ae60,color:#fff
    style F2d fill:#2ecc71,stroke:#27ae60,color:#fff
    style F3 fill:#1abc9c,stroke:#16a085,color:#fff
    style F4 fill:#1abc9c,stroke:#16a085,color:#fff
```



## Implemented Functions

| Function                    | Type                  | Purpose                                      | Real / Mock |
|-----------------------------|-----------------------|----------------------------------------------|-------------|
| `blob_trigger`              | Blob Trigger          | Detects upload, starts orchestrator          | —           |
| `image_analyzer_orchestrator` | Orchestration       | Coordinates fan-out → fan-in → chaining      | —           |
| `analyze_colors`            | Activity              | Dominant colors + grayscale detection        | **Real** (Pillow) |
| `analyze_objects`           | Activity              | Simulated object detection                   | **Mock**    |
| `analyze_text`              | Activity              | Simulated OCR                                | **Mock**    |
| `analyze_metadata`          | Activity              | Real EXIF + dimensions/format                | **Real** (Pillow) |
| `generate_report`           | Activity              | Combines all results + creates summary       | —           |
| `store_results`             | Activity              | Saves report to Table Storage                | —           |
| `get_results`               | HTTP Trigger          | Query all results or single by ID            | —           |

## Local Development Setup (Step-by-step)
```bash 
python -m venv .venv

source .venv/bin/activate          # Windows: .venv\Scripts\activate

```


``` bash 
pip install -r requirements.txt
```

### Create images container in Azurite
Recommended: Azure Storage Explorer (Local Emulator → Blob Containers → Create → images)

```bash
func start
```

### Upload any image (.jpg, .png) to the images container

## Query Results
```bash
curl http://localhost:7071/api/results
# or specific result
curl http://localhost:7071/api/results/<report-uuid-from-logs>
```

![alt text](<Screenshot 2026-02-20 at 4.35.26 PM.png>)