# Flash Share - Temporary File Sharing

A modern, serverless temporary file sharing application built on Cloudflare's edge infrastructure. Share files securely with auto-expiring links, no authentication required.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Next.js](https://img.shields.io/badge/Next.js-15-black)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers-orange)

## Features

- **Instant Sharing** - Upload files and get shareable links immediately
- **Auto-Expiration** - Files automatically delete after chosen duration (1h to 1 week)
- **No Authentication** - Start sharing without signing up
- **Secure** - Unique random IDs, automatic cleanup, file validation
- **Global Performance** - Deployed on Cloudflare's edge network (300+ locations)
- **File Previews** - View images, videos, and PDFs directly in browser
- **QR Codes** - Generate QR codes for easy mobile sharing
- **Progress Tracking** - Real-time upload progress with speed monitoring
- **Large Files** - Support for files up to 1GB
- **Cyberpunk UI** - Modern, responsive interface with neon glow effects

## Quick Start

### For Users

1. Visit the application (deployed URL)
2. Drag and drop a file or click to select
3. Choose expiration time (1 hour to 1 week)
4. Click "Generate Share Link"
5. Copy the link or scan the QR code
6. Share with anyone

### For Developers

```bash
# Clone repository
git clone <repository-url>
cd temp-media-share

# Install dependencies
npm install

# Configure environment
cp .dev.vars.example .dev.vars
# Edit .dev.vars with your Cloudflare credentials

# Start development server
npm run dev
# Visit http://localhost:3000
```

See [DEVELOPER_GUIDE.md](docs/DEVELOPER_GUIDE.md) for detailed setup instructions.

## Technology Stack

### Frontend
- **Next.js 15** - React framework with App Router
- **React 19** - UI library
- **TypeScript 5** - Type safety
- **Tailwind CSS 3** - Utility-first styling
- **qrcode.react** - QR code generation

### Backend
- **Cloudflare Workers** - Serverless compute
- **Cloudflare R2** - S3-compatible object storage
- **Cloudflare KV** - Key-value metadata store
- **Cloudflare Pages** - Static site hosting

### Build Tools
- **@cloudflare/next-on-pages** - Next.js to Cloudflare adapter
- **Wrangler CLI** - Cloudflare deployment tool
- **PostCSS** - CSS processing

## Architecture

### High-Level Overview

```
User Browser
    ↓
Cloudflare Edge Network
    ↓
┌─────────────────────┬─────────────────────┐
│  Next.js Frontend   │  Cloudflare Worker  │
│  (Pages)            │  (Backend API)      │
└─────────────────────┴─────────────────────┘
    ↓                           ↓
┌─────────────────────┬─────────────────────┐
│  R2 Storage         │  KV Metadata        │
│  (Files)            │  (Auto-expire)      │
└─────────────────────┴─────────────────────┘
```

### Key Components

- **Upload Flow**: Client → Pages → Worker → R2 + KV
- **Download Flow**: Client → Pages → Worker → KV (metadata check) → R2 (file stream)
- **Expiration**: Automatic deletion via KV TTL

See [ARCHITECTURE.md](docs/ARCHITECTURE.md) for detailed architecture documentation.

## Documentation

This project includes comprehensive documentation:

### Core Documentation

- **[README_COMPREHENSIVE.md](README_COMPREHENSIVE.md)** - This file, project overview
- **[API_REFERENCE.md](docs/API_REFERENCE.md)** - Complete API documentation
- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** - System architecture and design
- **[CONFIGURATION.md](docs/CONFIGURATION.md)** - Configuration guide
- **[DEVELOPER_GUIDE.md](docs/DEVELOPER_GUIDE.md)** - Developer setup and workflow
- **[DEPLOYMENT.md](docs/DEPLOYMENT.md)** - Production deployment guide

### Getting Started Guides

