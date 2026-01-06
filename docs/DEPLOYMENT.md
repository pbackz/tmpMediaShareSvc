# Deployment Guide - Flash Share

Complete step-by-step guide for deploying Flash Share to production on Cloudflare.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Cloudflare Setup](#cloudflare-setup)
- [Local Deployment Testing](#local-deployment-testing)
- [Production Deployment](#production-deployment)
- [Post-Deployment Configuration](#post-deployment-configuration)
- [Monitoring and Maintenance](#monitoring-and-maintenance)
- [Troubleshooting](#troubleshooting)
- [Rollback Procedures](#rollback-procedures)

---

## Overview

Flash Share deployment consists of two main components:

1. **Cloudflare Pages** - Hosts the Next.js frontend
2. **Cloudflare Worker** - Handles file upload/download operations

Both components share:
- **Cloudflare R2 Bucket** - File storage
- **Cloudflare KV Namespace** - Metadata storage

### Deployment Architecture

```
┌─────────────────────────────────────────┐
│        Cloudflare Network               │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Pages (Frontend)               │   │
│  │  your-app.pages.dev             │   │
│  └────────────┬────────────────────┘   │
│               │                         │
│  ┌────────────▼────────────────────┐   │
│  │  Worker (Backend)               │   │
│  │  your-worker.workers.dev        │   │
│  └────────┬───────────┬────────────┘   │
│           │           │                 │
│  ┌────────▼─────┐  ┌──▼──────────┐    │
│  │   R2 Bucket  │  │  KV Store   │    │
│  └──────────────┘  └─────────────┘    │
└─────────────────────────────────────────┘
```

---

## Prerequisites

### Required Accounts and Tools

- [ ] **Cloudflare Account** (Free tier is sufficient)
  - Sign up at [cloudflare.com](https://dash.cloudflare.com/sign-up)
- [ ] **GitHub Account** (for code hosting)
- [ ] **Node.js** v20+ installed locally
- [ ] **npm** v10+ installed
- [ ] **Wrangler CLI** installed globally

### Install Wrangler CLI

```bash
# Install globally
npm install -g wrangler

# Verify installation
wrangler --version

# Login to Cloudflare
wrangler login
```

This will open a browser window to authenticate with Cloudflare.

---

## Cloudflare Setup

### Step 1: Create R2 Bucket

```bash
# Create bucket
wrangler r2 bucket create flash-share-data-storage

# Verify creation
wrangler r2 bucket list
```

**Expected Output**:
```
Creating bucket 'flash-share-data-storage'
Created bucket 'flash-share-data-storage'
```

**Via Dashboard**:
1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com) → R2
2. Click "Create bucket"
3. Name: `flash-share-data-storage`
4. Location: Automatic
5. Click "Create bucket"

### Step 2: Create KV Namespace

```bash
# Create KV namespace
wrangler kv:namespace create "METADATA_KV"
```

**Expected Output**:
```
🌀 Creating namespace with title "tmp-share-media-srv-kkk-METADATA_KV"
✨ Success! Add the following to your wrangler.toml:

[[kv_namespaces]]
binding = "METADATA_KV"
id = "1bb2f71ed4d94aa6977556d0ce09d9a0"
```

**Copy the `id` for use in wrangler.toml**

**Via Dashboard**:
1. Go to Workers & Pages → KV
2. Click "Create namespace"
3. Name: `METADATA_KV`
4. Click "Add"
5. Copy the namespace ID

### Step 3: Generate R2 API Tokens

1. Go to R2 → Manage R2 API Tokens
2. Click "Create API Token"
3. Name: `flash-share-r2-access`
4. Permissions: "Admin Read & Write"
5. TTL: Never expire (or set expiration)
6. Click "Create API Token"
7. **Copy and save**:
   - Access Key ID
   - Secret Access Key
   - Account ID (from R2 overview page)

### Step 4: Update wrangler.toml

Update both `wrangler.toml` files with your KV namespace ID:

**Root `wrangler.toml`**:
```toml
name = "tmp-share-media-srv-kkk"
compatibility_date = "2024-01-01"
compatibility_flags = ["nodejs_compat"]
pages_build_output_dir = ".vercel/output/static"

[[kv_namespaces]]
binding = "METADATA_KV"
id = "YOUR_KV_NAMESPACE_ID_HERE"  # ← Update this

[[r2_buckets]]
binding = "R2_BUCKET"
bucket_name = "flash-share-data-storage"
```

**`workers/wrangler.toml`**:
```toml
name = "flash-share-upload-worker"
main = "upload-worker.js"
compatibility_date = "2024-01-01"

[[kv_namespaces]]
binding = "METADATA_KV"
id = "YOUR_KV_NAMESPACE_ID_HERE"  # ← Update this

[[r2_buckets]]
binding = "R2_BUCKET"
bucket_name = "flash-share-data-storage"
```

---

## Local Deployment Testing

Before deploying to production, test locally.

### Step 1: Configure Local Environment

Create `.dev.vars` in root directory:

```bash
R2_ACCOUNT_ID=your_account_id
R2_ACCESS_KEY_ID=your_access_key_id
R2_SECRET_ACCESS_KEY=your_secret_access_key
R2_BUCKET_NAME=flash-share-data-storage
```

### Step 2: Test Worker Locally

```bash
# Navigate to workers directory
cd workers

# Start worker in dev mode
npx wrangler dev

# Worker runs at http://localhost:8787
```

**Test Upload**:
```bash
# In a new terminal
curl -X POST http://localhost:8787/upload \
  -F "file=@test.jpg" \
  -F "expiresIn=24"

# Expected response:
# {"id":"aBc123XyZ9","expiresAt":1704153600000,"storageType":"cloudflare-r2"}
```

**Test Download**:
```bash
curl -I http://localhost:8787/file/aBc123XyZ9

# Expected: 200 OK with Content-Type header
```

### Step 3: Test Frontend Locally

```bash
# In project root
npm run dev

# Frontend runs at http://localhost:3000
```

**Manual Testing**:
1. Open http://localhost:3000
2. Select a file
3. Choose expiration time
4. Click "Générer le lien de partage"
5. Verify upload progress
6. Copy share link
7. Open share link in new tab
8. Verify file preview/download

### Step 4: Test Build Process

```bash
# Build for Cloudflare Pages
npm run build

# Expected output:
# ✓ Compiled successfully
# ✓ Generated static files in .vercel/output/static
```

**Verify build output**:
```bash
ls -la .vercel/output/static

# Should contain:
# - _worker.js (compiled Next.js)
# - Static assets
```

---

## Production Deployment

### Method 1: GitHub + Cloudflare Pages (Recommended)

#### Step 1: Push to GitHub

```bash
# Initialize git (if not already)
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit"

# Create GitHub repository (via GitHub UI)
# Then add remote:
git remote add origin https://github.com/your-username/flash-share.git

# Push
git push -u origin main
```

#### Step 2: Create Cloudflare Pages Project

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com) → Workers & Pages
2. Click "Create application" → "Pages" → "Connect to Git"
3. Connect GitHub account
4. Select your repository
5. Configure build:
   - **Project name**: `flash-share` (or your choice)
   - **Production branch**: `main`
   - **Framework preset**: None (or Next.js)
   - **Build command**: `npx @cloudflare/next-on-pages@1`
   - **Build output directory**: `.vercel/output/static`
6. Click "Save and Deploy"

#### Step 3: Configure Environment Variables

1. In Pages project → Settings → Environment variables
2. Add for **Production** environment:

| Variable | Value | Example |
|----------|-------|---------|
| R2_ACCOUNT_ID | Your account ID | `abc123def456` |
| R2_ACCESS_KEY_ID | Your R2 access key | `a1b2c3d4e5f6` |
| R2_SECRET_ACCESS_KEY | Your R2 secret key | `xyz789...` |
| R2_BUCKET_NAME | Bucket name | `flash-share-data-storage` |

3. Click "Save"

#### Step 4: Configure Bindings

1. In Pages project → Settings → Functions → Bindings
2. Add **KV Namespace Binding**:
   - Variable name: `METADATA_KV`
   - KV namespace: Select your namespace
   - Click "Save"
3. Add **R2 Bucket Binding**:
   - Variable name: `R2_BUCKET`
   - R2 bucket: `flash-share-data-storage`
   - Click "Save"

#### Step 5: Redeploy

1. Go to Deployments
2. Click "Retry deployment" on latest deployment
3. Wait for build to complete
4. Visit your Pages URL: `https://flash-share.pages.dev`

### Method 2: Wrangler CLI (Alternative)

```bash
# Build
npm run build

# Deploy Pages
wrangler pages deploy .vercel/output/static --project-name=flash-share

# Follow prompts to create project
```

**Configure bindings via CLI**:
```bash
# Add KV binding
wrangler pages deployment create \
  --project-name=flash-share \
  --binding METADATA_KV=kv:YOUR_KV_ID

# Add R2 binding
wrangler pages deployment create \
  --project-name=flash-share \
  --binding R2_BUCKET=r2:flash-share-data-storage
```

---

## Deploy Worker

### Step 1: Deploy Worker to Production

```bash
# Navigate to workers directory
cd workers

# Deploy
npx wrangler deploy
```

**Expected Output**:
```
✨ Compiled Worker successfully
✨ Uploading...
✨ Uploaded flash-share-upload-worker (1.23 KB)
✨ Published flash-share-upload-worker
  https://flash-share-upload-worker.your-subdomain.workers.dev
```

### Step 2: Note Worker URL

Copy the deployed Worker URL, e.g.:
```
https://flash-share-upload-worker.pierre-baconnier.workers.dev
```

### Step 3: Update Pages Environment Variable

1. Go to Pages project → Settings → Environment variables
2. Add/update:
   - **Name**: `NEXT_PUBLIC_WORKER_URL`
   - **Value**: Your worker URL
   - **Environment**: Production
3. Click "Save"
4. Redeploy Pages

### Step 4: Verify Worker Deployment

```bash
# Test upload
curl -X POST https://flash-share-upload-worker.your-subdomain.workers.dev/upload \
  -F "file=@test.jpg" \
  -F "expiresIn=24"

# Should return JSON with file ID
```

---

## Post-Deployment Configuration

### Step 1: Configure Custom Domain (Optional)

#### For Pages:
1. Pages project → Custom domains
2. Click "Set up a custom domain"
3. Enter domain: `share.yourdomain.com`
4. Add DNS records as instructed
5. Wait for SSL certificate provisioning

#### For Worker:
1. Workers → your-worker → Triggers
2. Click "Add Custom Domain"
3. Enter: `api.yourdomain.com`
4. Add DNS records

### Step 2: Configure Security Headers

Add to `next.config.js`:

```javascript
async headers() {
  return [
    {
      source: '/:path*',
      headers: [
        { key: 'X-Frame-Options', value: 'DENY' },
        { key: 'X-Content-Type-Options', value: 'nosniff' },
        { key: 'X-XSS-Protection', value: '1; mode=block' },
        { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
      ],
    },
  ];
}
```

Redeploy after changes.

### Step 3: Enable Cloudflare Features

#### Web Application Firewall (WAF):
1. Go to Security → WAF
2. Enable "Managed rules"
3. Set security level to "Medium" or "High"

#### Bot Fight Mode:
1. Go to Security → Bots
2. Enable "Bot Fight Mode" (free tier)

#### Rate Limiting:
1. Go to Security → Rate Limiting Rules
2. Create rule:
   - Name: "Upload rate limit"
   - Expression: `(http.request.uri.path contains "/upload")`
   - Characteristics: IP address
   - Requests: 10
   - Period: 1 minute
   - Action: Block

### Step 4: Configure Analytics

1. Go to Analytics → Web Analytics
2. Enable "Web Analytics"
3. Add script tag to `app/layout.tsx` if desired

---

## Monitoring and Maintenance

### Monitor Worker Logs

```bash
# Tail real-time logs
wrangler tail flash-share-upload-worker

# Filter for errors
wrangler tail flash-share-upload-worker --status=error
```

**Via Dashboard**:
1. Workers → your-worker → Logs
2. View real-time logs
3. Filter by status, search, etc.

### Monitor Pages Deployment

1. Pages project → Analytics
2. View:
   - Requests per second
   - Bandwidth
   - Errors
   - Geographic distribution

### Monitor R2 Usage

1. R2 → Overview
2. View:
   - Storage used
   - Operations count
   - Bandwidth

### Monitor KV Usage

1. KV → Namespace → Usage
2. View:
   - Read operations
   - Write operations
   - Delete operations

### Set Up Alerts (Cloudflare Notifications)

1. Account → Notifications
2. Create notification:
   - Type: "Worker exceeded CPU limit"
   - Type: "Pages deployment failed"
   - Delivery: Email

---

## Troubleshooting

### Common Deployment Issues

#### Issue: Build Fails with "Module not found"

```bash
# Solution: Install dependencies
npm install

# Clean cache
rm -rf .next node_modules
npm install
npm run build
```

#### Issue: "KV namespace binding not found"

```toml
# Solution: Verify wrangler.toml has correct KV ID
[[kv_namespaces]]
binding = "METADATA_KV"
id = "1bb2f71ed4d94aa6977556d0ce09d9a0"  # ← Check this
```

**In Pages Dashboard**:
1. Settings → Functions → Bindings
2. Ensure KV binding exists with name `METADATA_KV`

#### Issue: "R2 bucket not found"

```bash
# Solution: Verify bucket exists
wrangler r2 bucket list

# Create if missing
wrangler r2 bucket create flash-share-data-storage
```

**In Pages Dashboard**:
1. Settings → Functions → Bindings
2. Ensure R2 binding exists with name `R2_BUCKET`

#### Issue: Worker returns CORS error

```javascript
// Solution: Ensure CORS headers in worker
const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type',
};

// Apply to all responses
return new Response(data, {
  headers: { ...headers, ...corsHeaders }
});
```

#### Issue: "413 Payload Too Large"

```javascript
// Solution: Increase limit in next.config.js
experimental: {
  serverActions: {
    bodySizeLimit: '2gb'  // Increase from 1gb
  }
}
```

#### Issue: File upload succeeds but download fails

```bash
# Check if file exists in R2
wrangler r2 object list flash-share-data-storage

# Check if metadata exists in KV
wrangler kv:key get --binding METADATA_KV "metadata:FILE_ID"
```

### Debug Worker in Production

```bash
# View real-time logs
wrangler tail flash-share-upload-worker

# Upload a test file and watch logs
curl -X POST https://your-worker.workers.dev/upload \
  -F "file=@test.jpg" \
  -F "expiresIn=24"
```

### Debug Pages Deployment

```bash
# View deployment logs
wrangler pages deployment list --project-name=flash-share

# View specific deployment
wrangler pages deployment tail --project-name=flash-share
```

---

## Rollback Procedures

### Rollback Pages Deployment

**Via Dashboard**:
1. Pages project → Deployments
2. Find previous successful deployment
3. Click "..." → "Rollback to this deployment"
4. Confirm

**Via CLI**:
```bash
# List deployments
wrangler pages deployment list --project-name=flash-share

# Promote a specific deployment
wrangler pages deployment promote <deployment-id> --project-name=flash-share
```

### Rollback Worker Deployment

**Via Dashboard**:
1. Workers → your-worker → Deployments
2. Select previous version
3. Click "Rollback"

**Via CLI**:
```bash
# Deploy previous version from git
git checkout <previous-commit>
cd workers
npx wrangler deploy
```

### Rollback Configuration Changes

**Environment Variables**:
1. Pages → Settings → Environment variables
2. Edit variable
3. Change to previous value
4. Save
5. Redeploy

**Bindings**:
1. Pages → Settings → Functions → Bindings
2. Remove incorrect binding
3. Add correct binding
4. Redeploy

---

## Deployment Checklist

### Pre-Deployment

- [ ] Code tested locally
- [ ] Dependencies updated (`npm update`)
- [ ] Build succeeds locally (`npm run build`)
- [ ] Environment variables documented
- [ ] Secrets not committed to git

### Deployment

- [ ] R2 bucket created
- [ ] KV namespace created
- [ ] Worker deployed
- [ ] Pages deployed
- [ ] Environment variables set
- [ ] Bindings configured

### Post-Deployment

- [ ] Test upload flow
- [ ] Test download flow
- [ ] Test file expiration
- [ ] Verify error handling
- [ ] Check logs for errors
- [ ] Monitor performance

### Production Readiness

- [ ] Custom domain configured (optional)
- [ ] SSL certificate active
- [ ] Security headers configured
- [ ] Rate limiting enabled
- [ ] WAF enabled
- [ ] Analytics enabled
- [ ] Alerts configured

---

## Continuous Deployment

### GitHub Actions (Optional)

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Cloudflare

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Deploy Worker
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          workingDirectory: 'workers'
          command: deploy

      - name: Deploy Pages
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          command: pages deploy .vercel/output/static --project-name=flash-share
```

**Setup**:
1. Generate Cloudflare API token
2. Add as GitHub secret: `CLOUDFLARE_API_TOKEN`
3. Push to main branch
4. Automatic deployment on every push

---

## Cost Estimation

### Cloudflare Free Tier Limits

| Service | Free Tier | Overage Cost |
|---------|-----------|--------------|
| Pages | 500 builds/month | N/A |
| Workers | 100,000 req/day | $0.50/million |
| R2 Storage | 10 GB | $0.015/GB/month |
| R2 Operations | Class A: 1M/month | $4.50/million |
| KV Reads | 100,000/day | $0.50/million |
| KV Writes | 1,000/day | $5.00/million |

### Estimated Monthly Costs (Moderate Usage)

Assuming:
- 10,000 uploads/month
- 50,000 downloads/month
- 100 GB storage
- Average file size: 10 MB

**Costs**:
- Pages: Free
- Workers: Free (within 100k req/day)
- R2 Storage: 100 GB × $0.015 = $1.50
- R2 Class B (reads): Free (within 10M/month)
- R2 Class A (writes): 10k × $0.0000045 = $0.045
- KV Reads: 50k/month = Free
- KV Writes: 10k/month = Free

**Total: ~$1.55/month**

---

## Support and Resources

### Documentation

- [Cloudflare Pages Docs](https://developers.cloudflare.com/pages/)
- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [Cloudflare R2 Docs](https://developers.cloudflare.com/r2/)
- [Cloudflare KV Docs](https://developers.cloudflare.com/kv/)
- [Next.js Deployment Docs](https://nextjs.org/docs/app/building-your-application/deploying)

### Community

- [Cloudflare Community](https://community.cloudflare.com/)
- [Cloudflare Discord](https://discord.cloudflare.com/)
- [Next.js Discord](https://nextjs.org/discord)

### Getting Help

1. Check [Cloudflare Status](https://www.cloudflarestatus.com/)
2. Search [Community Forums](https://community.cloudflare.com/)
3. Open GitHub issue in this repository
4. Contact Cloudflare Support (paid plans)

---

Congratulations! Your Flash Share application is now deployed and ready for production use.
