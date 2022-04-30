
## Create folder

```bash
mkdir aws && cd ./aws
```

## Set Pulumi backend

```bash
export PULUMI_BACKEND_URL="file://./"
```

## Generate project

```bash
pulumi new aws-typescript \
  --name raki \
  --description "AWS Infrastructure for raki organization" \
  --generate-only \
  --force
```

## Generate production stack

```bash
pulumi stack init production
```

## Add configuration

```bash
cat <<EOF >>Pulumi.production.yaml
config:
  aws:defaultTags:
    tags:
      Environment: production
      Org: raki
  aws:region: us-east-1
  raki:organizationName: raki
EOF
```

## Install dependencies

```bash
yarn install
```
