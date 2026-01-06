# Developer Guide - Flash Share

Complete guide for developers working on or extending Flash Share.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Project Structure](#project-structure)
- [Code Style Guide](#code-style-guide)
- [Component Development](#component-development)
- [API Development](#api-development)
- [Worker Development](#worker-development)
- [Testing](#testing)
- [Debugging](#debugging)
- [Common Tasks](#common-tasks)
- [Performance Optimization](#performance-optimization)
- [Security Best Practices](#security-best-practices)
- [Contributing](#contributing)

---

## Getting Started

### Prerequisites

- **Node.js**: v20+ (LTS recommended)
- **npm**: v10+ (comes with Node.js)
- **Cloudflare Account**: Free tier is sufficient
- **Git**: For version control
- **Code Editor**: VS Code recommended

### Initial Setup

1. **Clone the Repository**:
```bash
git clone <repository-url>
cd temp-media-share
```

2. **Install Dependencies**:
```bash
npm install
```

3. **Configure Environment**:
```bash
# Copy example env file
cp .env.example .env.local

# Copy worker dev vars
cp .dev.vars.example .dev.vars

# Edit .dev.vars with your Cloudflare credentials
nano .dev.vars
```

4. **Create Cloudflare Resources**:
```bash
# Login to Cloudflare
npx wrangler login

# Create KV namespace
npx wrangler kv:namespace create "METADATA_KV"
# Copy the ID to wrangler.toml

# Create R2 bucket
npx wrangler r2 bucket create flash-share-data-storage
```

5. **Start Development Server**:
```bash
npm run dev
# Open http://localhost:3000
```

6. **Start Worker (Separate Terminal)**:
```bash
cd workers
npx wrangler dev
# Worker runs on http://localhost:8787
```

### Recommended VS Code Extensions

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "bradlc.vscode-tailwindcss",
    "cloudflare.cloudflare",
    "ms-vscode.vscode-typescript-next"
  ]
}
```

Save this in `.vscode/extensions.json`.

---

## Development Workflow

### Daily Development Flow

```bash
# 1. Pull latest changes
git pull origin main

# 2. Create feature branch
git checkout -b feature/your-feature-name

# 3. Start dev servers (2 terminals)
# Terminal 1: Next.js
npm run dev

# Terminal 2: Worker
cd workers && npx wrangler dev

# 4. Make changes and test
# Edit files in your editor
# Test in browser at http://localhost:3000

# 5. Lint and format
npm run lint

# 6. Commit changes
git add .
git commit -m "feat: Add your feature description"

# 7. Push and create PR
git push origin feature/your-feature-name
```

### Git Commit Message Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples**:
```bash
git commit -m "feat: Add video compression suggestions"
git commit -m "fix: Handle expired files correctly"
git commit -m "docs: Update API reference"
git commit -m "refactor: Extract file validation to separate module"
```

---

## Project Structure

### Directory Layout

```
temp-media-share/
├── app/                      # Next.js App Router
│   ├── api/                  # API routes (Edge runtime)
│   │   ├── upload/
│   │   │   └── route.ts      # Upload endpoint
│   │   └── file/[id]/
│   │       └── route.ts      # Download endpoint
│   ├── share/                # Share page
│   │   ├── page.tsx          # Server component
│   │   └── ShareClient.tsx   # Client component
│   ├── globals.css           # Global styles
│   ├── icon.tsx              # Dynamic favicon
│   ├── layout.tsx            # Root layout
│   └── page.tsx              # Home page (upload)
│
├── lib/                      # Utility libraries
│   ├── file-validation.ts    # File security validation
│   ├── r2-storage.ts         # R2 with S3 API
│   ├── r2-storage-kv.ts      # R2 + KV hybrid
│   └── r2-storage-direct.ts  # R2 native bindings
│
├── workers/                  # Cloudflare Workers
│   ├── upload-worker.js      # Main worker
│   └── wrangler.toml         # Worker config
│
├── docs/                     # Documentation
│   ├── API_REFERENCE.md
│   ├── ARCHITECTURE.md
│   ├── CONFIGURATION.md
│   ├── DEVELOPER_GUIDE.md
│   └── DEPLOYMENT.md
│
├── public/                   # Static assets
│
├── .dev.vars.example         # Example dev env vars
├── .env.example              # Example env vars
├── next.config.js            # Next.js config
├── tailwind.config.ts        # Tailwind config
├── tsconfig.json             # TypeScript config
├── wrangler.toml             # Main Cloudflare config
└── package.json              # Dependencies
```

### Key Files to Know

| File | Purpose | When to Edit |
|------|---------|-------------|
| `app/page.tsx` | Upload UI | Adding upload features |
| `app/share/ShareClient.tsx` | File viewer | Adding preview types |
| `app/api/upload/route.ts` | Upload proxy | Changing upload logic |
| `app/api/file/[id]/route.ts` | Download proxy | Changing download logic |
| `workers/upload-worker.js` | Main worker | Core backend logic |
| `lib/file-validation.ts` | File security | Adding file types |
| `next.config.js` | Next.js settings | Upload limits, etc. |
| `tailwind.config.ts` | Styling | Adding animations/colors |

---

## Code Style Guide

### TypeScript

**Use TypeScript for all new code**:

```typescript
// Good: Explicit types
interface UploadResponse {
  id: string;
  expiresAt: number;
  storageType: string;
}

async function uploadFile(file: File, expiresIn: number): Promise<UploadResponse> {
  // ...
}

// Bad: Implicit any
function uploadFile(file, expiresIn) {
  // ...
}
```

**Prefer interfaces over types**:

```typescript
// Good
interface ShareData {
  id: string;
  filename: string;
}

// Okay (for unions, primitives)
type ExpirationOption = 1 | 6 | 24 | 72 | 168;
```

**Use async/await over Promises**:

```typescript
// Good
async function getData() {
  const result = await fetch('/api/data');
  return await result.json();
}

// Bad
function getData() {
  return fetch('/api/data')
    .then(result => result.json());
}
```

### React Components

**Use functional components with hooks**:

```typescript
// Good
export default function UploadPage() {
  const [file, setFile] = useState<File | null>(null);

  return <div>...</div>;
}

// Bad (class components)
class UploadPage extends React.Component {
  // ...
}
```

**Separate client and server components**:

```typescript
// Server component (default in app/)
export default async function Page() {
  const data = await fetchData();
  return <ClientComponent data={data} />;
}

// Client component (needs 'use client')
'use client';
export default function ClientComponent({ data }) {
  const [state, setState] = useState();
  // ...
}
```

**Use descriptive component names**:

```typescript
// Good
<FileUploadButton onClick={handleUpload} />
<ShareLinkDisplay url={shareUrl} />

// Bad
<Button1 />
<Component2 />
```

### CSS/Tailwind

**Use Tailwind utility classes**:

```tsx
// Good
<div className="flex items-center justify-center p-4 bg-gray-900">

// Bad (inline styles)
<div style={{ display: 'flex', alignItems: 'center' }}>
```

**Group utilities logically**:

```tsx
// Good: Layout, spacing, colors, effects
<div className="flex flex-col gap-4 p-6 bg-gray-900 rounded-lg shadow-lg">

// Bad: Random order
<div className="shadow-lg gap-4 flex bg-gray-900 rounded-lg p-6 flex-col">
```

**Extract repeated patterns to components**:

```tsx
// Good
function Card({ children }: { children: React.ReactNode }) {
  return (
    <div className="p-6 bg-gray-800/50 backdrop-blur-sm rounded-lg border border-purple-500/20">
      {children}
    </div>
  );
}

// Bad: Repeated classes everywhere
<div className="p-6 bg-gray-800/50 backdrop-blur-sm rounded-lg border border-purple-500/20">
```

---

## Component Development

### Creating a New Page

```tsx
// app/new-page/page.tsx

import { Metadata } from 'next';

export const metadata: Metadata = {
  title: 'Page Title - Flash Share',
  description: 'Page description',
};

export default function NewPage() {
  return (
    <div className="min-h-screen p-8">
      <h1 className="text-4xl font-bold">Page Title</h1>
      {/* Content */}
    </div>
  );
}
```

### Creating a Client Component

```tsx
// app/components/MyComponent.tsx

'use client';

import { useState } from 'react';

interface MyComponentProps {
  initialValue: string;
}

export default function MyComponent({ initialValue }: MyComponentProps) {
  const [value, setValue] = useState(initialValue);

  return (
    <div>
      <p>{value}</p>
      <button onClick={() => setValue('new value')}>
        Update
      </button>
    </div>
  );
}
```

### Adding File Upload Features

**Example: Add drag-and-drop**:

```tsx
// app/page.tsx

const [isDragging, setIsDragging] = useState(false);

const handleDragOver = (e: React.DragEvent) => {
  e.preventDefault();
  setIsDragging(true);
};

const handleDragLeave = () => {
  setIsDragging(false);
};

const handleDrop = (e: React.DragEvent) => {
  e.preventDefault();
  setIsDragging(false);

  const droppedFile = e.dataTransfer.files[0];
  if (droppedFile) {
    setFile(droppedFile);
  }
};

return (
  <div
    onDragOver={handleDragOver}
    onDragLeave={handleDragLeave}
    onDrop={handleDrop}
    className={isDragging ? 'border-purple-500' : 'border-gray-700'}
  >
    {/* Upload UI */}
  </div>
);
```

---

## API Development

### Creating a New API Route

```typescript
// app/api/new-endpoint/route.ts

import { NextRequest, NextResponse } from 'next/server';

export const runtime = 'edge'; // Use Edge runtime

export async function GET(request: NextRequest) {
  try {
    // Your logic here
    const data = { message: 'Success' };

    return NextResponse.json(data);
  } catch (error) {
    console.error('Error:', error);
    return NextResponse.json(
      { error: 'Internal error' },
      { status: 500 }
    );
  }
}

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();

    // Validate input
    if (!body.requiredField) {
      return NextResponse.json(
        { error: 'Missing required field' },
        { status: 400 }
      );
    }

    // Process request
    const result = await processData(body);

    return NextResponse.json(result);
  } catch (error) {
    console.error('Error:', error);
    return NextResponse.json(
      { error: 'Internal error' },
      { status: 500 }
    );
  }
}
```

### Calling the Worker from API Route

```typescript
// app/api/proxy-to-worker/route.ts

export async function POST(request: NextRequest) {
  const workerUrl = process.env.NEXT_PUBLIC_WORKER_URL ||
    'https://flash-share-upload-worker.pierre-baconnier.workers.dev';

  try {
    const formData = await request.formData();

    const workerResponse = await fetch(`${workerUrl}/endpoint`, {
      method: 'POST',
      body: formData,
    });

    if (!workerResponse.ok) {
      throw new Error('Worker request failed');
    }

    const data = await workerResponse.json();
    return NextResponse.json(data);
  } catch (error) {
    console.error('Worker error:', error);
    return NextResponse.json(
      { error: 'Worker request failed' },
      { status: 500 }
    );
  }
}
```

---

## Worker Development

### Worker File Structure

```javascript
// workers/upload-worker.js

// Main entry point
export default {
  async fetch(request, env, ctx) {
    return handleRequest(request, env, ctx);
  }
};

// Request router
async function handleRequest(request, env, ctx) {
  const url = new URL(request.url);

  // CORS preflight
  if (request.method === 'OPTIONS') {
    return handleCORS();
  }

  // Route to handlers
  if (url.pathname === '/upload' && request.method === 'POST') {
    return handleUpload(request, env);
  }

  if (url.pathname.startsWith('/file/') && request.method === 'GET') {
    return handleDownload(request, env);
  }

  return new Response('Not Found', { status: 404 });
}

// Upload handler
async function handleUpload(request, env) {
  try {
    const formData = await request.formData();
    const file = formData.get('file');
    const expiresIn = parseInt(formData.get('expiresIn'));

    // Validate
    if (!file || !expiresIn) {
      return jsonResponse({ error: 'Missing parameters' }, 400);
    }

    // Generate ID
    const id = generateRandomId(10);

    // Store in R2
    await storeFile(env.R2_BUCKET, id, file);

    // Store metadata in KV
    await storeMetadata(env.METADATA_KV, id, file, expiresIn);

    return jsonResponse({
      id,
      expiresAt: Date.now() + (expiresIn * 60 * 60 * 1000),
      storageType: 'cloudflare-r2'
    });
  } catch (error) {
    console.error('Upload error:', error);
    return jsonResponse({ error: 'Upload failed' }, 500);
  }
}

// Utility functions
function jsonResponse(data, status = 200) {
  return new Response(JSON.stringify(data), {
    status,
    headers: {
      'Content-Type': 'application/json',
      ...corsHeaders
    }
  });
}

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type',
};
```

### Testing Worker Locally

```bash
# Start worker dev server
cd workers
npx wrangler dev

# Test upload
curl -X POST http://localhost:8787/upload \
  -F "file=@test.jpg" \
  -F "expiresIn=24"

# Test download
curl -O http://localhost:8787/file/{id}
```

### Accessing R2 in Worker

```javascript
// Store file
await env.R2_BUCKET.put(filename, fileData, {
  httpMetadata: {
    contentType: mimeType,
    contentDisposition: `attachment; filename="${originalName}"`,
  },
  customMetadata: {
    originalname: originalName,
    uploadedat: new Date().toISOString(),
  }
});

// Retrieve file
const object = await env.R2_BUCKET.get(filename);
if (!object) {
  return new Response('Not found', { status: 404 });
}

// Stream to response
return new Response(object.body, {
  headers: {
    'Content-Type': object.httpMetadata.contentType,
  }
});

// Delete file
await env.R2_BUCKET.delete(filename);
```

### Accessing KV in Worker

```javascript
// Store with TTL
await env.METADATA_KV.put(
  `metadata:${id}`,
  JSON.stringify(metadata),
  {
    expirationTtl: expiresIn * 60 * 60  // seconds
  }
);

// Retrieve
const metadataStr = await env.METADATA_KV.get(`metadata:${id}`);
if (!metadataStr) {
  return new Response('Not found', { status: 404 });
}
const metadata = JSON.parse(metadataStr);

// Delete
await env.METADATA_KV.delete(`metadata:${id}`);

// List keys (expensive, avoid)
const keys = await env.METADATA_KV.list({ prefix: 'metadata:' });
```

---

## Testing

### Manual Testing Checklist

**Upload Flow**:
- [ ] Select file via button
- [ ] Drag and drop file
- [ ] Upload with each expiration option
- [ ] Upload max size file (1GB)
- [ ] Upload each file type (image, video, PDF, etc.)
- [ ] Check upload progress display
- [ ] Verify share link generation
- [ ] Verify QR code generation

**Download Flow**:
- [ ] Open share link
- [ ] Verify file preview (image, video, PDF)
- [ ] Download file via button
- [ ] Check filename is preserved
- [ ] Test expired file (404)
- [ ] Test invalid ID (404)

**Edge Cases**:
- [ ] Blocked file extension (.exe, .sh, etc.)
- [ ] File too large (>1GB)
- [ ] Network error during upload
- [ ] Cancel upload mid-progress
- [ ] Multiple simultaneous uploads

### Unit Testing (Not Yet Implemented)

**Recommended Setup**:

```bash
npm install --save-dev vitest @testing-library/react @testing-library/jest-dom
```

**Example Test** (`lib/__tests__/file-validation.test.ts`):

```typescript
import { describe, it, expect } from 'vitest';
import { validateFile, ALLOWED_EXTENSIONS } from '../file-validation';

describe('File Validation', () => {
  it('should allow valid file types', () => {
    expect(validateFile('test.jpg')).toBe(true);
    expect(validateFile('document.pdf')).toBe(true);
  });

  it('should block invalid file types', () => {
    expect(validateFile('malware.exe')).toBe(false);
    expect(validateFile('script.sh')).toBe(false);
  });

  it('should sanitize filenames', () => {
    expect(sanitizeFilename('../etc/passwd')).not.toContain('..');
  });
});
```

---

## Debugging

### Browser DevTools

**Network Tab**:
- Monitor upload/download requests
- Check request/response headers
- View request payload
- Measure upload speed

**Console**:
- Check for JavaScript errors
- View component re-renders (React DevTools)
- Monitor state changes

### Worker Debugging

**Logs in Development**:
```javascript
console.log('Upload received:', file.name, file.size);
// View in terminal running wrangler dev
```

**Logs in Production**:
- View in Cloudflare Dashboard → Workers → your-worker → Logs
- Real-time tail: `wrangler tail`

**Common Worker Issues**:

```javascript
// Issue: KV not found
console.log('KV binding:', env.METADATA_KV); // Should be object, not undefined

// Issue: R2 not found
console.log('R2 binding:', env.R2_BUCKET); // Should be object, not undefined

// Issue: CORS error
// Check corsHeaders are applied to all responses
```

### Next.js Debugging

**Enable verbose logging**:
```bash
# Development
npm run dev -- --verbose

# Build
npm run build -- --debug
```

**Check route resolution**:
- Visit `http://localhost:3000` and check terminal for route matches
- Use `console.log` in API routes (visible in terminal)

---

## Common Tasks

### Adding a New File Type

1. **Update validation** (`lib/file-validation.ts`):
```typescript
export const ALLOWED_EXTENSIONS = [
  // ...existing
  'zip', 'rar', '7z',  // Add archives
];
```

2. **Update preview** (`app/share/ShareClient.tsx`):
```tsx
// Add preview logic
if (mimeType.startsWith('application/zip')) {
  return <ArchivePreview id={id} />;
}
```

### Changing Upload Limit

1. **Update Next.js config** (`next.config.js`):
```javascript
experimental: {
  serverActions: {
    bodySizeLimit: '2gb'  // Change from 1gb
  }
}
```

2. **Update client validation** (`app/page.tsx`):
```typescript
const MAX_FILE_SIZE = 2 * 1024 * 1024 * 1024; // 2GB
```

3. **Update worker validation** (`workers/upload-worker.js`):
```javascript
const MAX_SIZE = 2 * 1024 * 1024 * 1024; // 2GB
```

### Adding a New Expiration Option

**Update options** (`app/page.tsx`):
```tsx
<option value="336">2 semaines</option>
```

**Validate in worker** (`workers/upload-worker.js`):
```javascript
const MAX_EXPIRATION = 336; // 2 weeks
```

---

## Performance Optimization

### Frontend Optimization

**Code splitting**:
```tsx
// Lazy load heavy components
const HeavyComponent = dynamic(() => import('./HeavyComponent'), {
  loading: () => <p>Loading...</p>,
});
```

**Image optimization**:
```tsx
// Use Next.js Image (if not using Cloudflare Pages)
import Image from 'next/image';

<Image src="/logo.png" width={200} height={50} alt="Logo" />
```

### Worker Optimization

**Stream large files**:
```javascript
// Good: Stream directly
return new Response(object.body);

// Bad: Buffer in memory
const data = await object.arrayBuffer();
return new Response(data);
```

**Minimize KV reads**:
```javascript
// Good: Single read
const metadata = await env.METADATA_KV.get(`metadata:${id}`);

// Bad: Multiple reads
const filename = await env.METADATA_KV.get(`filename:${id}`);
const size = await env.METADATA_KV.get(`size:${id}`);
```

---

## Security Best Practices

### Input Validation

**Always validate user input**:
```typescript
// Validate file size
if (file.size > MAX_SIZE) {
  return error('File too large');
}

// Validate file type
const ext = getExtension(file.name);
if (!ALLOWED_EXTENSIONS.includes(ext)) {
  return error('File type not allowed');
}

// Sanitize filename
const safeName = filename.replace(/[^a-zA-Z0-9._-]/g, '_');
```

### Secure Headers

```javascript
const securityHeaders = {
  'X-Content-Type-Options': 'nosniff',
  'X-Frame-Options': 'DENY',
  'X-XSS-Protection': '1; mode=block',
  'Referrer-Policy': 'strict-origin-when-cross-origin',
};
```

### Rate Limiting (Recommended)

```javascript
// In worker (using Durable Objects or KV)
const key = `rate-limit:${ip}`;
const count = await env.METADATA_KV.get(key);

if (parseInt(count || '0') > 10) {
  return new Response('Rate limit exceeded', { status: 429 });
}

await env.METADATA_KV.put(key, String(parseInt(count || '0') + 1), {
  expirationTtl: 60  // 1 minute
});
```

---

## Contributing

### Pull Request Process

1. Create feature branch: `git checkout -b feature/your-feature`
2. Make changes with clear commits
3. Test locally (both frontend and worker)
4. Update documentation if needed
5. Push and create PR
6. Wait for review

### Code Review Checklist

- [ ] Code follows style guide
- [ ] All functions have clear names
- [ ] Complex logic has comments
- [ ] No hardcoded credentials
- [ ] No console.log in production code
- [ ] Error handling is present
- [ ] Documentation is updated

---

## Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [Cloudflare R2 Docs](https://developers.cloudflare.com/r2/)
- [Cloudflare KV Docs](https://developers.cloudflare.com/kv/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

---

Happy coding! If you have questions, create an issue or reach out to the maintainers.
