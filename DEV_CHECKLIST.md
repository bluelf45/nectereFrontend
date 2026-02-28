# Checklist de Desarrollo: Asistente Educativo con IA (EdTech)

Este documento es tu guía paso a paso para construir y llevar a producción el Asistente Educativo. Marca las tareas a medida que las completes.

## 🛠 Fase 0: Configuración del Proyecto y Entorno

### Estructura y Repositorio
- [ ] Inicializar repositorio Git (`git init`).
- [ ] Crear archivo `.gitignore` raíz (incluyendo `node_modules`, `__pycache__`, `.env`, `venv`).
- [ ] Crear estructura de directorios Monorepo:
  - [ ] Crear carpeta `/frontend`.
  - [ ] Mover proyecto React actual dentro de `/frontend`.
  - [ ] Crear carpeta `/backend`.

### Entorno Backend (Python)
- [ ] Instalar Python 3.10+.
- [ ] Crear entorno virtual en `/backend`: `python -m venv venv`.
- [ ] Activar entorno virtual.
- [ ] Crear `requirements.txt` inicial.
- [ ] Instalar dependencias base:
  ```bash
  pip install fastapi uvicorn google-generativeai python-dotenv pydantic requests
  ```

### Entorno Frontend (React)
- [ ] Verificar instalación de Node.js.
- [ ] En `/frontend`, ejecutar `npm install`.
- [ ] Instalar librerías UI adicionales (opcional pero recomendado):
  ```bash
  npm install axios react-markdown react-hook-form lucide-react clsx tailwind-merge
  ```

---

## 🚀 Fase 1: Backend Core (FastAPI)

### Configuración Básica
- [ ] Crear archivo `/backend/main.py`.
- [ ] Inicializar app FastAPI (`app = FastAPI()`).
- [ ] Configurar **CORS** (Cross-Origin Resource Sharing) para permitir peticiones desde `localhost:5173` (Frontend).
- [ ] Crear archivo `.env` en `/backend` para guardar `GEMINI_API_KEY`.
- [ ] Crear endpoint de prueba `GET /health` que devuelva `{"status": "ok"}`.
- [ ] Probar servidor con `uvicorn main:app --reload`.

### Integración con Gemini (IA)
- [ ] Obtener API Key de [Google AI Studio](https://aistudio.google.com/).
- [ ] Crear módulo `/backend/services/gemini.py`.
- [ ] Implementar función `generate_content(prompt: str)` usando `google-generativeai`.
- [ ] Configurar modelo (ej. `gemini-1.5-flash` o `gemini-pro`).
- [ ] Crear endpoint `POST /api/generate`:
  - [ ] Definir modelo Pydantic para el body (ej. `class GenerateRequest(BaseModel): ...`).
  - [ ] Llamar al servicio de Gemini.
  - [ ] Retornar respuesta estructurada.

---

## 🎨 Fase 2: Frontend Core (React)

### Configuración y API
- [ ] Configurar Proxy en `vite.config.ts` para redirigir `/api` a `http://localhost:8000`.
- [ ] Crear cliente HTTP (ej. `/frontend/src/lib/api.ts`) con Axios/Fetch configurado.

### Interfaz de Usuario (UI)
- [ ] Crear Layout principal (Header, Sidebar, Main Content).
- [ ] Crear formulario de generación (`GeneratorForm.tsx`):
  - [ ] Inputs: Tema, Nivel (ej. 1° Básico), Tipo (Prueba, Guía), Objetivo de Aprendizaje.
  - [ ] Botón "Generar" con estado de `loading`.
- [ ] Crear visualizador de resultados (`ResultDisplay.tsx`):
  - [ ] Implementar `react-markdown` para renderizar la respuesta de la IA.
  - [ ] Estilar tablas, listas y encabezados del Markdown.

---

## 🧠 Fase 3: Lógica Educativa y Prompt Engineering

### Base de Datos de Contexto (Opcional para MVP, vital para V1)
- [ ] Crear archivo JSON o SQLite con Objetivos de Aprendizaje (OA) del Mineduc.
- [ ] Crear endpoint `GET /api/curriculum` para listar asignaturas y niveles.
- [ ] Conectar selector del Frontend a este endpoint.

### Refinamiento de Prompts
- [ ] Diseñar "System Prompt" robusto:
  > "Eres un experto en educación chilena. Genera material siguiendo el formato..."
- [ ] Crear templates de prompts dinámicos según el tipo de material (Prueba vs. Rúbrica).
- [ ] Implementar validación de respuesta (pedir JSON o Markdown específico a Gemini).

---

## 📂 Fase 4: Funcionalidades Avanzadas (Archivos y PDF)

### Subida de Documentos (RAG Simple)
- [ ] Instalar `python-multipart` en Backend.
- [ ] Crear endpoint `POST /api/upload`.
- [ ] Implementar lectura de PDF/Word (usar `pypdf` o `pydocx`).
- [ ] Extraer texto del archivo y añadirlo al contexto del prompt ("Basado en este documento...").

### Exportación
- [ ] Implementar botón "Descargar PDF" en Frontend.
- [ ] Opción A (Frontend): Usar `html2pdf.js` o `react-to-print`.
- [ ] Opción B (Backend - Mejor calidad): Generar PDF con `ReportLab` o `WeasyPrint` y devolver `Blob`.

---

## 🛡 Fase 5: Preparación para Producción

### Calidad y Seguridad
- [ ] **Validación**: Asegurar que todos los inputs del backend usen Pydantic.
- [ ] **Manejo de Errores**:
  - [ ] Backend: Try/Except bloques para capturar fallos de Gemini.
  - [ ] Frontend: Toasts/Alertas amigables al usuario si falla la generación.
- [ ] **Rate Limiting**: Implementar límite de peticiones (ej. `slowapi`) para evitar abuso de la API Key.

### Dockerización (DevOps)
- [ ] Crear `Dockerfile` para Backend:
  - [ ] Base image `python:3.10-slim`.
  - [ ] Instalar dependencias.
  - [ ] Exponer puerto 8000.
- [ ] Crear `Dockerfile` para Frontend:
  - [ ] Build stage (Node).
  - [ ] Serve stage (Nginx).
- [ ] Crear `docker-compose.yml` para levantar todo el stack con un comando (`docker-compose up`).

### Despliegue (Ejemplo: Render/Railway)
- [ ] Configurar variables de entorno en la plataforma de hosting (`GEMINI_API_KEY`).
- [ ] Conectar repositorio GitHub.
- [ ] Verificar logs de producción.

---

## ✅ Checklist Final de Lanzamiento
- [ ] El sistema genera una prueba coherente con el currículum chileno.
- [ ] Se pueden subir archivos PDF de referencia.
- [ ] La exportación a PDF funciona y se ve profesional.
- [ ] El sitio es responsivo (funciona en móvil/tablet).
- [ ] No hay claves de API expuestas en el código del Frontend.
