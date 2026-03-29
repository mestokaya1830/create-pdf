# 🚀 Mesfor Image-to-PDF Converter
### High-Performance Full-Stack Image Processing Engine

[![Node.js](https://img.shields.io/badge/Node.js-LTS-green)](https://nodejs.org/)
[![Vue.js](https://img.shields.io/badge/Vue.js-3.x-brightgreen)](https://vuejs.org/)
[![Nginx](https://img.shields.io/badge/Nginx-Reverse--Proxy-blue)](https://nginx.org/)
[![PM2](https://img.shields.io/badge/PM2-Cluster--Mode-orange)](https://pm2.keymetrics.io/)

Mesfor PDF is a production-ready web application that converts various image formats (AVIF, WebP, PNG, JPEG, TIF, GIF) into optimized, standard A4 PDF documents. Built with a focus on server-side efficiency and scalability.

---

## 🏗 System Architecture & Operations

This project goes beyond simple coding; it is built with **System Administration** and **Production Reliability** principles in mind.

* **Reverse Proxy (Nginx):** The application runs behind an Nginx layer. Configured with `client_max_body_size 100M` to handle large multi-file uploads efficiently.
* **Process Management (PM2):** Node.js processes are managed by PM2 in **Cluster Mode**, ensuring maximum CPU utilization and "Zero-downtime" through automatic restarts.
* **Image Manipulation (Sharp):** Heavy image processing tasks are offloaded to the **Sharp** library, providing low memory footprint and high-speed transformations on the server.
* **Security & Validation:** Implemented **Helmet.js** for HTTP header security and strict MIME-type validation via **Multer** to prevent malicious uploads.



---

## ✨ Key Features

- ✅ **Multi-Format Support:** Handles modern formats including AVIF, WebP, and TIFF.
- ✅ **Dynamic Layouts:** Custom output options for both Portrait and Landscape orientations.
- ✅ **Monetization Logic:** Integrated watermarking engine that dynamically overlays branding based on user tier (Free vs. Premium).
- ✅ **Smart Resource Management:** Automated cleanup service using `fs.promises` to purge temporary processing directories, maintaining VPS storage health.
- ✅ **Real-time Progress:** Live upload tracking via Axios `onUploadProgress` hooks for enhanced UX.

---

## 🛠 Tech Stack

**Frontend:**
- **Vue.js 3** (Composition API)
- **Axios** (HTTP Client)
- **jsPDF** (Client-side PDF assembly)

**Backend:**
- **Node.js & Express.js**
- **Sharp** (Industrial-grade Image Processing)
- **Multer** (File Upload Middleware)
- **Helmet** (Security Middleware)

---

## 🚀 Installation & Deployment

### Development Environment
```bash
# Install dependencies
npm install

# Run the server
npm run build
npm run start

# Start with PM2 in Cluster Mode
pm2 start app.js --name "mesfor-pdf" -i max

# Monitor real-time logs
pm2 logs mesfor-pdf