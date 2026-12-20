# Maicon Dos Santos - Cloud & DevOps Engineer Portfolio

A modern, animated portfolio website showcasing cloud infrastructure expertise, DevOps projects, and professional achievements.

## 📋 Features

- ✨ Modern dark theme with cyan/blue gradient design
- 🎨 Smooth animations and transitions
- 📱 Fully responsive (mobile, tablet, desktop)
- 🚀 Optimized for performance
- 🐳 Docker containerized
- ⚡ Served via Nginx

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript
- **Icons:** Font Awesome 6.4.0
- **Container:** Docker + Nginx Alpine
- **Orchestration:** Docker Compose
- **CI:** GitHub Actions (builds the Docker image on every push to `main`)

## 🚀 Quick Start

### Option 1: Using Docker Compose (Recommended)

```bash
# Clone and enter the project directory
git clone https://github.com/hytchsax/projeto-1.git
cd projeto-1

# Build and run
docker compose up -d

# View logs
docker compose logs -f

# Stop
docker compose down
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
python3 -m http.server 8000
```

Then open: **http://localhost:8000**

## 📁 Project Structure

```
.
├── index.html              # Main portfolio HTML
├── resume.html             # Resume page
├── resume.pdf              # Resume (PDF)
├── styles/                 # Stylesheets
├── images/                 # Images
├── dockerfile              # Docker configuration
├── docker-compose.yml      # Docker Compose setup
├── .github/workflows/      # GitHub Actions CI
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## 🌐 Sections

1. **Hero** - Impressive first impression with CTAs
2. **Technical Skills** - Organized by category (Cloud, Containers, IaC, CI/CD, Observability)
3. **Featured Projects** - Problem/Solution focused DevOps projects
4. **Training** - AWS training and knowledge badges
5. **Experience** - Professional background timeline
6. **Contact** - Links to email, LinkedIn, GitHub

## 📊 Key Highlights

- **Containerized portfolio** - Static site packaged with Docker and served by Nginx Alpine
- **Docker Compose setup** - One-command local run with a health check and restart policy
- **CI pipeline** - GitHub Actions builds the Docker image and verifies the container starts on every push to `main`
- **Cloud deployment practice** - Deployed to an Amazon EC2 instance with SSH key-pair access

## 🔗 Connect

- 📧 Email: hytchsax@gmail.com
- 💼 LinkedIn: [Maicon Hytch Santos](https://www.linkedin.com/in/maiconhytchsantos)
- 🐙 GitHub: [@hytchsax](https://github.com/hytchsax)

## 🛡️ Health Check

The Docker Compose setup includes a health check that verifies the service is responding:

```bash
docker ps  # Check container health status
```

## 📈 Performance

- Lightweight Nginx Alpine image
- Optimized static file serving
- Responsive images and lazy loading ready

## 🔄 Deployment Ready

This portfolio is ready to deploy to:
- ✅ AWS ECS/ECR
- ✅ Docker Hub
- ✅ GitHub Container Registry
- ✅ Kubernetes
- ✅ Any cloud provider supporting Docker

## 📝 License

Personal portfolio © 2026 Maicon Dos Santos

---

**Built with ❤️ for DevOps professionals**
