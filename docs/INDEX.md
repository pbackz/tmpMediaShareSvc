# Flash Share - Documentation Index

Complete documentation index for Flash Share temporary file sharing application.

## Table of Contents

- [Quick Navigation](#quick-navigation)
- [Getting Started](#getting-started)
- [Core Documentation](#core-documentation)
- [Reference Documentation](#reference-documentation)
- [Guides and Tutorials](#guides-and-tutorials)
- [Advanced Topics](#advanced-topics)
- [Troubleshooting](#troubleshooting)

---

## Quick Navigation

### I want to...

- **Start using the application** → [User Guide](#user-guide)
- **Set up for local development** → [Developer Guide - Getting Started](DEVELOPER_GUIDE.md#getting-started)
- **Deploy to production** → [Deployment Guide](DEPLOYMENT.md)
- **Understand the architecture** → [Architecture Documentation](ARCHITECTURE.md)
- **Configure the application** → [Configuration Guide](CONFIGURATION.md)
- **Use the API** → [API Reference](API_REFERENCE.md)
- **Add a new feature** → [Developer Guide - Component Development](DEVELOPER_GUIDE.md#component-development)
- **Fix a bug** → [Developer Guide - Debugging](DEVELOPER_GUIDE.md#debugging)
- **Troubleshoot an issue** → [Deployment Guide - Troubleshooting](DEPLOYMENT.md#troubleshooting)

---

## Getting Started

### For End Users

**Using Flash Share**:
1. Visit the application URL
2. Upload a file (drag-and-drop or click)
3. Choose expiration time
4. Get shareable link and QR code
5. Share with anyone

**File Requirements**:
- Max size: 1GB
- Allowed types: Images, videos, PDFs, audio, text
- Expiration: 1 hour to 1 week

### For Developers

**Quick Start**:
1. Clone repository
2. Install dependencies: `npm install`
3. Configure environment: Copy `.dev.vars.example` to `.dev.vars`
4. Start dev server: `npm run dev`

**Detailed Setup**:
→ See [Developer Guide - Getting Started](DEVELOPER_GUIDE.md#getting-started)

### For Deployers

**Quick Deploy**:
1. Create Cloudflare account
2. Install Wrangler CLI: `npm install -g wrangler`
3. Create R2 bucket and KV namespace
4. Deploy Worker: `cd workers && npx wrangler deploy`
5. Deploy Pages: `npm run pages:deploy`

**Detailed Deployment**:
→ See [Deployment Guide](DEPLOYMENT.md)

---

## Core Documentation

### 1. README and Overview

**File**: [README_COMPREHENSIVE.md](../README_COMPREHENSIVE.md)

**Contents**:
- Project overview
- Features
- Quick start
- Technology stack
- Project structure
- Documentation index
- License and support

**When to read**: First-time introduction to the project

---

### 2. Architecture Documentation

**File**: [ARCHITECTURE.md](ARCHITECTURE.md)

**Contents**:
- System overview
- Architecture diagrams
- Technology stack details
- Component architecture
- Data flow
- Storage architecture
- Deployment architecture
- Security architecture
- Performance considerations
- Scalability

**When to read**:
- Understanding how the system works
- Making architectural decisions
- Planning system changes
- Performance optimization

**Key Sections**:
- [System Overview](ARCHITECTURE.md#system-overview)
- [Architecture Diagram](ARCHITECTURE.md#architecture-diagram)
- [Data Flow](ARCHITECTURE.md#data-flow)
- [Storage Architecture](ARCHITECTURE.md#storage-architecture)
- [Security Architecture](ARCHITECTURE.md#security-architecture)

---

### 3. Configuration Guide

**File**: [CONFIGURATION.md](CONFIGURATION.md)

**Contents**:
- Environment variables
- Cloudflare configuration
- Next.js configuration
- TypeScript configuration
- Tailwind CSS configuration
- Worker configuration
- Build configuration
- Runtime configuration

**When to read**:
- Setting up environment
- Changing configuration
- Troubleshooting config issues
- Customizing the application

**Key Sections**:
- [Environment Variables](CONFIGURATION.md#environment-variables)
- [Cloudflare Configuration](CONFIGURATION.md#cloudflare-configuration)
- [Runtime Configuration](CONFIGURATION.md#runtime-configuration)

---

### 4. Developer Guide

**File**: [DEVELOPER_GUIDE.md](DEVELOPER_GUIDE.md)

**Contents**:
- Getting started
- Development workflow
- Project structure
- Code style guide
- Component development
- API development
- Worker development
- Testing
- Debugging
- Common tasks
- Performance optimization
- Security best practices
- Contributing

**When to read**:
- Starting development
- Writing code
- Adding features
- Debugging issues
- Following best practices

**Key Sections**:
- [Getting Started](DEVELOPER_GUIDE.md#getting-started)
- [Development Workflow](DEVELOPER_GUIDE.md#development-workflow)
- [Code Style Guide](DEVELOPER_GUIDE.md#code-style-guide)
- [Common Tasks](DEVELOPER_GUIDE.md#common-tasks)
- [Debugging](DEVELOPER_GUIDE.md#debugging)

---

### 5. API Reference

**File**: [API_REFERENCE.md](API_REFERENCE.md)

**Contents**:
- API overview
- Authentication
- Base URLs
- Next.js API routes
- Cloudflare Worker API
- Error handling
- Rate limits
- Data models
- Security considerations
- Client SDK examples

**When to read**:
- Integrating with the API
- Understanding endpoints
- Building API clients
- Debugging API issues

**Key Sections**:
- [Upload File](API_REFERENCE.md#upload-file)
- [Download File](API_REFERENCE.md#download-file)
- [Error Handling](API_REFERENCE.md#error-handling)
- [Data Models](API_REFERENCE.md#data-models)

---

### 6. Deployment Guide

**File**: [DEPLOYMENT.md](DEPLOYMENT.md)

**Contents**:
- Deployment overview
- Prerequisites
- Cloudflare setup
- Local deployment testing
- Production deployment
- Post-deployment configuration
- Monitoring and maintenance
- Troubleshooting
- Rollback procedures
- Cost estimation

**When to read**:
- Deploying to production
- Setting up infrastructure
- Troubleshooting deployments
- Monitoring production
- Estimating costs

**Key Sections**:
- [Cloudflare Setup](DEPLOYMENT.md#cloudflare-setup)
- [Production Deployment](DEPLOYMENT.md#production-deployment)
- [Monitoring](DEPLOYMENT.md#monitoring-and-maintenance)
- [Troubleshooting](DEPLOYMENT.md#troubleshooting)

---

## Reference Documentation

### API Endpoints

| Endpoint | Method | Description | Reference |
|----------|--------|-------------|-----------|
| `/api/upload` | POST | Upload file | [API Reference](API_REFERENCE.md#upload-file) |
| `/api/file/:id` | GET | Download file | [API Reference](API_REFERENCE.md#download-file) |
| `/api/file/:id` | HEAD | Get metadata | [API Reference](API_REFERENCE.md#get-file-metadata-head) |

### Configuration Files

| File | Purpose | Reference |
|------|---------|-----------|
| `next.config.js` | Next.js settings | [Configuration](CONFIGURATION.md#nextjs-configuration) |
| `wrangler.toml` | Cloudflare config | [Configuration](CONFIGURATION.md#cloudflare-configuration) |
| `tsconfig.json` | TypeScript settings | [Configuration](CONFIGURATION.md#typescript-configuration) |
| `tailwind.config.ts` | Tailwind CSS | [Configuration](CONFIGURATION.md#tailwind-css-configuration) |
| `.dev.vars` | Development env | [Configuration](CONFIGURATION.md#environment-variables) |

### Key Components

| Component | Location | Purpose | Reference |
|-----------|----------|---------|-----------|
| Upload Page | `app/page.tsx` | File upload UI | [Developer Guide](DEVELOPER_GUIDE.md#component-development) |
| Share Page | `app/share/ShareClient.tsx` | File viewer | [Developer Guide](DEVELOPER_GUIDE.md#component-development) |
| Upload API | `app/api/upload/route.ts` | Upload endpoint | [API Reference](API_REFERENCE.md#upload-file) |
| Download API | `app/api/file/[id]/route.ts` | Download endpoint | [API Reference](API_REFERENCE.md#download-file) |
| Worker | `workers/upload-worker.js` | Backend logic | [Developer Guide](DEVELOPER_GUIDE.md#worker-development) |
| File Validation | `lib/file-validation.ts` | Security validation | [Architecture](ARCHITECTURE.md#security-architecture) |

---

## Guides and Tutorials

### How-To Guides

#### For Users

- **How to Upload a File** → [README - Quick Start](../README_COMPREHENSIVE.md#quick-start)
- **How to Share a Link** → [README - Features](../README_COMPREHENSIVE.md#features)
- **How to Use QR Codes** → [README - Features](../README_COMPREHENSIVE.md#features)

#### For Developers

- **How to Set Up Development Environment** → [Developer Guide - Getting Started](DEVELOPER_GUIDE.md#getting-started)
- **How to Add a New File Type** → [Developer Guide - Common Tasks](DEVELOPER_GUIDE.md#adding-a-new-file-type)
- **How to Change Upload Limit** → [Developer Guide - Common Tasks](DEVELOPER_GUIDE.md#changing-upload-limit)
- **How to Add Expiration Option** → [Developer Guide - Common Tasks](DEVELOPER_GUIDE.md#adding-a-new-expiration-option)
- **How to Create a New API Route** → [Developer Guide - API Development](DEVELOPER_GUIDE.md#creating-a-new-api-route)
- **How to Debug Worker** → [Developer Guide - Debugging](DEVELOPER_GUIDE.md#worker-debugging)

#### For Deployers

- **How to Deploy to Cloudflare Pages** → [Deployment Guide - Production Deployment](DEPLOYMENT.md#production-deployment)
- **How to Deploy Worker** → [Deployment Guide - Deploy Worker](DEPLOYMENT.md#deploy-worker)
- **How to Set Up Custom Domain** → [Deployment Guide - Post-Deployment](DEPLOYMENT.md#step-1-configure-custom-domain-optional)
- **How to Enable Rate Limiting** → [Deployment Guide - Post-Deployment](DEPLOYMENT.md#rate-limiting)
- **How to Monitor Production** → [Deployment Guide - Monitoring](DEPLOYMENT.md#monitoring-and-maintenance)
- **How to Rollback Deployment** → [Deployment Guide - Rollback](DEPLOYMENT.md#rollback-procedures)

### Tutorials

#### Basic Tutorials

1. **Upload Your First File**
   - Local setup
   - Start dev server
   - Upload test file
   - View share page
   - → [Developer Guide - Getting Started](DEVELOPER_GUIDE.md#getting-started)

2. **Deploy to Production**
   - Create Cloudflare account
   - Set up resources
   - Deploy Worker
   - Deploy Pages
   - Test production
   - → [Deployment Guide](DEPLOYMENT.md)

#### Advanced Tutorials

1. **Add Custom File Type Support**
   - Update validation
   - Add preview component
   - Test locally
   - Deploy changes
   - → [Developer Guide - Common Tasks](DEVELOPER_GUIDE.md#adding-a-new-file-type)

2. **Implement Rate Limiting**
   - Configure Cloudflare rules
   - Add Worker logic
   - Test limits
   - Monitor usage
   - → [Deployment Guide - Rate Limiting](DEPLOYMENT.md#rate-limiting)

3. **Optimize Performance**
   - Profile application
   - Implement code splitting
   - Optimize Worker
   - Monitor metrics
   - → [Developer Guide - Performance](DEVELOPER_GUIDE.md#performance-optimization)

---

## Advanced Topics

### Architecture Deep Dives

- **Edge Computing with Cloudflare** → [Architecture - System Overview](ARCHITECTURE.md#system-overview)
- **R2 Storage Patterns** → [Architecture - Storage Architecture](ARCHITECTURE.md#storage-architecture)
- **KV Auto-Expiration** → [Architecture - Storage Architecture](ARCHITECTURE.md#cloudflare-kv-metadata-store)
- **Request Flow** → [Architecture - Data Flow](ARCHITECTURE.md#data-flow)
- **Security Model** → [Architecture - Security Architecture](ARCHITECTURE.md#security-architecture)

### Performance Optimization

- **Worker Optimization** → [Developer Guide - Performance](DEVELOPER_GUIDE.md#performance-optimization)
- **Frontend Optimization** → [Architecture - Performance](ARCHITECTURE.md#performance-considerations)
- **Streaming Large Files** → [Developer Guide - Worker Development](DEVELOPER_GUIDE.md#accessing-r2-in-worker)
- **Edge Caching** → [Architecture - Caching Strategy](ARCHITECTURE.md#caching-strategy)

### Security Hardening

- **File Validation** → [Architecture - Security Layers](ARCHITECTURE.md#security-layers)
- **ID Generation** → [Architecture - ID Generation Security](ARCHITECTURE.md#id-generation-security)
- **Input Sanitization** → [Developer Guide - Security](DEVELOPER_GUIDE.md#security-best-practices)
- **Rate Limiting** → [Deployment - Rate Limiting](DEPLOYMENT.md#rate-limiting)

### Scalability Planning

- **Horizontal Scaling** → [Architecture - Scalability](ARCHITECTURE.md#scalability)
- **Storage Scaling** → [Architecture - Storage Scaling](ARCHITECTURE.md#storage-scaling)
- **Cost Optimization** → [Deployment - Cost Estimation](DEPLOYMENT.md#cost-estimation)
- **Performance at Scale** → [Architecture - Performance](ARCHITECTURE.md#performance-considerations)

---

## Troubleshooting

### Common Issues and Solutions

#### Development Issues

| Issue | Solution | Reference |
|-------|----------|-----------|
| Module not found | `npm install` | [Developer Guide - Debugging](DEVELOPER_GUIDE.md#debugging) |
| KV binding error | Check `wrangler.toml` | [Configuration](CONFIGURATION.md#cloudflare-configuration) |
| R2 access denied | Verify credentials | [Configuration](CONFIGURATION.md#environment-variables) |
| Build fails | Clear cache, rebuild | [Developer Guide - Debugging](DEVELOPER_GUIDE.md#debugging) |
| CORS error | Check worker headers | [Developer Guide - Worker](DEVELOPER_GUIDE.md#worker-development) |

#### Deployment Issues

| Issue | Solution | Reference |
|-------|----------|-----------|
| Build fails in Pages | Check build command | [Deployment - Troubleshooting](DEPLOYMENT.md#troubleshooting) |
| Worker not found | Verify deployment | [Deployment - Deploy Worker](DEPLOYMENT.md#deploy-worker) |
| File upload fails | Check bindings | [Deployment - Troubleshooting](DEPLOYMENT.md#issue-kv-namespace-binding-not-found) |
| 413 Payload error | Increase limit | [Deployment - Troubleshooting](DEPLOYMENT.md#issue-413-payload-too-large) |

#### Production Issues

| Issue | Solution | Reference |
|-------|----------|-----------|
| High latency | Check edge routing | [Architecture - Performance](ARCHITECTURE.md#performance-considerations) |
| Storage costs | Monitor usage | [Deployment - Cost Estimation](DEPLOYMENT.md#cost-estimation) |
| Rate limit hit | Increase limits | [Deployment - Rate Limiting](DEPLOYMENT.md#rate-limiting) |
| File not found | Check expiration | [API Reference - Error Handling](API_REFERENCE.md#error-handling) |

### Debug Workflows

**Frontend Issues**:
1. Check browser console
2. Inspect network tab
3. Review component state
4. Check Next.js logs
→ [Developer Guide - Debugging](DEVELOPER_GUIDE.md#debugging)

**Worker Issues**:
1. Run `wrangler tail`
2. Check logs in dashboard
3. Test locally with `wrangler dev`
4. Verify bindings
→ [Developer Guide - Worker Debugging](DEVELOPER_GUIDE.md#worker-debugging)

**Deployment Issues**:
1. Check deployment logs
2. Verify environment variables
3. Test bindings
4. Review build output
→ [Deployment - Troubleshooting](DEPLOYMENT.md#troubleshooting)

---

## Documentation by Role

### End Users

1. [README - Quick Start](../README_COMPREHENSIVE.md#quick-start)
2. [README - Features](../README_COMPREHENSIVE.md#features)

### Developers

1. [Developer Guide - Getting Started](DEVELOPER_GUIDE.md#getting-started)
2. [Developer Guide - Development Workflow](DEVELOPER_GUIDE.md#development-workflow)
3. [Developer Guide - Code Style](DEVELOPER_GUIDE.md#code-style-guide)
4. [API Reference](API_REFERENCE.md)
5. [Architecture](ARCHITECTURE.md)

### DevOps/Deployers

1. [Deployment Guide](DEPLOYMENT.md)
2. [Configuration Guide](CONFIGURATION.md)
3. [Architecture - Deployment](ARCHITECTURE.md#deployment-architecture)
4. [Deployment - Monitoring](DEPLOYMENT.md#monitoring-and-maintenance)

### Security Engineers

1. [Architecture - Security](ARCHITECTURE.md#security-architecture)
2. [Developer Guide - Security](DEVELOPER_GUIDE.md#security-best-practices)
3. [Deployment - Security](DEPLOYMENT.md#step-2-configure-security-headers)

### System Architects

1. [Architecture](ARCHITECTURE.md)
2. [Architecture - Scalability](ARCHITECTURE.md#scalability)
3. [Architecture - Performance](ARCHITECTURE.md#performance-considerations)

---

## Documentation Maintenance

### Documentation Structure

```
docs/
├── INDEX.md                 # This file - navigation hub
├── API_REFERENCE.md         # API documentation
├── ARCHITECTURE.md          # Architecture details
├── CONFIGURATION.md         # Configuration guide
├── DEVELOPER_GUIDE.md       # Developer workflow
└── DEPLOYMENT.md            # Deployment instructions
```

### When to Update Documentation

- **Adding features** → Update relevant guides + API reference
- **Changing config** → Update configuration guide
- **Architecture changes** → Update architecture doc
- **Deployment process** → Update deployment guide
- **Bug fixes** → Update troubleshooting sections

### Documentation Standards

- Use Markdown format
- Include code examples
- Add table of contents
- Link between documents
- Keep examples up-to-date
- Include expected outputs

---

## External Resources

### Official Documentation

- [Next.js Docs](https://nextjs.org/docs)
- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
- [Cloudflare R2 Docs](https://developers.cloudflare.com/r2/)
- [Cloudflare KV Docs](https://developers.cloudflare.com/kv/)
- [Cloudflare Pages Docs](https://developers.cloudflare.com/pages/)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

### Community Resources

- [Cloudflare Community](https://community.cloudflare.com/)
- [Cloudflare Discord](https://discord.cloudflare.com/)
- [Next.js Discord](https://nextjs.org/discord)
- [GitHub Discussions](https://github.com)

### Related Projects

- [@cloudflare/next-on-pages](https://github.com/cloudflare/next-on-pages)
- [Wrangler CLI](https://github.com/cloudflare/workers-sdk)
- [qrcode.react](https://github.com/zpao/qrcode.react)

---

## Quick Reference

### Common Commands

```bash
# Development
npm run dev              # Start Next.js dev server
cd workers && npx wrangler dev  # Start Worker dev server

# Build
npm run build            # Build for production

# Deploy
npm run pages:deploy     # Deploy Pages
cd workers && npx wrangler deploy  # Deploy Worker

# Debug
wrangler tail           # View Worker logs
wrangler pages deployment tail  # View Pages logs
```

### Environment Variables

```bash
# Required
R2_ACCOUNT_ID=...
R2_ACCESS_KEY_ID=...
R2_SECRET_ACCESS_KEY=...
R2_BUCKET_NAME=flash-share-data-storage

# Optional
NEXT_PUBLIC_WORKER_URL=https://your-worker.workers.dev
```

### File Locations

- Config: `next.config.js`, `wrangler.toml`, `tsconfig.json`
- Env vars: `.dev.vars`, `.env.local`
- Frontend: `app/` directory
- Worker: `workers/upload-worker.js`
- Lib: `lib/` directory
- Docs: `docs/` directory

---

## Getting Help

1. **Search documentation** - Use table of contents above
2. **Check troubleshooting** - See [Troubleshooting](#troubleshooting)
3. **Review examples** - Code examples in each guide
4. **Ask community** - Cloudflare Community, Discord
5. **Open issue** - GitHub issues for bugs/features

---

**Last Updated**: 2026-01-06
**Documentation Version**: 1.0.0

---

**Navigation**: [↑ Top](#flash-share---documentation-index) | [README](../README_COMPREHENSIVE.md)
