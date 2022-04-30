## Bootstrap project

In order to initialize a new project, it's necessary to perform following steps:

1. Fork or clone project
2. Update organization name in Pulumi stacks
3. Generate bootstrap resources
4. Set AWS backend
5. Change secrets provider
6. Clean local backend file
7. Add secrets to GitHub Actions

### 1. Fork or clone project

```bash
git clone git@github.com:pedrodotmc/raki-aws
mv raki-aws yesten
cd yesten
```

### 2. Update organization name in Pulumi stacks

```bash
cd aws
sed -i 's|raki|yesten|g' Pulumi.yaml
sed -i 's|raki|yesten|g' Pulumi.production.yaml
sed -i 's|raki|yesten|g' Pulumi.development.yaml
sed -i 's|raki|yesten|g' package.json
```

### 3. Generate bootstrap resources

```bash
export AWS_PROFILE=<your-profile>
export PULUMI_BACKEND_URL="file://./"
pulumi up --stack production --target "urn:pulumi:production::raki::**::**pulumi**"
```

### 4. Set AWS backend

```bash
# Export data from local backend (default passphrase: raki)
pulumi stack export --stack production --show-secrets --file state-production.checkpoint.json

# Login to S3 backend
pulumi stack output --stack production --show-secrets
export PULUMI_BACKEND_URL=<pulumiCICDBackendBucket>

# Create production stack
pulumi stack init production

# Import resources
pulumi stack import --file state-production.checkpoint.json
```

### 5. Change secrets provider

```bash
# Get output values
pulumi stack output --stack production --show-secrets

# Change secrets provider
pulumi stack change-secrets-provider "awskms://<pulumiCICDSecretProviderKeyId>"
```

### 6. Clean local backend file

```bash
rm -rf .pulumi
```

### 7. Add secrets to GitHub Actions

```bash
# Get output values
pulumi stack output --stack production --show-secrets

# In GitHub:
AWS_ACCESS_KEY_ID=<pulumiCICDAccessKeyId>
AWS_SECRET_ACCESS_KEY=<pulumiCICDAccessKeySecret>
PULUMI_BACKEND_URL=<pulumiCICDBackendBucket>
```
