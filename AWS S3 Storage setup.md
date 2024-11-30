## Sign in to AWS Management Console
   - Make sure you have an AWS account with appropriate permissions
   - You can use an existing S3 bucket (skip to step 3) or create a new one
[Screenshot needed: AWS Console login page]

## Create an S3 bucket
   - Navigate to S3 in the AWS Console
   - Click "Create bucket"
   - Choose a unique bucket name (must be globally unique across all AWS)
   - Select your preferred region
   - Keep default settings for "Block Public Access"
   - One S3 bucket can host multiple Obsidian vaults - each in its own directory
[Screenshot needed: S3 bucket creation page]

## Configure CORS for your S3 bucket
   - Select your bucket and go to the "Permissions" tab
   - Scroll down to the "Cross-origin resource sharing (CORS)" section
   - Click "Edit" and add the following CORS configuration:
```json
[
    {
        "AllowedHeaders": ["*"],
        "AllowedMethods": ["GET", "PUT", "DELETE"],
        "AllowedOrigins": ["*"],
        "ExposeHeaders": ["ETag"],
        "MaxAgeSeconds": 86400
    }
]
```
[Screenshot needed: CORS configuration page]

## Create IAM credentials for CloudSync
   - Go to IAM in the AWS Console
   - Create a new IAM user or use an existing one
   - Add the following IAM policy to the user (replace `your-bucket-name` with your actual bucket name):
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:DeleteObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::your-bucket-name/*",
                "arn:aws:s3:::your-bucket-name"
            ]
        }
    ]
}
```
[Screenshot needed: IAM policy configuration]

## Get your AWS credentials
   - After creating the IAM user, save the following credentials:
     - Access Key ID
     - Secret Access Key
     - Bucket name
     - Region
[Screenshot needed: AWS credentials page]

## Configure CloudSync settings
   - Enter your AWS credentials in the CloudSync settings
   - Test the connection
[Screenshot needed: CloudSync settings page with AWS configuration]

If setup is correct, you should see the message: **AWS connection test successful**

Note: Make sure to never share your AWS credentials and store them securely. It's recommended to use an IAM user with minimal required permissions rather than root credentials.
