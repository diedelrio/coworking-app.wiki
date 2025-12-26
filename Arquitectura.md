# 🧱 Arquitectura del sistema

El sistema sigue una arquitectura **cliente-servidor desacoplada**.

## Componentes
- Frontend: SPA en React
- Backend: API REST en Node.js
- Base de datos: PostgreSQL
- Emails: SMTP (Nodemailer)

## Estructura del repositorio

frontend/ → React + Vite  
backend/  → Node + Express  
prisma/   → ORM + esquemas  
docs/     → documentación e imágenes  

## Principios
- API first
- Separación de responsabilidades
- Validaciones centralizadas
- Configuración por base de datos
