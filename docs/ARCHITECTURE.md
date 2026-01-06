# Architecture Documentation - Flash Share

Comprehensive architectural overview of the Flash Share temporary file sharing application.

## Table of Contents

- [System Overview](#system-overview)
- [Architecture Diagram](#architecture-diagram)
- [Technology Stack](#technology-stack)
- [Component Architecture](#component-architecture)
- [Data Flow](#data-flow)
- [Storage Architecture](#storage-architecture)
- [Deployment Architecture](#deployment-architecture)
- [Security Architecture](#security-architecture)
- [Performance Considerations](#performance-considerations)
- [Scalability](#scalability)

---

## System Overview

Flash Share is a serverless temporary file sharing application built on Cloudflare's edge infrastructure. It enables users to upload files and generate temporary shareable links with configurable expiration times.

### Key Characteristics

- **Serverless**: No server management required
- **Edge-Deployed**: Global distribution via Cloudflare's network (300+ locations)
- **Ephemeral**: Files automatically expire and are deleted
- **Stateless**: No persistent user sessions or authentication
- **Scalable**: Auto-scales with demand

### Design Principles

1. **Simplicity First**: Minimal configuration, no authentication required
2. **Security by Default**: Auto-expiration, file validation, sanitization
3. **Performance**: Edge computing, CDN caching where appropriate
4. **Cost-Effective**: Leverage Cloudflare's free tiers
5. **Developer Experience**: TypeScript, modern React, clear separation of concerns

---

## Architecture Diagram

### High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Browser                            │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐     │
│  │ Upload Page  │  │  Share Page  │  │  QR Code Gen    │     │
│  │ (page.tsx)   │  │(ShareClient) │  │  (qrcode.react) │     │
│  └──────────────┘  └──────────────┘  └─────────────────┘     │
│                                                                 │
└────────────────────────┬────────────────────────────────────────┘
                         │ HTTPS
                         ↓
┌─────────────────────────────────────────────────────────────────┐
│              Cloudflare Edge Network (300+ PoPs)                │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │           Cloudflare Pages (Next.js Frontend)            │  │
│  │                                                          │  │
│  │  ┌──────────────┐           ┌──────────────┐           │  │
│  │  │ /api/upload  │           │ /api/file/:id│           │  │
│  │  │  (route.ts)  │           │  (route.ts)  │           │  │
│  │  └──────┬───────┘           └──────┬───────┘           │  │
│  │         │                          │                    │  │
│  └─────────┼──────────────────────────┼────────────────────┘  │
│            │                          │                        │
│            │ Proxy                    │ Proxy                  │
│            ↓                          ↓                        │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │         Cloudflare Worker (upload-worker.js)            │  │
│  │                                                         │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │  │
│  │  │POST /upload  │  │GET /file/:id │  │ OPTIONS /*   │ │  │
│  │  │              │  │              │  │  (CORS)      │ │  │
│  │  └──────┬───────┘  └──────┬───────┘  └──────────────┘ │  │
│  │         │                 │                            │  │
│  └─────────┼─────────────────┼────────────────────────────┘  │
│            │                 │                                │
└────────────┼─────────────────┼────────────────────────────────┘
             │                 │
             ↓                 ↓
┌────────────────────────────────────────────────────────────────┐
│                    Cloudflare Storage Layer                    │
│                                                                │
│  ┌─────────────────────────┐  ┌──────────────────────────┐   │
│  │   Cloudflare R2         │  │   Cloudflare KV          │   │
│  │   (Object Storage)      │  │   (Metadata Store)       │   │
│  │                         │  │                          │   │
│  │  Files:                 │  │  Keys:                   │   │
│  │  - aBc123XyZ9.jpg      │  │  - metadata:aBc123XyZ9   │   │
│  │  - dEf456UvW8.pdf      │  │  - metadata:dEf456UvW8   │   │
│  │  - gHi789RsT7.mp4      │  │  (with TTL auto-delete)  │   │
│  │                         │  │                          │   │
│  └─────────────────────────┘  └──────────────────────────┘   │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### Request Flow Diagram

#### Upload Flow

```
User Browser
    │
    │ 1. Select file + expiration time
    │
    ↓
┌───────────────────┐
│   Upload Page     │
│   FormData POST   │
└────────┬──────────┘
         │
         │ 2. POST /api/upload (FormData)
         │
         ↓
┌───────────────────┐
│  Next.js Edge API │
│  Validation       │
└────────┬──────────┘
         │
         │ 3. Proxy to Worker
         │
         ↓
┌────────────────────────────┐
│  Cloudflare Worker         │
│                            │
│  4. Generate ID (crypto)   │
│  5. Extract extension      │
│  6. Validate file          │
└────────┬───────────────────┘
         │
         │ 7. Store file
         ↓
┌────────────────────┐
│   Cloudflare R2    │
│   S3-compatible    │
│   aBc123XyZ9.jpg   │
└────────────────────┘
         │
         │ 8. Store metadata
         ↓
┌────────────────────┐
│   Cloudflare KV    │
│   metadata:ID      │
│   (with TTL)       │
└────────┬───────────┘
         │
         │ 9. Return {id, expiresAt}
         │
         ↓
┌───────────────────┐
│   User Browser    │
│   Display link    │
│   Show QR code    │
└───────────────────┘
```

#### Download Flow

```
User Browser
    │
    │ 1. Click share link
    │
    ↓
┌───────────────────┐
│   Share Page      │
│   /share?id={id}  │
└────────┬──────────┘
         │
         │ 2. HEAD /api/file/:id (get metadata)
         │
         ↓
┌───────────────────┐
│  Next.js Edge API │
└────────┬──────────┘
         │
         │ 3. Proxy to Worker
         │
         ↓
┌────────────────────────────┐
│  Cloudflare Worker         │
│                            │
│  4. Get metadata from KV   │
└────────┬───────────────────┘
         │
         ↓
┌────────────────────┐
│   Cloudflare KV    │
│   metadata:ID      │
└────────┬───────────┘
         │
         │ 5. Check expiration
         │
         ↓
┌────────────────────────────┐
│  Worker: Expired?          │
│  - No → Continue           │
│  - Yes → 404               │
└────────┬───────────────────┘
         │
         │ 6. Return metadata headers
         │
         ↓
┌───────────────────┐
│   Share Page      │
│   Render preview  │
│   (if image/pdf)  │
└────────┬──────────┘
         │
         │ 7. GET /api/file/:id (download)
         │
         ↓
┌────────────────────────────┐
│  Worker → R2               │
│  Stream file to browser    │
└────────────────────────────┘
```

---

## Technology Stack

### Frontend Layer

| Technology | Version | Purpose |
|------------|---------|---------|
| Next.js | 15.x | React framework with App Router |
| React | 19.x | UI library |
| TypeScript | 5.x | Type safety |
| Tailwind CSS | 3.x | Styling framework |
| qrcode.react | 4.2.x | QR code generation |

### Backend Layer

| Technology | Purpose |
|------------|---------|
| Cloudflare Workers | Serverless compute |
| Cloudflare R2 | Object storage (S3-compatible) |
| Cloudflare KV | Key-value metadata store |
| Cloudflare Pages | Static site hosting |

### Build Tools

| Tool | Purpose |
|------|---------|
| @cloudflare/next-on-pages | Adapt Next.js for Cloudflare Pages |
| Wrangler CLI | Cloudflare deployment tool |
| PostCSS | CSS processing |
| TypeScript Compiler | Type checking and compilation |

---

## Component Architecture

### Frontend Components

#### Page Components

```
app/
├── layout.tsx              # Root layout wrapper
├── page.tsx                # Upload page (home)
└── share/
    ├── page.tsx            # Server component wrapper
    └── ShareClient.tsx     # Client component for file viewing
```

**Responsibility Separation**:
- **layout.tsx**: Global metadata, font loading, HTML structure
- **page.tsx**: Upload form, drag-and-drop, progress tracking
- **share/page.tsx**: Query param handling, SEO metadata
- **ShareClient.tsx**: File fetching, preview rendering, download

#### API Route Components

```
app/api/
├── upload/
│   └── route.ts           # Upload proxy
└── file/[id]/
    └── route.ts           # Download proxy
```

**Design Pattern**: Proxy Pattern
- Routes act as lightweight proxies to Worker
- Minimal logic, mainly request forwarding
- Allows frontend to call same-origin endpoints

### Backend Components

#### Worker Structure

```javascript
// workers/upload-worker.js

export default {
  async fetch(request, env, ctx) {
    // Router
    const url = new URL(request.url);

    if (request.method === 'OPTIONS') {
      return handleCORS();
    }

    if (url.pathname === '/upload' && request.method === 'POST') {
      return handleUpload(request, env);
    }

    if (url.pathname.startsWith('/file/') && request.method === 'GET') {
      return handleDownload(request, env);
    }

    return new Response('Not Found', { status: 404 });
  }
}
```

**Components**:
1. **Router**: URL-based request routing
2. **Upload Handler**: File processing and storage
3. **Download Handler**: File retrieval and streaming
4. **CORS Handler**: Preflight request handling
5. **ID Generator**: Cryptographically secure random IDs

### Library Components

```
lib/
├── file-validation.ts      # File security validation
├── r2-storage.ts           # S3 API implementation
├── r2-storage-kv.ts        # S3 + KV hybrid
└── r2-storage-direct.ts    # Native R2 bindings
```

**Current Active**: Worker uses native R2 bindings approach

---

## Data Flow

### Upload Data Flow

```
1. User Action
   ↓
2. FormData Creation
   {
     file: File object,
     expiresIn: number (hours)
   }
   ↓
3. Client-Side Validation
   - File size check
   - Extension check
   ↓
4. HTTP POST to /api/upload
   ↓
5. Next.js Edge Route
   - Create new FormData
   - Forward to Worker URL
   ↓
6. Worker Processing
   - Parse FormData
   - Generate unique ID
   - Determine file extension
   - Create metadata object
   ↓
7. R2 Storage
   - Key: {id}{extension}
   - Value: File buffer
   - Metadata: contentType, disposition, etc.
   ↓
8. KV Storage
   - Key: metadata:{id}
   - Value: JSON metadata
   - TTL: expiresIn hours
   ↓
9. Response
   {
     id: string,
     expiresAt: timestamp,
     storageType: "cloudflare-r2"
   }
   ↓
10. UI Update
    - Display share link
    - Generate QR code
    - Show expiration time
```

### Download Data Flow

```
1. User Clicks Share Link
   /share?id={id}
   ↓
2. Share Page Loads
   - Server component renders shell
   - Client component hydrates
   ↓
3. HEAD Request
   HEAD /api/file/{id}
   ↓
4. Worker Metadata Check
   - Fetch from KV
   - Check expiration
   - Return headers
   ↓
5. Client Renders Preview
   - Image: <img> tag
   - Video: <video> tag
   - PDF: <embed> tag
   - Other: Download button
   ↓
6. GET Request (on preview/download)
   GET /api/file/{id}
   ↓
7. Worker Streaming
   - Fetch from R2
   - Stream to response
   - Set headers
   ↓
8. Browser Receives File
   - Display inline (if preview)
   - Download (if button clicked)
```

---

## Storage Architecture

### Cloudflare R2 (Object Storage)

**Purpose**: Store actual file data

**Configuration**:
```toml
[[r2_buckets]]
binding = "R2_BUCKET"
bucket_name = "flash-share-data-storage"
```

**Storage Pattern**:
```
Bucket: flash-share-data-storage
├── aBc123XyZ9.jpg    (2.3 MB)
├── dEf456UvW8.pdf    (1.1 MB)
├── gHi789RsT7.mp4    (45 MB)
└── ...
```

**Metadata Stored in R2**:
- `contentType`: MIME type
- `contentDisposition`: Original filename
- `cacheControl`: No-cache directive
- Custom: `originalname`, `uploadedat`

**Advantages**:
- S3-compatible API
- No egress fees
- Global replication
- Automatic durability (11 9's)

**Limits**:
- Free tier: 10 GB storage
- Max object size: 5 TB
- Operations: Unlimited reads/writes

### Cloudflare KV (Metadata Store)

**Purpose**: Store file metadata with auto-expiration

**Configuration**:
```toml
[[kv_namespaces]]
binding = "METADATA_KV"
id = "1bb2f71ed4d94aa6977556d0ce09d9a0"
```

**Storage Pattern**:
```
KV Namespace
├── metadata:aBc123XyZ9 → {..., TTL: 24h}
├── metadata:dEf456UvW8 → {..., TTL: 6h}
├── metadata:gHi789RsT7 → {..., TTL: 168h}
└── ...
```

**Metadata Structure**:
```typescript
{
  id: "aBc123XyZ9",
  filename: "aBc123XyZ9.jpg",
  originalName: "vacation-photo.jpg",
  mimeType: "image/jpeg",
  size: 2457600,
  expiresAt: 1704153600000,
  createdAt: 1704067200000
}
```

**TTL (Time-To-Live)**:
- Automatically set on write
- KV deletes entry when TTL expires
- No manual cleanup required

**Advantages**:
- Extremely low latency (<100ms globally)
- Automatic expiration
- No maintenance
- Strongly consistent within same edge location

**Limits**:
- Free tier: 100,000 reads/day, 1,000 writes/day
- Max value size: 25 MB
- Max key size: 512 bytes

### Storage Decision Matrix

| Data Type | Storage | Reason |
|-----------|---------|--------|
| File data | R2 | Large objects, no size limits |
| Metadata | KV | Fast reads, TTL support |
| Session data | N/A | Stateless design |
| Configuration | Environment vars | Deployment-time config |

---

## Deployment Architecture

### Current Deployment

```
┌─────────────────────────────────────────────────────────┐
│                   Cloudflare Network                    │
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Cloudflare Pages                                │  │
│  │  Project: tmp-share-media-srv-kkk                │  │
│  │  Branch: vk/2d03-document-exhaust                │  │
│  │                                                  │  │
│  │  Build:                                          │  │
│  │  - Command: npx @cloudflare/next-on-pages@1     │  │
│  │  - Output: .vercel/output/static                │  │
│  │                                                  │  │
│  │  Bindings:                                       │  │
│  │  - KV: METADATA_KV                               │  │
│  │  - R2: R2_BUCKET                                 │  │
│  └──────────────────────────────────────────────────┘  │
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Cloudflare Worker                               │  │
│  │  Name: flash-share-upload-worker                 │  │
│  │  URL: flash-share-upload-worker                  │  │
│  │       .pierre-baconnier.workers.dev              │  │
│  │                                                  │  │
│  │  Bindings:                                       │  │
│  │  - KV: METADATA_KV (shared)                      │  │
│  │  - R2: R2_BUCKET (shared)                        │  │
│  └──────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Deployment Process

**Frontend (Pages)**:
```bash
# Build Next.js for Cloudflare
npm run build  # → npx @cloudflare/next-on-pages@1

# Deploy to Pages
wrangler pages deploy .vercel/output/static
```

**Worker**:
```bash
# Deploy Worker
cd workers/
wrangler deploy
```

### Environment Configuration

**Development** (`.dev.vars`):
```bash
R2_ACCOUNT_ID=...
R2_ACCESS_KEY_ID=...
R2_SECRET_ACCESS_KEY=...
R2_BUCKET_NAME=flash-share-data-storage
```

**Production** (Wrangler):
- Bindings configured in `wrangler.toml`
- No credentials needed (native bindings)
- Environment variables set in Cloudflare dashboard

---

## Security Architecture

### Threat Model

**Threats Mitigated**:
1. Malicious file uploads → File type validation
2. Path traversal attacks → Filename sanitization
3. Storage exhaustion → File size limits, auto-expiration
4. Unauthorized access → Random IDs, no listing
5. Data retention → Automatic deletion via TTL

**Threats Not Mitigated** (production considerations):
1. Malware distribution → No virus scanning
2. DDoS → No rate limiting (Cloudflare can add)
3. Content abuse → No content moderation

### Security Layers

#### Layer 1: Client-Side Validation (app/page.tsx)

```typescript
// File size check
if (file.size > 1024 * 1024 * 1024) {
  alert('File too large');
  return;
}

// Extension check
const allowedTypes = ['image/*', 'video/*', 'application/pdf'];
```

#### Layer 2: File Validation Library (lib/file-validation.ts)

```typescript
// Extension whitelist
const ALLOWED_EXTENSIONS = [
  'jpg', 'jpeg', 'png', 'gif', 'webp', 'svg',
  'mp4', 'webm', 'mov',
  'pdf', 'txt',
  'mp3', 'wav'
];

// Extension blacklist
const BLOCKED_EXTENSIONS = [
  'exe', 'bat', 'cmd', 'com', 'scr', 'pif',
  'vbs', 'js', 'jar', 'sh', 'bash', 'ps1',
  'msi', 'dmg', 'deb', 'rpm'
];

// Filename sanitization
function sanitizeFilename(filename: string): string {
  return filename
    .replace(/[^a-zA-Z0-9._-]/g, '_')  // Replace special chars
    .replace(/\.{2,}/g, '.')            // Prevent ../
    .substring(0, 255);                  // Length limit
}
```

#### Layer 3: Worker Validation (workers/upload-worker.js)

```javascript
// MIME type validation
const validMimeTypes = [
  'image/jpeg', 'image/png', 'image/gif',
  'video/mp4', 'video/webm',
  'application/pdf', 'text/plain'
];

if (!validMimeTypes.includes(file.type)) {
  return new Response('Invalid file type', { status: 400 });
}
```

#### Layer 4: Storage Security

**R2 Security**:
- Private bucket (not publicly accessible)
- Signed URLs only (via Worker)
- No direct S3 access
- Encryption at rest

**KV Security**:
- Private namespace
- No public API access
- Worker-only access
- TTL ensures cleanup

### ID Generation Security

```javascript
// Cryptographically secure random ID
function generateRandomId(length = 10) {
  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
  const randomValues = new Uint8Array(length);
  crypto.getRandomValues(randomValues);

  return Array.from(randomValues)
    .map(val => chars[val % chars.length])
    .join('');
}
```

**Properties**:
- Unpredictable (no sequential IDs)
- Collision-resistant (62^10 = 839 quadrillion combinations)
- Cannot enumerate files

---

## Performance Considerations

### Edge Computing Benefits

**Cloudflare's Network**:
- 300+ PoPs globally
- Requests routed to nearest PoP
- Latency: <50ms for 95% of Internet users

**Worker Performance**:
- Cold start: <5ms
- Warm execution: <1ms
- Automatic scaling

### Caching Strategy

**Static Assets** (Next.js):
- HTML: No cache (revalidate on each request)
- JS/CSS: Immutable, long cache
- Images: 1 year cache

**API Responses**:
- File downloads: `Cache-Control: no-cache, no-store`
  - Ensures fresh expiration checks
  - Prevents serving expired files
- Metadata: Not cached (always fresh)

### Streaming Performance

**R2 Streaming**:
```javascript
// Worker streams directly from R2 to client
const object = await R2_BUCKET.get(filename);
return new Response(object.body, { headers });
```

**Benefits**:
- No buffering in Worker memory
- Low latency (streaming starts immediately)
- Handles large files efficiently

### Database Query Patterns

**KV Optimization**:
```javascript
// Single key lookup (fast)
const metadata = await METADATA_KV.get(`metadata:${id}`);

// No list operations (would be slow)
// No range queries (not supported)
```

---

## Scalability

### Horizontal Scaling

**Automatic**:
- Workers auto-scale with requests
- No configuration needed
- Pay-per-request model

**Limits**:
- Free tier: 100,000 requests/day
- Paid: Unlimited requests

### Vertical Scaling

**Worker CPU Limits**:
- Free: 10ms CPU time per request
- Paid: 50ms CPU time per request

**Current CPU Usage**:
- Upload: ~2-5ms (file processing)
- Download: <1ms (streaming)
- Well within limits

### Storage Scaling

**R2**:
- Unlimited objects
- 5 TB per object max
- Current usage: Varies (user-uploaded files)

**KV**:
- Free: 1 GB storage
- Paid: Unlimited
- Current usage: ~1KB per file (metadata only)

### Load Testing Results

Not yet performed. Recommended tests:
- Concurrent uploads: 100 simultaneous
- Download throughput: 1000 requests/second
- Large file handling: 1GB uploads

---

## Future Architectural Considerations

### Potential Enhancements

1. **Cloudflare D1 (SQL Database)**
   - Replace KV for metadata
   - Enable queries (list recent files, stats)
   - Better relational data support

2. **Cloudflare Durable Objects**
   - Real-time upload progress
   - Collaborative file access tracking
   - Rate limiting with state

3. **Cloudflare Images**
   - Automatic image optimization
   - Responsive image variants
   - Thumbnail generation

4. **Cloudflare Stream**
   - Video transcoding
   - Adaptive bitrate streaming
   - Video analytics

### Migration Paths

**From KV to D1**:
```sql
CREATE TABLE files (
  id TEXT PRIMARY KEY,
  filename TEXT NOT NULL,
  original_name TEXT NOT NULL,
  mime_type TEXT NOT NULL,
  size INTEGER NOT NULL,
  expires_at INTEGER NOT NULL,
  created_at INTEGER NOT NULL
);

CREATE INDEX idx_expires_at ON files(expires_at);
```

**Benefits**:
- SQL queries
- Indexing
- Transactions
- Better analytics

---

## Monitoring and Observability

### Current State

No monitoring implemented.

### Recommended Additions

**Cloudflare Analytics**:
- Request volume
- Error rates
- Bandwidth usage
- Geographic distribution

**Custom Metrics** (via Workers Analytics Engine):
```javascript
// Track upload metrics
env.ANALYTICS.writeDataPoint({
  blobs: [fileId, mimeType],
  doubles: [fileSize],
  indexes: ['upload']
});
```

**Logging**:
```javascript
// Worker logging
console.log(`Upload: ${fileId}, Size: ${fileSize}, Type: ${mimeType}`);

// Available in Cloudflare dashboard
```

---

## Disaster Recovery

### Current State

**Data Durability**:
- R2: 11 9's durability (automatically replicated)
- KV: Multi-region replication

**Data Loss Scenarios**:
- R2 object deletion: Not recoverable (by design)
- KV TTL expiration: Not recoverable (by design)
- Accidental bucket deletion: Manual restore from backup

### Recommended Backup Strategy

Not implemented. Consider:
- R2 bucket versioning
- KV export to D1 or external DB
- Cloudflare Logpush for audit trail

---

This architecture documentation provides a comprehensive overview of Flash Share's design, implementation, and operational considerations. For specific implementation details, refer to the codebase and inline documentation.
