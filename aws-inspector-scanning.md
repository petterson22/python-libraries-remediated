# AWS Inspector Scanning Integration with Chainguard

This document provides a comprehensive guide for integrating AWS Inspector vulnerability scanning with container images using Chainguard. It covers AWS CLI configuration, SBOM generation, vulnerability scanning, and result analysis.

## Prerequisites

- Docker installed and running
- AWS CLI installed (version 2.x recommended for SSO support)
- Access to your organization's AWS SSO portal
- Access to AWS Inspector service
- Chainguard docker-cli image or similar container runtime

## Step 1. Configure the AWS CLI 

### Configure SSO Authentication

Run the AWS CLI SSO configuration wizard:

```bash
aws configure sso
```

When prompted, provide your organization's SSO details:
- **SSO session name**: Choose a memorable name (e.g., `my-aws-session`)
- **SSO start URL**: Your organization's AWS SSO portal URL (e.g., `https://your-org.awsapps.com/start`)
- **SSO region**: The AWS region for your SSO (e.g., `us-west-2`, `us-east-1`)
- **SSO registration scopes**: Use `sso:account:access` (default)

The CLI will open your browser for authentication. After logging in:
- Select your AWS account
- Select your IAM role (e.g., `Engineering-Admin`)
- Optionally configure default region and output format
- Note the profile name (usually `{RoleName}-{AccountID}`)

### Verify Configuration

Test that your AWS credentials are working:

```bash
aws sts get-caller-identity --profile YOUR-PROFILE-NAME
```

**Expected output**: JSON with your UserId, Account, and ARN.

### Session Management

SSO sessions expire periodically. If authentication fails, re-login with:

```bash
aws sso login --profile YOUR-PROFILE-NAME
```

**Tip**: Set a default profile to avoid specifying `--profile` on every command:
```bash
export AWS_PROFILE=YOUR-PROFILE-NAME
```

## Step 2: Install AWS Inspector SBOM Generator

Download and extract the inspector-sbomgen tool:

```bash
# Download for ARM64 (use amd64 URL for x86_64 systems)
curl -O https://amazon-inspector-sbomgen.s3.amazonaws.com/latest/linux/arm64/inspector-sbomgen.zip

# Extract
unzip inspector-sbomgen.zip

# Make executable
chmod +x inspector-sbomgen-1.8.3/linux/arm64/inspector-sbomgen
```

**Note**: The tool runs inside a Linux container, so this works on any host OS with Docker (macOS, Linux, Windows with WSL2).

## Step 3: Generate SBOM for Container Image

```bash
docker run --rm \
  --entrypoint /workspace/inspector-sbomgen-1.8.3/linux/arm64/inspector-sbomgen \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$(pwd):/workspace" \
  -w /workspace \
  cgr.dev/chainguard-private/docker-cli:latest-dev \
  container --image python-remediated:patched \
  -o sbom-output.json
```

**Why**: Generates a Software Bill of Materials (SBOM) in CycloneDX format from your local container image. The SBOM catalogs all software components, packages, and dependencies in the image, which is required for vulnerability scanning.

**Key Parameters**:
- `--image`: Specifies the local Docker image to analyze
- `-o sbom-output.json`: Saves the SBOM to a file for subsequent scanning

**Expected Output**: SBOM file containing all detected components (154 components in this example).

## Step 4: Scan SBOM for Vulnerabilities (Method 1 - AWS CLI)

```bash
aws inspector-scan scan-sbom \
  --sbom file://sbom-output.json \
  --profile YOUR-PROFILE-NAME \
  --region us-west-2
```

**Why**: Sends the generated SBOM to AWS Inspector for vulnerability analysis. Inspector compares the components in your SBOM against its vulnerability database and returns detailed vulnerability information.

**Key Parameters**:
- `--sbom file://sbom-output.json`: Path to the SBOM file (note the `file://` prefix)
- `--profile`: Your AWS SSO profile name
- `--region`: AWS region where Inspector service is available (us-west-2, us-east-1, etc.)

**Output**: JSON response with vulnerability details including:
- Severity levels (critical, high, medium, low)
- CVE identifiers
- Affected packages and versions
- Fix recommendations
- CVSS scores

## Step 5: Save Scan Results to File

