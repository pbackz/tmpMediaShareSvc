# API Reference - Flash Share

Complete API documentation for Flash Share temporary file sharing application.

## Table of Contents

- [Overview](#overview)
- [Authentication](#authentication)
- [Base URLs](#base-urls)
- [Next.js API Routes](#nextjs-api-routes)
- [Cloudflare Worker API](#cloudflare-worker-api)
- [Error Handling](#error-handling)
- [Rate Limits](#rate-limits)

## Overview

Flash Share exposes two API layers:

1. **Next.js Edge API Routes** - Frontend proxy layer (Cloudflare Pages)
2. **Cloudflare Worker API** - Backend service layer (Cloudflare Workers)

The frontend typically calls the Next.js routes, which proxy to the Worker. The Worker can also be called directly.

## Authentication

No authentication required. All endpoints are publicly accessible.

## Base URLs

### Production
- **Next.js Frontend**: `https://your-app.pages.dev`
- **Worker API**: `https://flash-share-upload-worker.pierre-baconnier.workers.dev`

### Development
- **Next.js Frontend**: `http://localhost:3000`
- **Worker API**: `http://localhost:8787`

---

## Next.js API Routes

These routes are deployed on Cloudflare Pages and proxy requests to the Worker.

### Upload File

**Endpoint**: `POST /api/upload`

**Description**: Uploads a file to temporary storage with configurable expiration.

**Request**:

```http
POST /api/upload HTTP/1.1
Content-Type: multipart/form-data

--boundary
Content-Disposition: form-data; name="file"; filename="example.jpg"
Content-Type: image/jpeg

[binary file data]
--boundary
Content-Disposition: form-data; name="expiresIn"

24
--boundary--
```

**Parameters**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| file | File | Yes | The file to upload (max 1GB) |
| expiresIn | number | Yes | Expiration time in hours (1-168) |

**Allowed File Types**:
- Images: jpg, jpeg, png, gif, webp, svg
- Videos: mp4, webm, mov
- Documents: pdf, txt
- Audio: mp3, wav

**Blocked Extensions**:
- Executables: exe, bat, cmd, com, scr, pif
- Scripts: vbs, js, jar, sh, bash, ps1
- Installers: msi, dmg, deb, rpm

**Response** (200 OK):

```json
{
  "id": "aBc123XyZ9",
  "expiresAt": 1704153600000,
  "storageType": "cloudflare-r2"
}
```

**Response Fields**:

| Field | Type | Description |
|-------|------|-------------|
| id | string | Unique 10-character file identifier |
| expiresAt | number | Unix timestamp (ms) when file expires |
| storageType | string | Storage backend used ("cloudflare-r2") |

**Error Responses**:

```json
// 400 Bad Request - No file provided
{
  "error": "No file provided"
}

// 400 Bad Request - Invalid expiration
{
  "error": "Invalid expiration time"
}

// 400 Bad Request - File too large
{
  "error": "File size exceeds maximum allowed size"
}

// 400 Bad Request - Invalid file type
{
  "error": "File type not allowed"
}

// 500 Internal Server Error
{
  "error": "Upload failed",
  "details": "Error message"
}
```

**cURL Example**:

```bash
curl -X POST https://your-app.pages.dev/api/upload \
  -F "file=@/path/to/file.jpg" \
  -F "expiresIn=24"
```

---

### Download File

**Endpoint**: `GET /api/file/:id`

**Description**: Retrieves a file by its ID if not expired.

**Request**:

```http
GET /api/file/aBc123XyZ9 HTTP/1.1
```

**URL Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | 10-character file identifier |

**Response** (200 OK):

Returns the file stream with appropriate headers:

```http
HTTP/1.1 200 OK
Content-Type: image/jpeg
Content-Disposition: attachment; filename="original-filename.jpg"
Content-Length: 1234567
Cache-Control: no-cache, no-store, must-revalidate

[binary file data]
```

**Response Headers**:

| Header | Description |
|--------|-------------|
| Content-Type | Original MIME type of the file |
| Content-Disposition | Attachment with original filename |
| Content-Length | File size in bytes |
| Cache-Control | No caching directives |

**Error Responses**:

```json
// 404 Not Found - File doesn't exist or expired
{
  "error": "File not found or expired"
}

// 500 Internal Server Error
{
  "error": "Download failed",
  "details": "Error message"
}
```

**cURL Example**:

```bash
# Download file
curl -O -J https://your-app.pages.dev/api/file/aBc123XyZ9

# Get file metadata (HEAD request)
curl -I https://your-app.pages.dev/api/file/aBc123XyZ9
```

---

### Get File Metadata (HEAD)

**Endpoint**: `HEAD /api/file/:id`

**Description**: Retrieves file metadata without downloading the content.

**Request**:

```http
HEAD /api/file/aBc123XyZ9 HTTP/1.1
```

**Response** (200 OK):

```http
HTTP/1.1 200 OK
Content-Type: image/jpeg
Content-Disposition: attachment; filename="original-filename.jpg"
Content-Length: 1234567
Cache-Control: no-cache, no-store, must-revalidate
```

**Error Responses**:

Same as GET request, but without body.

---

## Cloudflare Worker API

The Worker handles the actual storage operations. Can be called directly or via Next.js proxy.

### Upload File (Worker)

**Endpoint**: `POST https://flash-share-upload-worker.pierre-baconnier.workers.dev/upload`

**Description**: Same as Next.js `/api/upload` but called directly.

**Request/Response**: Identical to Next.js API route above.

**Additional Implementation Details**:

1. Generates unique 10-character alphanumeric ID using Web Crypto API
2. Determines file extension from original filename
3. Uploads file to R2 bucket with naming pattern: `{id}{extension}`
4. Stores metadata in KV with key: `metadata:{id}`
5. Sets KV TTL based on `expiresIn` hours
6. Returns file ID and expiration timestamp

**Internal Storage Process**:

```javascript
// 1. Generate ID
const id = generateRandomId(10); // e.g., "aBc123XyZ9"

// 2. Extract extension
const ext = getExtension(originalFilename); // e.g., ".jpg"

// 3. Store in R2
await R2_BUCKET.put(`${id}${ext}`, fileData, {
  httpMetadata: {
    contentType: mimeType,
    contentDisposition: `attachment; filename="${originalFilename}"`,
    cacheControl: 'no-cache, no-store, must-revalidate'
  },
  customMetadata: {
    originalname: originalFilename,
    uploadedat: new Date().toISOString()
  }
});

// 4. Store metadata in KV
await METADATA_KV.put(`metadata:${id}`, JSON.stringify({
  id,
  filename: `${id}${ext}`,
  originalName: originalFilename,
  mimeType,
  size: fileData.size,
  expiresAt: Date.now() + (expiresIn * 60 * 60 * 1000),
  createdAt: Date.now()
}), {
  expirationTtl: expiresIn * 60 * 60 // TTL in seconds
});
```

---

### Download File (Worker)

**Endpoint**: `GET https://flash-share-upload-worker.pierre-baconnier.workers.dev/file/:id`

**Description**: Same as Next.js `/api/file/:id` but called directly.

**Request/Response**: Identical to Next.js API route above.

**Additional Implementation Details**:

1. Retrieves metadata from KV using key: `metadata:{id}`
2. Checks if file has expired based on `expiresAt` timestamp
3. Fetches file from R2 bucket
4. Streams file to client with original metadata
5. Returns 404 if file not found or expired

**Internal Retrieval Process**:

```javascript
// 1. Get metadata from KV
const metadataStr = await METADATA_KV.get(`metadata:${id}`);
if (!metadataStr) {
  return new Response('File not found', { status: 404 });
}

const metadata = JSON.parse(metadataStr);

// 2. Check expiration
if (Date.now() > metadata.expiresAt) {
  return new Response('File expired', { status: 404 });
}

// 3. Fetch from R2
const object = await R2_BUCKET.get(metadata.filename);
if (!object) {
  return new Response('File not found', { status: 404 });
}

// 4. Stream to client
return new Response(object.body, {
  headers: {
    'Content-Type': metadata.mimeType,
    'Content-Disposition': `attachment; filename="${metadata.originalName}"`,
    'Content-Length': metadata.size,
    'Cache-Control': 'no-cache, no-store, must-revalidate'
  }
});
```

---

### CORS Preflight (Worker)

**Endpoint**: `OPTIONS https://flash-share-upload-worker.pierre-baconnier.workers.dev/*`

**Description**: Handles CORS preflight requests.

**Request**:

```http
OPTIONS / HTTP/1.1
Origin: https://your-app.pages.dev
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type
```

**Response** (200 OK):

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type
Access-Control-Max-Age: 86400
```

---

## Error Handling

### Standard Error Response Format

All API errors return JSON with this structure:

```json
{
  "error": "Human-readable error message",
  "details": "Technical details (optional)"
}
```

### HTTP Status Codes

| Code | Meaning | Common Causes |
|------|---------|---------------|
| 200 | OK | Successful request |
| 400 | Bad Request | Invalid parameters, file too large, invalid file type |
| 404 | Not Found | File doesn't exist or has expired |
| 413 | Payload Too Large | File exceeds 1GB limit |
| 500 | Internal Server Error | Worker error, R2/KV failure |

### Client-Side Error Handling Example

```javascript
async function uploadFile(file, expiresIn) {
  try {
    const formData = new FormData();
    formData.append('file', file);
    formData.append('expiresIn', expiresIn);

    const response = await fetch('/api/upload', {
      method: 'POST',
      body: formData
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.error || 'Upload failed');
    }

    return await response.json();
  } catch (error) {
    console.error('Upload error:', error);
    throw error;
  }
}
```

---

## Rate Limits

### Current Implementation

No rate limiting currently implemented.

### Recommended for Production

Consider implementing Cloudflare Rate Limiting:

```toml
# wrangler.toml
[env.production]
rate_limiting = [
  { match = "*/api/upload", requests_per_minute = 10 },
  { match = "*/api/file/*", requests_per_minute = 100 }
]
```

Or use Cloudflare Rate Limiting Rules in the dashboard:
- Upload endpoint: 10 requests/minute per IP
- Download endpoint: 100 requests/minute per IP

---

## Data Models

### ShareData (Metadata)

Stored in Cloudflare KV with key pattern: `metadata:{id}`

```typescript
interface ShareData {
  id: string;           // Unique 10-char identifier
  filename: string;     // Stored filename (id + extension)
  originalName: string; // Original user filename
  mimeType: string;     // MIME type (e.g., "image/jpeg")
  size: number;         // File size in bytes
  expiresAt: number;    // Unix timestamp in milliseconds
  createdAt: number;    // Unix timestamp in milliseconds
}
```

**Example**:

```json
{
  "id": "aBc123XyZ9",
  "filename": "aBc123XyZ9.jpg",
  "originalName": "vacation-photo.jpg",
  "mimeType": "image/jpeg",
  "size": 2457600,
  "expiresAt": 1704153600000,
  "createdAt": 1704067200000
}
```

---

## Security Considerations

### File Validation

All uploads are validated for:
- Size limit (1GB)
- Extension whitelist (see allowed types)
- Extension blacklist (executables, scripts)
- Filename sanitization (path traversal prevention)
- Filename length (255 chars max)

### Implemented Security Features

1. **Unique Random IDs**: Generated using Web Crypto API
2. **Automatic Expiration**: Files auto-delete via KV TTL
3. **No Caching**: All responses include no-cache headers
4. **CORS Headers**: Controlled cross-origin access
5. **Filename Sanitization**: Prevents directory traversal

### Production Recommendations

1. **Implement Rate Limiting**: Prevent abuse
2. **Add MIME Type Validation**: Beyond extension checking
3. **Virus Scanning**: Scan uploaded files
4. **Content Security Policy**: Add CSP headers
5. **Authentication (Optional)**: For private deployments

---

## WebSocket Support

Not currently implemented. All operations use HTTP/HTTPS.

---

## Webhooks

Not currently implemented.

---

## SDKs and Client Libraries

### JavaScript/TypeScript Client Example

```typescript
class FlashShareClient {
  constructor(private baseUrl: string) {}

  async upload(file: File, expiresIn: number): Promise<{ id: string; expiresAt: number }> {
    const formData = new FormData();
    formData.append('file', file);
    formData.append('expiresIn', expiresIn.toString());

    const response = await fetch(`${this.baseUrl}/api/upload`, {
      method: 'POST',
      body: formData
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.error);
    }

    return response.json();
  }

  async download(id: string): Promise<Blob> {
    const response = await fetch(`${this.baseUrl}/api/file/${id}`);

    if (!response.ok) {
      throw new Error('File not found or expired');
    }

    return response.blob();
  }

  async getMetadata(id: string): Promise<{
    contentType: string;
    filename: string;
    size: number
  }> {
    const response = await fetch(`${this.baseUrl}/api/file/${id}`, {
      method: 'HEAD'
    });

    if (!response.ok) {
      throw new Error('File not found or expired');
    }

    const contentDisposition = response.headers.get('Content-Disposition') || '';
    const filename = contentDisposition.match(/filename="(.+)"/)?.[1] || 'unknown';

    return {
      contentType: response.headers.get('Content-Type') || 'application/octet-stream',
      filename,
      size: parseInt(response.headers.get('Content-Length') || '0', 10)
    };
  }

  getShareUrl(id: string): string {
    return `${this.baseUrl}/share?id=${id}`;
  }
}

// Usage
const client = new FlashShareClient('https://your-app.pages.dev');

// Upload a file
const result = await client.upload(file, 24);
console.log('Share URL:', client.getShareUrl(result.id));

// Download a file
const blob = await client.download('aBc123XyZ9');

// Get metadata
const metadata = await client.getMetadata('aBc123XyZ9');
```

---

## Changelog

### Version 1.0.0 (Current)

- Initial release
- Upload/download endpoints
- Cloudflare R2 + KV storage
- Auto-expiration support
- File validation
- CORS support

---

## Support

For issues or questions:
- GitHub Issues: [Create an issue](https://github.com/your-repo/issues)
- Cloudflare Documentation: [Workers](https://developers.cloudflare.com/workers/) | [R2](https://developers.cloudflare.com/r2/) | [KV](https://developers.cloudflare.com/kv/)
