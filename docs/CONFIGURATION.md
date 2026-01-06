# Configuration Guide - Flash Share

Complete configuration reference for Flash Share temporary file sharing application.

## Table of Contents

- [Environment Variables](#environment-variables)
- [Cloudflare Configuration](#cloudflare-configuration)
- [Next.js Configuration](#nextjs-configuration)
- [TypeScript Configuration](#typescript-configuration)
- [Tailwind CSS Configuration](#tailwind-css-configuration)
- [Worker Configuration](#worker-configuration)
- [Build Configuration](#build-configuration)
- [Runtime Configuration](#runtime-configuration)

---

## Environment Variables

### Development Environment (.dev.vars)

File: `.dev.vars` (root directory)

```bash
# Cloudflare Account ID
R2_ACCOUNT_ID=your_account_id_here

# R2 Access Credentials
R2_ACCESS_KEY_ID=your_access_key_id_here
R2_SECRET_ACCESS_KEY=your_secret_access_key_here

# R2 Bucket Name
R2_BUCKET_NAME=flash-share-data-storage
```

**How to Get These Values**:

1. **R2_ACCOUNT_ID**:
   - Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
   - Go to R2 → Overview
   - Copy "Account ID" from the right sidebar

2. **R2_ACCESS_KEY_ID & R2_SECRET_ACCESS_KEY**:
   - Go to R2 → Manage R2 API Tokens
   - Click "Create API Token"
   - Set permissions: "Admin Read & Write"
   - Copy Access Key ID and Secret Access Key

3. **R2_BUCKET_NAME**:
   - Your R2 bucket name (e.g., `flash-share-data-storage`)
   - Created during R2 setup

### Production Environment

For Cloudflare Pages deployment, set in dashboard:

1. Go to your Pages project
2. Settings → Environment variables
3. Add variables for Production environment

**Required Variables**:

| Variable | Example | Description |
|----------|---------|-------------|
| R2_ACCOUNT_ID | `abc123def456` | Cloudflare account ID |
| R2_ACCESS_KEY_ID | `a1b2c3d4e5f6` | R2 API access key |
| R2_SECRET_ACCESS_KEY | `xyz789...` | R2 API secret key |
| R2_BUCKET_NAME | `flash-share-data-storage` | R2 bucket name |

**Optional Variables**:

| Variable | Default | Description |
|----------|---------|-------------|
| NEXT_PUBLIC_WORKER_URL | `https://flash-share-upload-worker.pierre-baconnier.workers.dev` | Worker endpoint URL |
| WORKER_URL | Same as above | Backend-only worker URL |

### Environment Variable Usage

**In Next.js Code**:
```typescript
// Public variables (available in browser)
const workerUrl = process.env.NEXT_PUBLIC_WORKER_URL ||
  'https://flash-share-upload-worker.pierre-baconnier.workers.dev';

// Server-only variables (not exposed to browser)
const r2AccountId = process.env.R2_ACCOUNT_ID;
```

**In Worker Code**:
```javascript
// Bindings (not env vars) - configured in wrangler.toml
env.R2_BUCKET  // R2 bucket binding
env.METADATA_KV  // KV namespace binding
```

---

## Cloudflare Configuration

### Main Wrangler Config (wrangler.toml)

File: `wrangler.toml` (root directory)

```toml
# Project name
name = "tmp-share-media-srv-kkk"

# Cloudflare Workers compatibility date
compatibility_date = "2024-01-01"

# Enable Node.js compatibility
compatibility_flags = ["nodejs_compat"]

# Build output directory for Pages
pages_build_output_dir = ".vercel/output/static"

# KV namespace binding
[[kv_namespaces]]
binding = "METADATA_KV"
id = "1bb2f71ed4d94aa6977556d0ce09d9a0"

# R2 bucket binding
[[r2_buckets]]
binding = "R2_BUCKET"
bucket_name = "flash-share-data-storage"
```

**Configuration Breakdown**:

| Field | Value | Description |
|-------|-------|-------------|
| `name` | `tmp-share-media-srv-kkk` | Project identifier |
| `compatibility_date` | `2024-01-01` | Worker runtime version |
| `compatibility_flags` | `["nodejs_compat"]` | Node.js API support |
| `pages_build_output_dir` | `.vercel/output/static` | Pages deployment directory |

**KV Namespace**:
- `binding`: Variable name in code (`env.METADATA_KV`)
- `id`: KV namespace ID (from Cloudflare dashboard)

**R2 Bucket**:
- `binding`: Variable name in code (`env.R2_BUCKET`)
- `bucket_name`: R2 bucket name

### Worker Wrangler Config (workers/wrangler.toml)

File: `workers/wrangler.toml`

```toml
# Worker name
name = "flash-share-upload-worker"

# Main worker file
main = "upload-worker.js"

# Compatibility date
compatibility_date = "2024-01-01"

# KV namespace binding (same as main project)
[[kv_namespaces]]
binding = "METADATA_KV"
id = "1bb2f71ed4d94aa6977556d0ce09d9a0"

# R2 bucket binding (same as main project)
[[r2_buckets]]
binding = "R2_BUCKET"
bucket_name = "flash-share-data-storage"
```

**Key Points**:
- Worker and Pages share same KV namespace
- Worker and Pages share same R2 bucket
- Worker deployed separately from Pages

### Creating KV Namespace

```bash
# Create KV namespace
wrangler kv:namespace create "METADATA_KV"

# Output will show:
# [[kv_namespaces]]
# binding = "METADATA_KV"
# id = "1bb2f71ed4d94aa6977556d0ce09d9a0"

# Add to wrangler.toml
```

### Creating R2 Bucket

```bash
# Create R2 bucket
wrangler r2 bucket create flash-share-data-storage

# Add to wrangler.toml:
# [[r2_buckets]]
# binding = "R2_BUCKET"
# bucket_name = "flash-share-data-storage"
```

---

## Next.js Configuration

File: `next.config.js`

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    serverActions: {
      bodySizeLimit: '1gb'  // Allow 1GB uploads
    }
  },
  images: {
    unoptimized: true  // Required for Cloudflare Pages
  }
}

module.exports = nextConfig
```

### Configuration Options

#### Server Actions

```javascript
experimental: {
  serverActions: {
    bodySizeLimit: '1gb'  // Max upload size
  }
}
```

**Valid Values**:
- `'1mb'` - 1 megabyte
- `'10mb'` - 10 megabytes
- `'100mb'` - 100 megabytes
- `'1gb'` - 1 gigabyte

**Default**: `1mb`

#### Images

```javascript
images: {
  unoptimized: true
}
```

**Why `unoptimized: true`**:
- Cloudflare Pages doesn't support Next.js Image Optimization
- Disables automatic image optimization
- Required for successful deployment

#### Other Options (Not Used)

```javascript
// Redirect www to non-www
async redirects() {
  return [
    {
      source: '/:path*',
      has: [{ type: 'host', value: 'www.example.com' }],
      destination: 'https://example.com/:path*',
      permanent: true
    }
  ]
}

// Custom headers
async headers() {
  return [
    {
      source: '/:path*',
      headers: [
        { key: 'X-Frame-Options', value: 'DENY' },
        { key: 'X-Content-Type-Options', value: 'nosniff' }
      ]
    }
  ]
}
```

---

## TypeScript Configuration

File: `tsconfig.json`

```json
{
  "compilerOptions": {
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": ["./*"]
    },
    "types": ["@cloudflare/workers-types"]
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

### Key Configuration

| Option | Value | Description |
|--------|-------|-------------|
| `lib` | `["dom", "dom.iterable", "esnext"]` | Available APIs |
| `strict` | `true` | Enable all strict checks |
| `moduleResolution` | `bundler` | Modern module resolution |
| `jsx` | `preserve` | Keep JSX for Next.js |
| `paths` | `{"@/*": ["./*"]}` | Path alias for imports |
| `types` | `["@cloudflare/workers-types"]` | Cloudflare types |

### Path Aliases

```typescript
// Instead of:
import { uploadFile } from '../../lib/r2-storage';

// Use:
import { uploadFile } from '@/lib/r2-storage';
```

---

## Tailwind CSS Configuration

File: `tailwind.config.ts`

```typescript
import type { Config } from 'tailwindcss'

const config: Config = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        background: 'var(--background)',
        foreground: 'var(--foreground)',
      },
      animation: {
        'glow-pulse': 'glow-pulse 2s ease-in-out infinite',
        'particles': 'particles 20s linear infinite',
      },
      keyframes: {
        'glow-pulse': {
          '0%, 100%': {
            boxShadow: '0 0 20px rgba(139, 92, 246, 0.5)'
          },
          '50%': {
            boxShadow: '0 0 40px rgba(139, 92, 246, 0.8), 0 0 60px rgba(34, 211, 238, 0.4)'
          },
        },
        'particles': {
          '0%': { transform: 'translateY(0) translateX(0)' },
          '100%': { transform: 'translateY(-100vh) translateX(50vw)' },
        },
      },
    },
  },
  plugins: [],
}
export default config
```

### Custom Animations

**Glow Pulse** (neon glow effect):
```css
/* Used in buttons and containers */
animation: glow-pulse 2s ease-in-out infinite;
```

**Particles** (background animation):
```css
/* Used in background decoration */
animation: particles 20s linear infinite;
```

### Custom Colors

```typescript
colors: {
  background: 'var(--background)',  // From globals.css
  foreground: 'var(--foreground)',  // From globals.css
}
```

**CSS Variables** (in `app/globals.css`):
```css
:root {
  --background: #0a0a0a;
  --foreground: #ededed;
}
```

### Content Paths

```typescript
content: [
  './pages/**/*.{js,ts,jsx,tsx,mdx}',
  './components/**/*.{js,ts,jsx,tsx,mdx}',
  './app/**/*.{js,ts,jsx,tsx,mdx}',
]
```

**Purpose**: Tells Tailwind where to look for class names to include in final CSS.

---

## Worker Configuration

### Worker Environment Bindings

Accessed in worker code via `env` parameter:

```javascript
export default {
  async fetch(request, env, ctx) {
    // Access R2 bucket
    const file = await env.R2_BUCKET.get('filename.jpg');

    // Access KV namespace
    const metadata = await env.METADATA_KV.get('metadata:id');

    return new Response('OK');
  }
}
```

### Worker Limits

| Limit | Free Tier | Paid Tier |
|-------|-----------|-----------|
| CPU Time | 10ms/request | 50ms/request |
| Memory | 128 MB | 128 MB |
| Request Size | 100 MB | 500 MB |
| Subrequests | 50 | 1000 |

### Worker CORS Configuration

```javascript
const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type',
  'Access-Control-Max-Age': '86400',
};

// Apply to all responses
return new Response(data, {
  headers: { ...headers, ...corsHeaders }
});
```

**Customization**:
```javascript
// Restrict to specific domain
'Access-Control-Allow-Origin': 'https://your-app.pages.dev'

// Allow credentials
'Access-Control-Allow-Credentials': 'true'
```

---

## Build Configuration

### Package.json Scripts

File: `package.json`

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "npx @cloudflare/next-on-pages@1",
    "start": "next start",
    "lint": "next lint",
    "pages:build": "npx @cloudflare/next-on-pages@1",
    "pages:deploy": "npm run pages:build && wrangler pages deploy .vercel/output/static",
    "pages:dev": "npx @cloudflare/next-on-pages --dev"
  }
}
```

### Script Breakdown

| Script | Command | Purpose |
|--------|---------|---------|
| `dev` | `next dev` | Local development server |
| `build` | `npx @cloudflare/next-on-pages@1` | Build for Cloudflare Pages |
| `start` | `next start` | Production server (local) |
| `lint` | `next lint` | Run ESLint |
| `pages:build` | Same as `build` | Explicit Pages build |
| `pages:deploy` | Build + deploy | Deploy to Cloudflare Pages |
| `pages:dev` | `npx @cloudflare/next-on-pages --dev` | Local Pages dev mode |

### Build Process

```bash
# Development
npm run dev
# → Starts Next.js at http://localhost:3000

# Production build
npm run build
# → Builds Next.js app
# → Adapts for Cloudflare Pages
# → Output: .vercel/output/static

# Deploy
npm run pages:deploy
# → Runs build
# → Deploys to Cloudflare Pages
```

---

## Runtime Configuration

### File Upload Limits

**Client-Side** (app/page.tsx):
```typescript
const MAX_FILE_SIZE = 1024 * 1024 * 1024; // 1GB

if (file.size > MAX_FILE_SIZE) {
  alert('File exceeds maximum size of 1GB');
  return;
}
```

**Server-Side** (next.config.js):
```javascript
experimental: {
  serverActions: {
    bodySizeLimit: '1gb'
  }
}
```

**Worker-Side** (workers/upload-worker.js):
```javascript
const MAX_SIZE = 1024 * 1024 * 1024; // 1GB

if (fileSize > MAX_SIZE) {
  return new Response('File too large', { status: 413 });
}
```

### Expiration Time Options

**Frontend** (app/page.tsx):
```typescript
const expirationOptions = [
  { label: '1 heure', value: 1 },
  { label: '6 heures', value: 6 },
  { label: '24 heures', value: 24 },
  { label: '3 jours', value: 72 },
  { label: '1 semaine', value: 168 },
];
```

**Validation**:
```typescript
const MIN_EXPIRATION = 1;    // 1 hour
const MAX_EXPIRATION = 168;  // 1 week

if (expiresIn < MIN_EXPIRATION || expiresIn > MAX_EXPIRATION) {
  return new Response('Invalid expiration', { status: 400 });
}
```

### Allowed File Types

**Configuration** (lib/file-validation.ts):
```typescript
export const ALLOWED_EXTENSIONS = [
  // Images
  'jpg', 'jpeg', 'png', 'gif', 'webp', 'svg',

  // Videos
  'mp4', 'webm', 'mov',

  // Documents
  'pdf', 'txt',

  // Audio
  'mp3', 'wav'
];

export const BLOCKED_EXTENSIONS = [
  // Executables
  'exe', 'bat', 'cmd', 'com', 'scr', 'pif',

  // Scripts
  'vbs', 'js', 'jar', 'sh', 'bash', 'ps1',

  // Installers
  'msi', 'dmg', 'deb', 'rpm'
];
```

**Customization**:
```typescript
// Add new allowed type
ALLOWED_EXTENSIONS.push('zip', 'rar');

// Add new blocked type
BLOCKED_EXTENSIONS.push('apk', 'ipa');
```

---

## Configuration Checklist

### Local Development Setup

- [ ] Install dependencies: `npm install`
- [ ] Create `.dev.vars` file
- [ ] Add R2 credentials to `.dev.vars`
- [ ] Create KV namespace: `wrangler kv:namespace create "METADATA_KV"`
- [ ] Create R2 bucket: `wrangler r2 bucket create flash-share-data-storage`
- [ ] Update `wrangler.toml` with KV/R2 IDs
- [ ] Run: `npm run dev`

### Production Deployment Setup

- [ ] Push code to GitHub
- [ ] Create Cloudflare Pages project
- [ ] Connect GitHub repository
- [ ] Set build command: `npx @cloudflare/next-on-pages@1`
- [ ] Set build output: `.vercel/output/static`
- [ ] Add environment variables in Pages dashboard
- [ ] Bind KV namespace in Pages settings
- [ ] Bind R2 bucket in Pages settings
- [ ] Deploy Worker: `cd workers && wrangler deploy`
- [ ] Update `NEXT_PUBLIC_WORKER_URL` in Pages env vars
- [ ] Deploy Pages: `npm run pages:deploy`

### Security Checklist

- [ ] Enable Cloudflare WAF (Web Application Firewall)
- [ ] Configure rate limiting (10 req/min for uploads)
- [ ] Review CORS settings
- [ ] Enable Cloudflare Bot Fight Mode
- [ ] Configure CSP headers
- [ ] Review file type whitelist/blacklist
- [ ] Test file size limits
- [ ] Verify auto-expiration works

---

## Troubleshooting Configuration Issues

### Common Issues

**Issue**: `Error: KV namespace not found`
```bash
# Solution: Verify KV namespace ID in wrangler.toml
wrangler kv:namespace list

# Update wrangler.toml with correct ID
[[kv_namespaces]]
binding = "METADATA_KV"
id = "your-kv-id-here"
```

**Issue**: `Error: R2 bucket not found`
```bash
# Solution: Verify R2 bucket exists
wrangler r2 bucket list

# Create if missing
wrangler r2 bucket create flash-share-data-storage
```

**Issue**: `Error: Body size exceeds limit`
```javascript
// Solution: Increase bodySizeLimit in next.config.js
experimental: {
  serverActions: {
    bodySizeLimit: '2gb'  // Increase limit
  }
}
```

**Issue**: `CORS error when calling Worker`
```javascript
// Solution: Verify CORS headers in worker
const corsHeaders = {
  'Access-Control-Allow-Origin': '*',  // Or specific domain
  'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type',
};
```

---

This configuration guide covers all aspects of setting up and customizing Flash Share. For deployment-specific instructions, see `DEPLOYMENT_GUIDE.md`.
