# Cloudflare Dropbox CDN

A lightweight CDN solution that serves files from your Dropbox account through Cloudflare Workers. Perfect for hosting static assets, website content, or media files with global distribution.

## Overview

This project provides a Cloudflare Worker that:
- Serves files directly from your Dropbox account
- Handles static file serving with proper MIME types
- Automatically serves index.html for directory requests
- Provides CORS support for cross-origin access
- Supports optional API key authorization

## Setup Guide

### 1. Dropbox Configuration

1. Create a Dropbox app at [Dropbox Developer Console](https://www.dropbox.com/developers)
   - Choose "App folder" access
   - Enable files.content.read permission
   
2. Generate an access token
   - Go to your app's settings
   - Under "OAuth 2", generate an access token
   - Save this token securely - you'll need it for the worker

### 2. Worker Configuration

The worker needs a few configuration values to run:

1. **Required Settings:**
   - Dropbox access token (for file access)
   - Root folder prefix (e.g., `/publish` - where your files live in Dropbox)

2. **Optional Settings:**
   - API authorization key (if you want to restrict access)
   - Custom MIME types (if needed beyond the default set)

### 3. Deployment

1. **Using Wrangler (Recommended)**

   ```bash
   # Install Wrangler if you haven't
   npm install -g wrangler
   
   # Login to your Cloudflare account
   wrangler login
   
   # Set up your Dropbox access token securely
   wrangler secret put DROPBOX_ACCESS_TOKEN
   ```
2. **Through Cloudflare Dashboard**
   - Copy the worker code from `v0.1/cloudflare-worker.js`
   - Create a new Worker in your Cloudflare dashboard
   - Paste and deploy the code

## Usage Examples

### Basic File Access

```
GET https://<your-worker>/<path-to-file>
```

Examples:
- `https://<your-worker>/images/logo.png`
- `https://<your-worker>/docs/report.pdf`
- `https://<your-worker>/` (serves index.html if present)

### Response Headers

All responses include CORS headers:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: content-type
Access-Control-Allow-Methods: HEAD, GET, PUT, DELETE, POST, OPTIONS
```

## Advanced Features

### Directory Index Support
- Requests to directories (paths ending in `/`) automatically serve `index.html`
- Makes it easy to host static websites

### MIME Type Handling
- Built-in support for common file types
- Content-Type set automatically based on file extension
- Extensible MIME type mapping

### Security Options

1. **API Key Authentication**
   ```javascript
   config.api.authorization = "your-api-key"
   ```
   Then include in requests:
   ```
   Authorization: your-api-key
   ```

2. **Environment Variables**
   - Store sensitive values as Worker secrets
   - Access via environment variables at runtime
   - Better security than hardcoding values

## Troubleshooting

Common issues and solutions:

1. **400 - Unknown Request**
   - Check if the path matches your Dropbox structure
   - Verify the file exists in your Dropbox folder
   - Ensure proper URL encoding for special characters

2. **401 - Unauthorized**
   - Verify your Dropbox access token is valid
   - Check if token has proper permissions
   - Confirm API key if authorization is enabled

3. **MIME Type Issues**
   - Missing Content-Type header?
   - Add custom MIME types in the worker code
   - Check file extension mapping

## Development and Contributing

The worker code is generated and optimized. To modify functionality:

1. Make changes to `v0.1/cloudflare-worker.js`
2. Test locally using Wrangler
3. Deploy changes to Cloudflare

Consider adding:
- Custom error handling
- Additional security measures
- Caching optimizations
- New MIME types

## Support

Need help? Here are your options:

1. Open an issue in this repository
2. Check Cloudflare Workers documentation
3. Review Dropbox API documentation

## Security Notes

- Never commit access tokens or API keys
- Use Cloudflare Worker Secrets for sensitive data
- Consider implementing rate limiting
- Validate file paths to prevent directory traversal
- Monitor worker usage and set appropriate limits
