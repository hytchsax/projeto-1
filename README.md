# Maicon Dos Santos - Cloud & DevOps Engineer Portfolio

A modern, animated portfolio website showcasing cloud infrastructure expertise, DevOps projects, and professional achievements.

## 📋 Features

- ✨ Modern dark theme with cyan/blue gradient design
- 🎨 Smooth animations and transitions
- 📱 Fully responsive (mobile, tablet, desktop)
- 🚀 Optimized for performance
- 🐳 Docker containerized
- ⚡ Served via Nginx with gzip compression

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript
- **Icons:** Font Awesome 6.4.0
- **Container:** Docker + Nginx Alpine
- **Orchestration:** Docker Compose

## 🚀 Quick Start

### Option 1: Using Docker Compose (Recommended)

```bash
# Navigate to project directory
cd "Meu primeiro projeto devops"

# Build and run
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

Then open: **http://localhost**

### Option 2: Using Docker Directly

```bash
# Build image
docker build -t maicon-portfolio .

# Run container
docker run -d -p 80:80 --name maicon-portfolio maicon-portfolio

# Stop container
docker stop maicon-portfolio
docker rm maicon-portfolio
```

### Option 3: Without Docker (Local Development)

Simply open `index.html` in your browser, or use Python's simple server:

```bash
# Python 3
python3 -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then open: **http://localhost:8000**

## 📁 Project Structure

```
.
├── index.html           # Main portfolio HTML
├── Dockerfile           # Docker configuration
├── docker-compose.yml   # Docker Compose setup
├── .dockerignore        # Docker ignore rules
└── README.md            # This file
```

## 🌐 Sections

1. **Hero** - Impressive first impression with CTAs
2. **Technical Skills** - Organized by category (Cloud, Containers, IaC, CI/CD, Observability)
3. **Featured Projects** - Problem/Solution focused DevOps projects
4. **Certifications** - AWS & Kubernetes certifications
5. **Experience** - Professional background timeline
6. **Contact** - Links to email, LinkedIn, GitHub

## 📊 Key Highlights

- **AWS Infrastructure Automation** - 70% deployment time reduction
- **Kubernetes Microservices** - 99.9% uptime architecture
- **Observability Framework** - 60% MTTR reduction

## 🔗 Connect

- 📧 Email: hytchsax@gmail.com
- 💼 LinkedIn: [Maicon Hytch Santos](https://www.linkedin.com/in/maiconhytchsantos)
- 🐙 GitHub: [@hytchsax](https://github.com/hytchsax)

## 🛡️ Health Check

The container includes a health check that verifies the service is running:

```bash
docker ps  # Check container health status
```

## 📈 Performance

- Gzip compression enabled for HTML, CSS, JS
- Optimized static file serving
- Sub-second page load times
- Responsive images and lazy loading ready

## 🔄 Deployment Ready

This portfolio is ready to deploy to:
- ✅ AWS ECS/ECR
- ✅ Docker Hub
- ✅ GitHub Container Registry
- ✅ Kubernetes
- ✅ Any cloud provider supporting Docker

## 📝 License

Personal portfolio © 2024 Maicon Dos Santos

---

**Built with ❤️ for DevOps professionals**
