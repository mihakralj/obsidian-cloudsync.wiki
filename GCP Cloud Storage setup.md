## Sign in to Google Cloud Console
- Make sure you have a Google Cloud account with billing enabled
- You can use an existing project or create a new one
[Screenshot needed: GCP Console login page]

## Create a Cloud Storage bucket
- Navigate to Cloud Storage in the Google Cloud Console
- Click "Create Bucket"
- Choose a unique bucket name (must be globally unique across all GCP)
- Select your preferred location type and region
- Choose default storage class (Standard is recommended)
- One bucket can host multiple Obsidian vaults - each in its own directory
[Screenshot needed: GCP bucket creation page]

## Configure CORS Settings
- Select your bucket in Cloud Storage
- Go to the "Permissions" tab
- Click on "CORS configuration"
- Add the following CORS configuration:
```json
[
    {
        "origin": ["*"],
        "method": ["GET", "PUT", "DELETE"],
        "responseHeader": ["Content-Type", "x-goog-meta-*"],
        "maxAgeSeconds": 86400
    }
]
```
[Screenshot needed: CORS configuration page]

## Create Service Account Credentials
- Go to "IAM & Admin" > "Service Accounts"
- Click "Create Service Account"
- Give it a descriptive name (e.g., "obsidian-cloudsync")
- Assign the following roles:
    - Storage Object Viewer
    - Storage Object Creator
    - Storage Object Admin
- Create a new key in JSON format and download it
- Keep this JSON file secure - it contains your credentials
[Screenshot needed: Service account creation page]

## Get your GCP Credentials
Open the downloaded JSON file. From its content you'll need:
- Project ID
- Client Email
- Private Key
- Bucket name
[Screenshot needed: Service account key page]

## Configure CloudSync Settings
- Enter your GCP credentials in CloudSync settings
- Test the connection
[Screenshot needed: CloudSync settings page with GCP configuration]

If setup is correct, you should see the message: **GCP connection test successful**

Note: Make sure to never share your service account key and store it securely. It's recommended to use a dedicated service account with minimal required permissions rather than project owner credentials.
