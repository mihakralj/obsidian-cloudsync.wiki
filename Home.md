# CloudSync Plugin for Obsidian

CloudSync enables seamless synchronization of local Obsidian vault with  cloud storage (Azure blob containers, AWS S3 buckets, GCP storage buckets). This documentation covers setup, usage, and frequently asked questions.

## Table of Contents
- [Cloud Provider Setup](#cloud-provider-setup)
- [Installation](#installation)
- [How Synchronization Works](#how-synchronization-works)
- [Configuration](#configuration)
- [Security](#security)
- [Troubleshooting & FAQ](#troubleshooting--faq)

## Cloud Provider Setup

[[Azure Blob Storage setup]]


### Amazon S3
1. Sign in to AWS Management Console
2. Navigate to IAM service
3. Create a new IAM user with programmatic access
4. Attach the following policy (minimal required permissions):
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:ListBucket",
                "s3:DeleteObject"
            ],
            "Resource": [
                "arn:aws:s3:::your-bucket-name/*",
                "arn:aws:s3:::your-bucket-name"
            ]
        }
    ]
}
```
5. Save the Access Key ID and Secret Access Key
6. Create an S3 bucket for your vault

### Google Cloud Storage
1. Create a new project or select an existing one
2. Navigate to IAM & Admin > Service Accounts
3. Create a new service account
4. Grant "Storage Object Viewer" and "Storage Object Creator" roles
5. Create and download a JSON key file
6. Create a storage bucket for your vault

## How Synchronization Works

### Sync Process
1. **Initial Sync**
   - Plugin scans your vault for files and their metadata
   - Creates a manifest file containing file hashes and timestamps
   - Uploads files to cloud storage
   - Stores sync state locally

2. **Incremental Sync**
   - Detects changed files by comparing timestamps and hashes
   - Only uploads modified files
   - Downloads changes from cloud if newer versions exist
   - Resolves conflicts based on timestamp or user preference

### Supported Scenarios
- ✅ Multiple devices syncing to same cloud storage
- ✅ Offline editing and later synchronization
- ✅ Conflict resolution with user choice
- ✅ Binary attachments (images, PDFs, etc.)
- ✅ Selective folder synchronization
- ✅ Large vault support with chunked uploads

### Limitations
- ❌ Real-time collaborative editing
- ❌ Version history (uses cloud provider's versioning if available)
- ❌ Partial file synchronization

## Configuration

### General Settings
- **Sync Interval**: Configure automatic sync frequency (default: 5 minutes)
- **Sync On Start**: Enable/disable sync when Obsidian opens
- **Sync On Save**: Enable/disable sync when files are saved
- **Conflict Resolution**:
  - Always ask
  - Keep newest
  - Keep local
  - Keep remote

### Advanced Options
- **Excluded Folders**: Specify folders to ignore during sync
- **Chunk Size**: Adjust upload chunk size for large files
- **Retry Attempts**: Number of retry attempts for failed operations
- **Debug Logging**: Enable detailed logging for troubleshooting

## Security

### Data Protection
- All data is encrypted in transit using TLS
- Files are stored using cloud provider's encryption at rest
- No data passes through third-party servers
- Credentials are stored encrypted in local config

### Best Practices
1. Use dedicated storage containers/buckets for Obsidian sync
2. Apply minimal required permissions to cloud credentials
3. Enable cloud provider audit logging
4. Regularly rotate access keys
5. Don't share credential files between devices

## Troubleshooting & FAQ

### Security Questions

**Q: Are my notes encrypted before upload?**
A: The plugin uses transport encryption (TLS) and relies on cloud provider encryption at rest. For additional security, consider using Obsidian's built-in encryption plugin.

**Q: Where are my credentials stored?**
A: Credentials are stored locally in encrypted format using system keychain when available.

**Q: Can the plugin developers access my data?**
A: No. The plugin connects directly to your cloud storage. No data passes through third-party servers.

### Common Issues

**Q: Sync seems stuck or slow**
A: Check:
1. Internet connection
2. File size limits
3. Cloud provider status
4. Logs for errors

**Q: Getting authentication errors**
A: Verify:
1. Credentials are correct
2. Permissions are properly set
3. Storage container/bucket exists
4. Cloud service status

**Q: Conflicts appear too often**
A: Consider:
1. Increasing sync frequency
2. Checking device time synchronization
3. Using automatic conflict resolution

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details on:
- Code style
- Pull request process
- Development setup
- Testing requirements

## Support

- [GitHub Issues](https://github.com/your-repo/issues)
- [Discord Community](https://discord.gg/your-server)
- [Reddit Community](https://reddit.com/r/your-subreddit)