# Getting Started

This guide will help you get started with the Governance & Compliance Platform.

## Prerequisites

- Python 3.8+
- Go 1.19+
- Java 17+ (for Kotlin components)
- Docker (optional, for containerized deployment)

## Installation

### Option 1: Docker Compose (Recommended)

```bash
git clone https://github.com/your-org/governance-platform.git
cd governance-platform
docker-compose up -d
```

Option 2: Manual Installation

Install Python Components

```bash
cd python
pip install -r requirements.txt
```

Install Go Components

```bash
cd go
go build -o governance-engine .
```

Install Kotlin Components

```bash
cd kotlin
./gradlew build
```

Your First Policy

1. Create a policy file s3-encryption.yaml:

```yaml
apiVersion: governance/v1
kind: Policy
metadata:
  name: s3-encryption-required
  description: "Require encryption on all S3 buckets"
  severity: high
  
spec:
  targetResource: aws_s3_bucket
  rules:
    - name: require-encryption
      condition: $.properties.encryption != null
      message: "S3 bucket must have encryption enabled"
    
    - name: require-versioning
      condition: $.properties.versioning == true
      message: "S3 bucket must have versioning enabled"
      
  remediation:
    type: terraform
    template: |
      resource "aws_s3_bucket" "example" {
        bucket = var.bucket_name
        
        versioning {
          enabled = true
        }
        
        server_side_encryption_configuration {
          rule {
            apply_server_side_encryption_by_default {
              sse_algorithm = "AES256"
            }
          }
        }
      }
```

1. Register the policy:

```bash
governance-cli policy register s3-encryption.yaml
```


```

Evaluating Resources

1. Create a resource file my-bucket.json:

```json
{
  "type": "aws_s3_bucket",
  "id": "my-production-bucket",
  "properties": {
    "versioning": true,
    "encryption": "AES256",
    "public_access_block": true
  },
  "tags": {
    "environment": "production"
  }
}
```

1. Evaluate the resource:

```bash
governance-cli evaluate --resource my-bucket.json --context env=production
```

Next Steps

· Learn about policy structure
· Explore the API reference
· Check out example policies
· Join the community discussions
