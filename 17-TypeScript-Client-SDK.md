# 17 — TypeScript Client SDK

The `packages/api-client` package provides complete type safety for web, mobile, and third-party integrations.

---

## 1. SDK Type Chain Architecture

```mermaid
flowchart LR
    PydanticSchemas[Backend Pydantic Schemas] --> TypeGen[Shared Contract Specification]
    TypeGen --> TS_SDK[packages/api-client/index.ts]
    TS_SDK --> WebApp[apps/web Next.js / Frontend Application]
    TS_SDK --> MobileApp[Android / Hybrid Application Client]
```

### Example Usage:
```typescript
import { CompressProClient } from '@compresspro/api-client';

const client = new CompressProClient('http://127.0.0.1:8000');
const { file_id } = await client.uploadFile(file);

const job = await client.createJob({
  inputFileIds: [file_id],
  operation: 'image.compress',
  settings: { output_format: 'webp', quality: 80 }
});
```\n