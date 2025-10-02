# US States Interactive Map - Container Application

A containerized single page application featuring an interactive map of the United States built with Leaflet.js. Users can click on any state to see its name and population displayed in a popup.

## Features

- 🗺️ Interactive map of the United States with state boundaries
- 🖱️ Click on any state to see its name and population in a Leaflet popup
- 📊 Real-time population data for all 50 states (2023 estimates)
- 🎨 Modern, responsive UI with gradient design
- 🏥 Health check endpoint for container orchestration
- 📦 Fully containerized with Docker
- ☁️ Ready for ECS deployment

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript, Leaflet.js
- **Backend**: Node.js, Express
- **Container**: Docker

## Prerequisites

- Docker installed on your system
- (Optional) Docker Compose for easier management

## Quick Start

### Running Locally without Docker

1. Install dependencies:
```bash
npm install
```

2. Start the server:
```bash
npm start
```

3. Open your browser and navigate to:
```
http://localhost:3000
```

### Building and Running with Docker

1. Build the Docker image:
```bash
docker build -t us-map-app .
```

2. Run the container:
```bash
docker run -p 3000:3000 us-map-app
```

3. Open your browser and navigate to:
```
http://localhost:3000
```

### Using Docker Compose (Optional)

Create a `docker-compose.yml` file:
```yaml
version: '3.8'
services:
  web:
    build: .
    ports:
      - "3000:3000"
    restart: unless-stopped
```

Then run:
```bash
docker-compose up -d
```

## Container Configuration

### Environment Variables

- `PORT`: Server port (default: 3000)

Example:
```bash
docker run -p 8080:8080 -e PORT=8080 us-map-app
```

### Health Check

The application includes a health check endpoint at `/health` that returns:
```json
{"status": "healthy"}
```

The Docker container is configured with automatic health checks:
- Interval: 30 seconds
- Timeout: 3 seconds
- Retries: 3

## ECS Deployment

This application is ready for deployment to AWS ECS. Here's a basic task definition example:

### Task Definition (JSON)

```json
{
  "family": "us-map-app",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "containerDefinitions": [
    {
      "name": "us-map-app",
      "image": "<your-ecr-registry>/us-map-app:latest",
      "portMappings": [
        {
          "containerPort": 3000,
          "protocol": "tcp"
        }
      ],
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:3000/health || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3,
        "startPeriod": 60
      },
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/us-map-app",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

### Deployment Steps for ECS

1. **Push to ECR**:
```bash
# Authenticate Docker to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com

# Tag your image
docker tag us-map-app:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/us-map-app:latest

# Push to ECR
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/us-map-app:latest
```

2. **Create ECS Service**:
   - Use the task definition above
   - Configure Application Load Balancer (ALB) to route traffic to port 3000
   - Set up target group with health check path: `/health`

3. **Access the Application**:
   - Once deployed, access via the ALB DNS name

## Project Structure

```
.
├── Dockerfile              # Container configuration
├── package.json            # Node.js dependencies
├── server.js              # Express server
├── README.md              # This file
└── public/
    └── index.html         # Single page application
```

## How It Works

1. **Server**: Express.js serves the static HTML page and provides a health check endpoint
2. **Map Visualization**: Leaflet.js renders an interactive map of the United States
3. **State Data**: GeoJSON data with US state boundaries is loaded from a public source
4. **Population Data**: 2023 population estimates for all 50 US states are included
5. **Interaction**: 
   - Hover over states to highlight them
   - Click on any state to see a popup with the state's name and population
   - The popup appears centered on the clicked state with formatted population numbers

## Customization

### Changing Colors

Edit the style function in `public/index.html`:
```javascript
function style(feature) {
    return {
        fillColor: '#667eea',  // Change state fill color
        weight: 2,
        opacity: 1,
        color: 'white',        // Change border color
        dashArray: '3',
        fillOpacity: 0.5
    };
}
```

### Changing Port

Set the `PORT` environment variable:
```bash
docker run -p 8080:8080 -e PORT=8080 us-map-app
```

## Troubleshooting

### Container won't start
- Check if port 3000 is already in use
- View logs: `docker logs <container-id>`

### Map not loading
- Ensure internet connectivity (the app fetches GeoJSON data from GitHub)
- Check browser console for errors

### Health check failing
- The container needs a few seconds to start
- Verify the server is running: `curl http://localhost:3000/health`

## License

MIT

## Support

For issues or questions, please open an issue in the repository.


