# n8n Docker Setup

This project contains a Docker Compose configuration for running n8n workflow automation.

## Prerequisites

- Docker Desktop installed
- ngrok account (for webhooks)
- API keys for services you plan to use

## Setup Instructions

1. **Clone this repository:**
```bash
   git clone <your-repo-url>
   cd n8n_profatetable
```

2. **Copy the environment template:**
```bash
   copy .env.example .env
```

3. **Edit `.env` file** and add your own values:
   - Generate encryption key: 
```bash
     node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```
   - Add your ngrok URL
   - Set your credentials
   - Add your API keys

4. **Create data directory:**
```bash
   mkdir D:\n8n-data
```
   (Or change the path in `docker-compose.yml` to your preferred location)

5. **Start n8n:**
```bash
   docker-compose up -d
```

6. **Access n8n:**
   - Local: http://localhost:5555
   - Via ngrok: Your configured ngrok URL

## Configuration

- **Port:** 5555 (mapped to n8n's internal port 5678)
- **Data Storage:** D:/n8n-data (change in docker-compose.yml if needed)
- **Authentication:** Basic auth enabled (configure in .env)

## Troubleshooting

### Encryption Key Mismatch
If you see encryption key errors, delete the data folder and restart:
```bash
docker-compose down
rmdir /s D:\n8n-data
docker-compose up -d
```

## Security Notes

- **NEVER** commit your `.env` file
- Keep your encryption key secret
- Use strong passwords
- Rotate API keys regularly

## License

MIT (or your preferred license)