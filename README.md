# Docker Testing Project

A comprehensive Docker testing environment for Node.js applications with integrated CI/CD pipeline.

## 📋 Overview

This project demonstrates Docker containerization for a Node.js backend application, including automated testing and deployment workflows using GitHub Actions.

## 🚀 Features

- **Dockerized Node.js Application**: Containerized backend running on Node.js
- **Automated CI/CD**: GitHub Actions workflow for continuous integration and testing
- **Production-Ready Configuration**: Optimized Dockerfile for deployment
- **Port 3000 Exposure**: Ready for web service deployment

## 📦 Project Structure

```
docker-testing/
├── Dockerfile          # Docker container configuration
├── code               # GitHub Actions CI/CD workflow
├── .github/           # GitHub Actions workflows
├── .gitignore         # Git ignore rules
└── README.md          # Project documentation
```

## 🐳 Docker Setup

### Build the Docker Image

```bash
docker build -t docker-testing .
```

### Run the Container

```bash
docker run -p 3000:3000 docker-testing
```

### Access the Application

Once running, the application will be available at:
```
http://localhost:3000
```

## 🛠️ Development

### Prerequisites

- Docker installed on your system
- Node.js (for local development)
- npm package manager

### Local Development

```bash
# Install dependencies
npm install

# Start the application
npm start

# Run tests
npm test
```

## 🔄 CI/CD Pipeline

The project includes a GitHub Actions workflow that automatically:

1. **Triggers on**:
   - Push to `master` branch
   - Pull requests to `master` branch

2. **Runs**:
   - Dependency installation (`npm install`)
   - Automated tests (`npm test`)

3. **Environment**: Ubuntu latest with Node.js container

## 📝 Dockerfile Details

The Dockerfile is configured with:
- **Base Image**: Official Node.js image
- **Working Directory**: `/opt/back`
- **Exposed Port**: 3000
- **Entry Point**: `npm start`

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This is a testing project for Docker experimentation and learning.

## 🔗 Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [Node.js Documentation](https://nodejs.org/docs/)
- [GitHub Actions Documentation](https://docs.github.com/actions)
