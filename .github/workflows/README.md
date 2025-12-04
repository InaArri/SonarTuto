# GitHub Actions Workflows for SonarQube

This directory contains GitHub Actions workflows for automated SonarQube code analysis.

## Available Workflows

### 1. `sonarqube-maven.yml` - Java/Maven Projects
Runs SonarQube analysis on Java projects using Maven.

**Triggers:**
- Push to `main` or `develop` branches
- Pull requests to `main` or `develop` branches

**Requirements:**
- Java 17
- Maven project with `pom.xml`

### 2. `sonarqube-nodejs.yml` - Node.js Projects
Runs SonarQube analysis on Node.js/JavaScript/TypeScript projects.

**Triggers:**
- Push to `main` or `develop` branches
- Pull requests to `main` or `develop` branches

**Requirements:**
- Node.js 18+
- `package.json` with test script

## Setup Instructions

### 1. Configure GitHub Secrets

Add the following secrets to your GitHub repository:

1. Go to **Settings** → **Secrets and variables** → **Actions**
2. Click **New repository secret**
3. Add these secrets:

| Secret Name | Value | Description |
|-------------|-------|-------------|
| `SONAR_TOKEN` | Your SonarQube token | Generate in SonarQube: My Account → Security → Generate Token |
| `SONAR_HOST_URL` | Your SonarQube URL | For ngrok: `https://your-ngrok-url.ngrok-free.dev`<br>For local: `http://your-server-ip:9000` |

### 2. Generate SonarQube Token

1. Login to SonarQube (http://localhost:9000 or your ngrok URL)
2. Go to **My Account** → **Security**
3. Generate a new token:
   - Name: `GitHub Actions`
   - Type: `User Token` or `Project Analysis Token`
   - Expiration: Choose based on your needs
4. Copy the token and add it to GitHub secrets as `SONAR_TOKEN`

### 3. Update sonar-project.properties

Edit `sonar-project.properties` in your project root:

```properties
sonar.projectKey=your_organization_your_project_name
sonar.projectName=Your Project Name
sonar.projectVersion=1.0
```

### 4. Choose the Right Workflow

**For Java/Maven projects:**
- Keep `sonarqube-maven.yml`
- Delete or disable `sonarqube-nodejs.yml`

**For Node.js projects:**
- Keep `sonarqube-nodejs.yml`
- Delete or disable `sonarqube-maven.yml`

**For monorepo with both:**
- Keep both workflows
- Adjust paths in each workflow to target specific directories

### 5. Customize Branch Triggers (Optional)

Edit the workflow file to change which branches trigger analysis:

```yaml
on:
  push:
    branches:
      - main        # Add or remove branches
      - develop
      - feature/*   # Use wildcards for patterns
```

## Using ngrok URL with GitHub Actions

Since ngrok URLs change on each restart (free tier), you have two options:

### Option 1: Update Secret When URL Changes
1. Get new ngrok URL from http://localhost:4040
2. Update `SONAR_HOST_URL` secret in GitHub

### Option 2: Use Static ngrok Domain (Paid)
1. Upgrade to ngrok paid plan for static domain
2. Set `SONAR_HOST_URL` once and forget

### Option 3: Self-Hosted Runner with Local Access
1. Set up a self-hosted GitHub Actions runner
2. Use `http://localhost:9000` as `SONAR_HOST_URL`

## Workflow Features

✅ **Caching** - Speeds up builds by caching dependencies  
✅ **Shallow Clone Prevention** - Full git history for accurate analysis  
✅ **Test Coverage** - Includes code coverage reports  
✅ **PR Analysis** - Analyzes pull requests before merge  
✅ **Branch Analysis** - Tracks quality across branches  

## Troubleshooting

### "Unauthorized" Error
- Check that `SONAR_TOKEN` is valid and not expired
- Verify token has analysis permissions

### "Connection Refused"
- Verify `SONAR_HOST_URL` is correct
- If using ngrok, ensure URL is current
- Check SonarQube is running

### "Project Not Found"
- Create project in SonarQube first
- Ensure `sonar.projectKey` matches

### Coverage Not Showing
- Verify test coverage is generated
- Check coverage report path in workflow
- Ensure coverage format is supported (LCOV, JaCoCo)

## Example: Manual Local Analysis

You can also run SonarQube analysis locally:

**Maven:**
```bash
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=your_project_key \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=your_token
```

**Node.js:**
```bash
npm test -- --coverage
npx sonar-scanner \
  -Dsonar.projectKey=your_project_key \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=your_token
```
