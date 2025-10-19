# ImpossibleCloud S3 Index for Cloudflare Workers

A lightweight, serverless web interface to browse, preview, and download files from ImpossibleCloud Storage, powered by Cloudflare Workers.

## ✨ Features

- 📁 **Browse folders and files** with a clean, intuitive interface
- ⬇️ **Download files** with optimized streaming
- 👁️ **Preview** images, videos, PDFs, audio files, and text documents
- 🎬 **Enhanced MKV support** with browser-specific codec detection
- 🔐 **Optional password protection** using HTTP Basic Auth
- 🎨 **Dark/Light theme** support
- 📱 **Responsive design** - works on desktop and mobile
- 🚀 **Fast and efficient** - deployed on Cloudflare's global edge network
- 🔒 **AWS Signature V4** authentication for secure API requests
- 💰 **Zero egress fees** - unlimited data transfer out
- 🇪🇺 **European data centers** - GDPR compliant storage

## 📋 Prerequisites

- ImpossibleCloud account ([Sign up here](https://console.impossiblecloud.com))
- Cloudflare account with Workers enabled
- Basic knowledge of Cloudflare Workers deployment

## 🚀 Setup Instructions

### 1. Create ImpossibleCloud Account & Bucket

1. Sign up at [https://console.impossiblecloud.com](https://console.impossiblecloud.com)
2. Log in to ImpossibleCloud console
3. Navigate to **Buckets** → **Create Bucket**
4. Choose a **unique bucket name** (e.g., `my-storage-bucket`)
5. Select your preferred **region** (see supported regions below)
6. Click **Create Bucket**

### 2. Create Access Keys

1. In ImpossibleCloud console, go to **Access Keys** or **IAM**
2. Click **Create Access Key**
3. Select **S3 API Access**
4. Give it a descriptive name
5. Click **Create**
6. **Important**: Copy and save both:
   - Access Key ID
   - Secret Access Key
   
   ⚠️ The secret key is only shown once!

### 3. Deploy to Cloudflare Workers

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Go to **Workers & Pages** → **Create Application**
3. Click **Create Worker**
4. Give your worker a name (e.g., `impossible-index`)
5. Click **Deploy**
6. Click **Edit Code**
7. **Copy the complete code** from `impossible_index.js` (provided above)
8. **Paste** it into the worker editor, replacing all existing code
9. Click **Save and Deploy**

### 4. Configure Environment Variables

1. In your Worker dashboard, go to **Settings** → **Variables**
2. Under **Environment Variables**, add the following:

| Variable Name | Value | Example |
|---------------|-------|---------|
| `IMPOSSIBLE_ACCESS_KEY_ID` | Your ImpossibleCloud Access Key ID | `EEF92A` |
| `IMPOSSIBLE_SECRET_ACCESS_KEY` | Your ImpossibleCloud Secret Access Key | `ad85c6983...` |
| `IMPOSSIBLE_BUCKET_NAME` | Your bucket name | `my-storage-bucket` |
| `IMPOSSIBLE_REGION` | Your bucket region | `eu-central-2` |

3. Click **Save** for each variable
4. **Encrypt** the secret variables (click 🔒 Encrypt button - highly recommended)

### 5. Test Your Deployment

1. Click on your worker's URL (e.g., `https://impossible-index.yourname.workers.dev`)
2. You should see your bucket contents listed
3. Try clicking on folders and downloading files
4. Test video preview with the enhanced MKV player

## 🌍 Supported Regions

ImpossibleCloud operates exclusively in **European data centers** for GDPR compliance:

| Region Code | Location | Description |
|-------------|----------|-------------|
| `eu-central-2` | Frankfurt, Germany | Primary EU region (recommended) |
| `eu-west-1` | Amsterdam, Netherlands | Western Europe |
| `eu-west-2` | London, United Kingdom | UK region |
| `eu-east-1` | Poland | Eastern Europe |
| `eu-north-1` | Copenhagen, Denmark | Nordic region |

**Note**: All regions offer the same zero-egress pricing and GDPR compliance.

## ⚙️ Configuration Options

Edit the `CONFIG` object in the code to customize:

```javascript
const CONFIG = {
  siteName: "ImpossibleCloud S3 Index",  // Your site name
  siteIcon: "☁️",                         // Emoji or icon
  theme: "dark",                          // "dark" or "light"
  defaultPath: "",                        // Default folder path
  passwordProtected: false,               // Enable password protection
  password: "",                           // Set password if enabled
  experimentalMkvSupport: true,           // Enhanced MKV playback
};
```

## 🎬 Video Playback Features

The worker includes **enhanced MKV support** with:

- **Browser detection** - Optimizes playback for Firefox, Chrome, and Safari
- **Codec compatibility info** - Shows which codecs are supported
- **Multiple source fallbacks** - Tries different MIME types for better compatibility
- **Keyboard shortcuts** - Spacebar (play/pause), Arrow keys (seek/volume), F (fullscreen), M (mute)
- **Detailed error handling** - Helpful messages when codecs aren't supported

### Supported Video Formats
- ✅ **MP4** - Universal support (H.264 + AAC)
- ✅ **WebM** - Wide support (VP8/VP9 + Opus/Vorbis)
- ⚠️ **MKV** - Partial support (depends on codecs and browser)
  - Firefox 2025+: Best MKV support (VP8, VP9, AV1, H.264)
  - Chrome: Limited to WebM-compatible codecs in MKV container
  - Safari: Very limited MKV support

## 🔒 Optional: Enable Password Protection

1. In the worker code, locate the `CONFIG` object
2. Set `passwordProtected: true`
3. Set `password: "your-secure-password"`
4. Save and deploy

Users will need to enter the password using HTTP Basic Authentication.

## 📖 Usage

- **Browse folders**: Click on folder names to navigate
- **Download files**: Click the "Download" button next to any file
- **Preview files**: Click "Preview" for supported file types
- **Video playback**: Click Preview on video files for full-featured player with controls
- **Breadcrumb navigation**: Use the breadcrumb trail at the top to navigate back

## 🐛 Troubleshooting

### Error: "SignatureDoesNotMatch"
- Verify your Access Key ID and Secret Access Key are correct
- Ensure the region matches your bucket's region (check bucket properties)
- Check that all environment variables are properly set in Cloudflare

### Error: "Missing required header"
- Make sure you're using the latest version of the code
- Verify the `x-amz-content-sha256` header is included in requests

### Error: "Syntax errors in policy"
- ImpossibleCloud uses **presigned URLs** for public sharing, not bucket policies
- Use the Python upload script provided to generate 7-day presigned URLs
- Bucket policies may not be available through the console interface

### Downloads are slow
- This is expected as files stream through Cloudflare Workers
- The code includes caching headers for optimal performance
- Consider using Cloudflare's CDN features for frequently accessed files

### Files not showing
- Check bucket permissions in ImpossibleCloud console
- Verify your access keys have `s3:ListBucket` and `s3:GetObject` permissions
- Ensure the bucket name and region are spelled correctly
- Confirm the bucket exists in the specified region

### MKV videos won't play
- Check the codec info displayed in the video player
- Try using Firefox 2025+ for best MKV compatibility
- If codecs aren't supported, use the Download button
- Some MKV files with AC3/DTS audio won't play in browsers

## 💡 Tips

- Keep your Secret Access Key **secure** - never commit it to public repositories
- Use Cloudflare's **Secrets** feature (🔒 Encrypt button) for sensitive environment variables
- Consider setting up **custom domains** for a professional appearance
- Enable **caching rules** in Cloudflare for faster repeat visits
- ImpossibleCloud has **zero egress fees** - perfect for high-bandwidth file sharing
- All data is stored in **European data centers** for GDPR compliance

## 💰 Cost Comparison

ImpossibleCloud advantages:
- **Zero egress fees** - Unlimited downloads at no extra cost
- **No API request charges** - List and retrieve operations are free
- **Predictable pricing** - Pay only for storage
- **EU-based** - GDPR compliant by default

## 🤝 Contributing

Contributions are welcome! Feel free to submit issues or pull requests.

## 📄 License

MIT License - feel free to use this project for personal or commercial purposes.

## 🙏 Credits

- Built for [ImpossibleCloud Storage](https://impossiblecloud.com)
- Powered by [Cloudflare Workers](https://workers.cloudflare.com)
- Inspired by Google Drive Index and S3 browser projects

## 🔗 Related Resources

- [ImpossibleCloud Documentation](https://docs.impossiblecloud.com)
- [Cloudflare Workers Docs](https://developers.cloudflare.com/workers)
- [AWS S3 API Compatibility](https://docs.aws.amazon.com/AmazonS3/latest/API/)

***

**Made with ☁️ in Europe** -  Zero Egress Fees -  GDPR Compliant

[1](https://github.com/violetgo/s3workers)
[2](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/)
[3](https://subaud.io/blog/deploying-aws-applications-with-cloudflare/)
[4](https://github.com/keyute/cloudflare-worker-s3)
[5](https://dev.to/sanya_lazy/how-to-use-cloud-flare-r2-storage-with-workers-api-s3-compatibility-44lf)
[6](https://mitya.uk/articles/uploading-cloudflare-r2-s3-buckets)
[7](https://docs.uniform.dev/sitecore/deploy/how-tos/how-to-deploy-to-cloudflare-workers-development/)
[8](https://developers.cloudflare.com/rules/cloud-connector/providers/)
