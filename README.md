> [!IMPORTANT]
> **AVISO PARA EVALUADORES: ESTE ES UN SUPER REPO (CONTENEDOR DE SUBMÓDULOS). EL HISTORIAL COMPLETO DE COMMITS, RAMAS Y CONTRIBUCIONES INDIVIDUALES SE ENCUENTRAN EN SUS RESPECTIVOS REPOSITORIOS ORIGINALES:**
> * **FRONTEND (`main`):** https://github.com/Fullgamer494/Memento-frontend
> * **BACKEND (`develop`):** https://github.com/Ilyavosky/memento-backend/tree/develop

# Memento

Aplicación web colaborativa que reúne fotos y videos de un grupo tras un viaje, boda o evento, y los transforma en una historia estructurada con respaldo en Google Drive.

## Acceso a la demo en vivo

* **Aplicación web:** https://memento.myuspot.org
* **Correo de prueba:** `243686@ids.upchiapas.edu.mx`
* **Contraseña:** `Qwerty123!`

## Estructura del proyecto

Este repositorio centraliza los componentes principales de la plataforma mediante submódulos de Git:

* **`/frontend`** ([Fullgamer494/Memento-frontend](https://github.com/Fullgamer494/Memento-frontend)): Interfaz web desarrollada en React y TypeScript con experiencia guiada para creación de espacios (*Evento en Vivo* con ventana horaria y cámara instantánea, o *Carpeta Abierta*), curaduría humana previa a la generación y visualización de entregables (revista web parallax, modo Wrapped, collage y reproductor de video).
* **`/backend`** ([Ilyavosky/memento-backend](https://github.com/Ilyavosky/memento-backend)): API en Node.js y TypeScript, orquestación multiagente con Gemini, persistencia híbrida en Supabase (PostgreSQL + Auth + RLS) y MongoDB Atlas, almacenamiento temporal en Cloudflare R2, renderizado asíncrono con Shotstack e integración OAuth con Google Drive.

## Ejecución local de ambos módulos

Para clonar este repositorio junto con el código completo del frontend y backend:

```bash
git clone --recurse-submodules [https://github.com/Luissmont/memento.git](https://github.com/Luissmont/memento.git)