- **Quick Start** - See [DEVELOPER_GUIDE.md § Getting Started](docs/DEVELOPER_GUIDE.md#getting-started)
- **Deployment** - See [DEPLOYMENT.md](docs/DEPLOYMENT.md)
- **Configuration** - See [CONFIGURATION.md](docs/CONFIGURATION.md)

### Reference

- **API Endpoints** - See [API_REFERENCE.md](docs/API_REFERENCE.md)
- **Environment Variables** - See [CONFIGURATION.md § Environment Variables](docs/CONFIGURATION.md#environment-variables)
- **Worker Configuration** - See [CONFIGURATION.md § Worker Configuration](docs/CONFIGURATION.md#worker-configuration)

## Project Structure

```
temp-media-share/
├── app/                          # Next.js application
│   ├── api/                      # API routes
│   │   ├── upload/route.ts       # Upload endpoint
│   │   └── file/[id]/route.ts    # Download endpoint
│   ├── share/                    # Share page
│   │   ├── page.tsx              # Server component
│   │   └── ShareClient.tsx       # Client component
│   ├── globals.css               # Global styles (cyberpunk theme)
│   ├── layout.tsx                # Root layout
│   └── page.tsx                  # Home page (upload UI)
├── lib/                          # Utility libraries
│   ├── file-validation.ts        # Security validation
│   ├── r2-storage.ts             # R2 with S3 API
│   ├── r2-storage-kv.ts          # R2 + KV hybrid
│   └── r2-storage-direct.ts      # R2 native bindings
├── workers/                      # Cloudflare Workers
│   ├── upload-worker.js          # Main worker
│   └── wrangler.toml             # Worker config
├── docs/                         # Documentation
│   ├── API_REFERENCE.md
│   ├── ARCHITECTURE.md
│   ├── CONFIGURATION.md
│   ├── DEVELOPER_GUIDE.md
│   └── DEPLOYMENT.md
├── next.config.js                # Next.js configuration
├── tailwind.config.ts            # Tailwind CSS config
├── tsconfig.json                 # TypeScript config
├── wrangler.toml                 # Cloudflare config
└── package.json                  # Dependencies
```

## API Overview

### Upload File

```http
POST /api/upload
Content-Type: multipart/form-data

file: <File>
expiresIn: <number (hours)>
```

**Response**:
```json
{
  "id": "aBc123XyZ9",
  "expiresAt": 1704153600000,
  "storageType": "cloudflare-r2"
}
```

### Download File

```http
GET /api/file/:id
```

**Response**: File stream with appropriate headers

See [API_REFERENCE.md](docs/API_REFERENCE.md) for complete API documentation.

## Configuration

### Environment Variables

Create `.dev.vars` file:

```bash
R2_ACCOUNT_ID=your_account_id
R2_ACCESS_KEY_ID=your_access_key_id
R2_SECRET_ACCESS_KEY=your_secret_access_key
R2_BUCKET_NAME=flash-share-data-storage
```

### File Upload Limits

**Default**: 1GB per file

**Change in `next.config.js`**:
```javascript
experimental: {
  serverActions: {
    bodySizeLimit: '2gb'  // Increase to 2GB
  }
}
```

### Allowed File Types

**Images**: jpg, jpeg, png, gif, webp, svg
**Videos**: mp4, webm, mov
**Documents**: pdf, txt
**Audio**: mp3, wav

**Blocked**: Executables (.exe, .bat, .sh, .ps1, etc.)

See [CONFIGURATION.md](docs/CONFIGURATION.md) for complete configuration guide.

## Security

### Built-in Security Features

- **File Validation** - Extension whitelist/blacklist, size limits
- **Filename Sanitization** - Prevents path traversal attacks
- **Unique Random IDs** - Cryptographically secure, non-guessable
- **Auto-Expiration** - Files automatically deleted via KV TTL
- **No File Listing** - Cannot enumerate uploaded files
- **CORS Headers** - Controlled cross-origin access
- **No-Cache Headers** - Prevents stale file serving

### Production Recommendations

- Enable Cloudflare WAF (Web Application Firewall)
- Configure rate limiting (10 req/min for uploads)
- Enable Bot Fight Mode
- Add virus scanning for uploaded files
- Configure CSP (Content Security Policy) headers
- Monitor logs for suspicious activity

See [ARCHITECTURE.md § Security Architecture](docs/ARCHITECTURE.md#security-architecture) for details.

## Deployment

### Prerequisites

- Cloudflare account (free tier sufficient)
- Node.js v20+
- Wrangler CLI installed
- GitHub account (for automated deployments)

### Quick Deploy

```bash
# 1. Install Wrangler
npm install -g wrangler

# 2. Login to Cloudflare
wrangler login

# 3. Create resources
wrangler r2 bucket create flash-share-data-storage
wrangler kv:namespace create "METADATA_KV"

# 4. Deploy Worker
cd workers
npx wrangler deploy

# 5. Deploy Pages
npm run build
wrangler pages deploy .vercel/output/static
```

### Deployment Options

- **GitHub + Cloudflare Pages** (Recommended) - Auto-deploy on push
- **Wrangler CLI** - Manual deployment
- **GitHub Actions** - CI/CD pipeline

See [DEPLOYMENT.md](docs/DEPLOYMENT.md) for complete deployment guide.

## Development

### Local Development

```bash
# Terminal 1: Start Next.js dev server
npm run dev

# Terminal 2: Start Worker dev server
cd workers
npx wrangler dev
```

### Development Workflow

1. Create feature branch: `git checkout -b feature/my-feature`
2. Make changes
3. Test locally
4. Commit: `git commit -m "feat: Add my feature"`
5. Push: `git push origin feature/my-feature`
6. Create pull request

### Coding Standards

- TypeScript for all new code
- Functional components with hooks
- Tailwind CSS for styling
- Conventional commits
- Clear, descriptive naming

See [DEVELOPER_GUIDE.md](docs/DEVELOPER_GUIDE.md) for complete developer guide.

## Common Tasks

### Adding a New File Type

1. Update `lib/file-validation.ts`:
   ```typescript
   export const ALLOWED_EXTENSIONS = [
     // ...existing
     'zip', 'rar'  // Add new types
   ];
   ```

2. Add preview support in `app/share/ShareClient.tsx` if needed

### Changing Upload Limit

1. Update `next.config.js`:
   ```javascript
   experimental: {
     serverActions: {
       bodySizeLimit: '2gb'
     }
   }
   ```

2. Update validation in `app/page.tsx` and `workers/upload-worker.js`

### Adding Expiration Options

Update `app/page.tsx`:
```tsx
<option value="336">2 semaines</option>
```

See [DEVELOPER_GUIDE.md § Common Tasks](docs/DEVELOPER_GUIDE.md#common-tasks) for more.

## Performance

### Metrics

- **Cold Start**: <5ms (Cloudflare Workers)
- **Warm Execution**: <1ms
- **Global Latency**: <50ms for 95% of users
- **Upload Streaming**: Direct to R2, no buffering
- **Download Streaming**: Direct from R2 to client

### Optimization Tips

- Use code splitting for large components
- Minimize KV reads (single read per request)
- Stream large files (don't buffer in memory)
- Leverage edge caching where appropriate

See [ARCHITECTURE.md § Performance Considerations](docs/ARCHITECTURE.md#performance-considerations).

## Scalability

### Automatic Scaling

- **Workers**: Auto-scale to millions of requests
- **R2**: Unlimited storage, no egress fees
- **KV**: Globally distributed, low-latency

### Limits

**Free Tier**:
- Workers: 100,000 requests/day
- R2: 10 GB storage
- KV: 100,000 reads/day, 1,000 writes/day

**Paid Tier**: Unlimited with pay-per-use pricing

See [DEPLOYMENT.md § Cost Estimation](docs/DEPLOYMENT.md#cost-estimation).

## Monitoring

### Available Metrics

- Request volume
- Error rates
- Bandwidth usage
- Storage usage
- Geographic distribution

### Monitoring Tools

```bash
# Real-time Worker logs
wrangler tail flash-share-upload-worker

# Pages deployment logs
wrangler pages deployment tail --project-name=flash-share
```

**Dashboard**: Cloudflare Dashboard → Workers/Pages → Analytics

See [DEPLOYMENT.md § Monitoring and Maintenance](docs/DEPLOYMENT.md#monitoring-and-maintenance).

## Troubleshooting

### Common Issues

**Upload fails**: Check file size, type, and network connection
**Download 404**: File expired or invalid ID
**CORS error**: Verify worker CORS headers
**Build error**: Clear cache, reinstall dependencies

### Debug Commands

```bash
# View Worker logs
wrangler tail flash-share-upload-worker

# Test Worker locally
cd workers && npx wrangler dev

# Rebuild Pages
npm run build
```

See [DEPLOYMENT.md § Troubleshooting](docs/DEPLOYMENT.md#troubleshooting) for detailed solutions.

## Contributing

Contributions welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add/update documentation
5. Test thoroughly
6. Submit a pull request

See [DEVELOPER_GUIDE.md § Contributing](docs/DEVELOPER_GUIDE.md#contributing).

## Roadmap

### Planned Features

- [ ] Cloudflare D1 for metadata (instead of KV)
- [ ] Rate limiting with Durable Objects
- [ ] Optional password protection
- [ ] File compression (automatic for large files)
- [ ] Multiple file upload
- [ ] User accounts (optional)
- [ ] Upload history
- [ ] File size analytics
- [ ] Content moderation hooks
- [ ] Virus scanning integration
- [ ] Custom expiration times
- [ ] Download analytics

### Completed Features

- [x] File upload with progress tracking
- [x] Auto-expiring links
- [x] QR code generation
- [x] File previews (image, video, PDF)
- [x] Cloudflare R2 storage
- [x] Cloudflare KV metadata
- [x] Worker-based backend
- [x] Responsive cyberpunk UI
- [x] Comprehensive documentation

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Support

### Documentation

- [Cloudflare Pages](https://developers.cloudflare.com/pages/)
- [Cloudflare Workers](https://developers.cloudflare.com/workers/)
- [Cloudflare R2](https://developers.cloudflare.com/r2/)
- [Cloudflare KV](https://developers.cloudflare.com/kv/)
- [Next.js](https://nextjs.org/docs)

### Community

- [Cloudflare Community](https://community.cloudflare.com/)
- [Cloudflare Discord](https://discord.cloudflare.com/)
- [GitHub Issues](https://github.com/your-repo/issues)

### Getting Help

1. Check documentation in `docs/` directory
2. Search existing GitHub issues
3. Ask in Cloudflare Community
4. Create a new issue with:
   - Clear description
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment details

## Acknowledgments

Built with:
- [Next.js](https://nextjs.org/) by Vercel
- [Cloudflare Workers](https://workers.cloudflare.com/) by Cloudflare
- [Tailwind CSS](https://tailwindcss.com/) by Tailwind Labs
- [qrcode.react](https://github.com/zpao/qrcode.react) by Paul O'Shannessy

## Project Status

**Version**: 1.0.0
**Status**: Production Ready
**Last Updated**: 2026-01-06

---

## Quick Links

- [API Reference](docs/API_REFERENCE.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Configuration](docs/CONFIGURATION.md)
- [Developer Guide](docs/DEVELOPER_GUIDE.md)
- [Deployment Guide](docs/DEPLOYMENT.md)
- [GitHub Repository](#)
- [Live Demo](#)

---

**Made with ❤️ using Cloudflare's edge infrastructure**
