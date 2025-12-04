# SonarQube with ngrok Setup

This setup provides a complete SonarQube environment with PostgreSQL database and ngrok tunnel for external access.

## Prerequisites

- Docker and Docker Compose installed
- ngrok account (free tier works fine)
- At least 2GB of RAM available for Docker

## Setup Instructions

### 1. Get Your ngrok Auth Token

1. Sign up for a free account at [ngrok.com](https://ngrok.com/)
2. Go to your [ngrok dashboard](https://dashboard.ngrok.com/get-started/your-authtoken)
3. Copy your authtoken

### 2. Configure ngrok

Edit the `ngrok.yml` file and replace `YOUR_NGROK_AUTH_TOKEN_HERE` with your actual ngrok authtoken:

```yaml
authtoken: your_actual_token_here
```

### 3. Start the Services

Run the following command in the project directory:

```bash
docker-compose up -d
```

This will start:
- PostgreSQL database (internal, not exposed)
- SonarQube server (accessible at http://localhost:9000)
- ngrok tunnel (dashboard at http://localhost:4040)

### 4. Access SonarQube

**Local Access:**
- URL: http://localhost:9000
- Default credentials:
  - Username: `admin`
  - Password: `admin`

**External Access (via ngrok):**
1. Open http://localhost:4040 to access the ngrok dashboard
2. Find the public URL (e.g., https://xxxx-xx-xx-xx-xx.ngrok-free.app)
3. Use this URL to access SonarQube from anywhere

### 5. First Login

1. Navigate to SonarQube (local or ngrok URL)
2. Login with default credentials (admin/admin)
3. **Important:** You'll be prompted to change the password on first login

## Usage

### Check Service Status

```bash
docker-compose ps
```

### View Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f sonarqube
docker-compose logs -f ngrok
```

### Stop Services

```bash
docker-compose down
```

### Stop and Remove All Data

```bash
docker-compose down -v
```

## ngrok Dashboard

Access the ngrok dashboard at http://localhost:4040 to:
- View the public URL
- Monitor HTTP requests
- Inspect traffic
- See connection status

## Troubleshooting

### SonarQube Takes Time to Start

SonarQube can take 2-3 minutes to fully start. Check the logs:

```bash
docker-compose logs -f sonarqube
```

Wait for the message: `SonarQube is operational`

### Insufficient Memory

If SonarQube fails to start, you may need to increase Docker's memory allocation:
- Docker Desktop: Settings → Resources → Memory (set to at least 4GB)

### ngrok Connection Issues

If ngrok fails to connect:
1. Verify your authtoken is correct in `ngrok.yml`
2. Check ngrok logs: `docker-compose logs ngrok`
3. Ensure you're not hitting ngrok's free tier limits

### Port Conflicts

If ports 9000 or 4040 are already in use, modify the `docker-compose.yml` file:

```yaml
ports:
  - "9001:9000"  # Change 9000 to 9001 or another available port
```

## Project Analysis

Once SonarQube is running, you can analyze your project:

1. Create a new project in SonarQube UI
2. Generate a token
3. Run the scanner from your project directory:

```bash
# For Maven projects
mvn sonar:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.login=YOUR_TOKEN

# For Gradle projects
./gradlew sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.login=YOUR_TOKEN

# For other projects, use sonar-scanner
sonar-scanner -Dsonar.host.url=http://localhost:9000 -Dsonar.login=YOUR_TOKEN
```

## Security Notes

- Change the default admin password immediately
- The ngrok free tier URL changes each time you restart
- For production use, consider ngrok's paid plans for static URLs
- Don't expose sensitive data through the public ngrok URL

## Useful Commands

```bash
# Restart all services
docker-compose restart

# Restart specific service
docker-compose restart sonarqube

# Update to latest images
docker-compose pull
docker-compose up -d

# View resource usage
docker stats
```