```bash
aws inspector-scan scan-sbom \
  --sbom file://sbom-output.json \
  --profile YOUR-PROFILE-NAME \
  --region us-west-2 > sbom-scan-results.json
```

**Why**: Saves the complete vulnerability scan results to a file for later analysis, reporting, or integration with other tools. This is useful for tracking vulnerabilities over time or generating compliance reports.

## Alternative: Combined SBOM Generation and Scanning (Method 2)

```bash
docker run --rm \
  --entrypoint /workspace/inspector-sbomgen-1.8.3/linux/arm64/inspector-sbomgen \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$(pwd):/workspace" \
  -v ~/.aws:/root/.aws \
  -w /workspace \
  cgr.dev/chainguard-private/docker-cli:latest-dev \
  container --image python-remediated:patched \
  --scan-sbom \
  --aws-region us-west-2 \
  --aws-profile YOUR-PROFILE-NAME \
  -o sbom-with-scan-results.json
```

**Why**: Combines SBOM generation and vulnerability scanning in a single command. This is more convenient but requires mounting AWS credentials into the container.

**Key Differences from Method 1**:
- Adds `-v ~/.aws:/root/.aws` to mount AWS credentials
- Uses `--scan-sbom` flag to enable scanning
- Requires `--aws-region` and `--aws-profile` parameters
- Produces a single output file with both SBOM and vulnerability data

## Analyzing Scan Results

### Readable Vulnerability Table

Display all vulnerabilities in a clean table format:

```bash
cat sbom-scan-results.json | jq -r '
["NAME", "INSTALLED", "FIXED IN", "VULNERABILITY", "SEVERITY", "EPSS"],
["----", "---------", "--------", "-------------", "--------", "----"],
(.sbom.vulnerabilities[] | [
  (.affects[0].installed_version | split("@")[0] | split("/")[-1]),
  (.affects[0].installed_version | split("@")[1] | split("?")[0]),
  .affects[0].fixed_version,
  .id,
  .severity,
  (if .properties.epss then (.properties.epss * 100 | tostring | .[0:4]) + "%" else "N/A" end)
]) | @tsv' | column -t
```

**Output Example**:
```
NAME        INSTALLED      FIXED IN  VULNERABILITY     SEVERITY  EPSS
----        ---------      --------  -------------     --------  ----
aiohttp     3.9.1+cgr.2    3.9.4     CVE-2024-30251    high      0.2%
aiohttp     3.9.1+cgr.2    3.10.11   CVE-2024-52304    high      0.2%
py3-pip     25.2-r1        25.2-r2   CVE-2025-8869     medium    N/A
```

### View Vulnerability Summary

```bash
cat sbom-scan-results.json | jq '.sbom.vulnerabilities | group_by(.severity) | map({severity: .[0].severity, count: length})'
```

**Why**: Provides a quick summary of vulnerabilities grouped by severity level.

## Integration with CI/CD

### Exit Code Based on Severity

```bash
#!/bin/bash
SCAN_OUTPUT=$(aws inspector-scan scan-sbom \
  --sbom file://sbom-output.json \
  --profile YOUR-PROFILE-NAME \
  --region us-west-2)

HIGH_COUNT=$(echo "$SCAN_OUTPUT" | jq '.sbom.vulnerabilities | map(select(.severity == "high")) | length')
CRITICAL_COUNT=$(echo "$SCAN_OUTPUT" | jq '.sbom.vulnerabilities | map(select(.severity == "critical")) | length')

if [ "$CRITICAL_COUNT" -gt 0 ] || [ "$HIGH_COUNT" -gt 0 ]; then
  echo "Found $CRITICAL_COUNT critical and $HIGH_COUNT high severity vulnerabilities"
  exit 1
fi
```

**Why**: Fails CI/CD pipeline if critical or high severity vulnerabilities are detected, enforcing security policies before deployment.

## Notes

- **Supported regions**: AWS Inspector scanning is available in specific regions (us-east-1, us-west-2, eu-central-1, etc.)
- **SSO session expiration**: If you get authentication errors, run `aws sso login --profile YOUR-PROFILE-NAME`
- **SBOM format**: Inspector supports CycloneDX and SPDX formats
- **Rate limits**: AWS Inspector has rate limits; check AWS documentation for current limits
- **Chainguard images**: Using Chainguard's minimal images reduces attack surface and typically results in fewer vulnerabilities
