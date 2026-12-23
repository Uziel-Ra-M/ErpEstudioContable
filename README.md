# ErpEstudioContable

Copia de práctica del ERP contable A.T.A.T. (sistema de gestión para contadores independientes), basada en los repositorios del equipo ATAT-ERP al 20/12/2026 (rama `develop`).

| Carpeta | Qué es | Origen |
| --- | --- | --- |
| `backend/` | API en Django + Supabase | NexusBack |
| `web/` | Web en Vue + Vite | PortalWeb |
| `android/` | App Android en Kotlin + Jetpack Compose | Orbit |

La web y la app usan el mismo backend. Cada carpeta tiene su propio README con más detalle.

## Antes de empezar

- Los archivos `.env` y `local.properties` **no están en el repositorio** a propósito: tienen claves. Se crean a partir de los `.env.example`.
- Si usás la configuración del equipo (base de datos y Supabase de A.T.A.T.), **trabajás sobre los datos reales**. No corras `migrate` ni borres datos. Para practicar sin riesgo, creá tu propio proyecto en Supabase y usá esas claves.
- La app de Android viene apuntando al back publicado en Render (`android/app/build.gradle.kts`, `NEXUSBACK_URL`). Para usar tu back local desde el emulador, cambialo por `http://10.0.2.2:8000/api/`.
- La app se instala como **"ERP Estudio"** (`com.example.erpestudiocontable`), así no reemplaza a la app A.T.A.T. del celular.

## 1. Backend (`backend/`)

Crear `backend/.env` copiando `backend/.env.example` y completar los valores.

Con Docker:

```
cd backend
docker compose up --build
```

Sin Docker (Windows):

```
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python manage.py runserver
```

Queda en http://localhost:8000/api/

Con una base de datos propia (vacía), la primera vez sí hay que crear las tablas con `python manage.py migrate`.

## 2. Web (`web/`)

Crear `web/.env` copiando `web/.env.example`. Dejar activa una sola línea de `VITE_API_URL` (local o Render) y completar `VITE_SUPABASE_URL` y `VITE_SUPABASE_PUBLISHABLE_KEY` (la misma clave pública que `SUPABASE_KEY` del back).

```
cd web
npm install
npm run dev
```

Queda en http://localhost:5173/

## 3. App Android (`android/`)

1. Abrir la carpeta `android` en Android Studio (no la raíz del repo).
2. Esperar el Sync de Gradle (o File → Sync Project with Gradle Files).
3. Elegir emulador o celular y apretar Run.

Tests:

```
cd android
.\gradlew.bat testDebugUnitTest
```

## Créditos

Proyecto original: equipo A.T.A.T. (Uziel Mujica, Antonio Pirotta, Agustín Choque y Thiago Cabral). Ver las licencias en cada carpeta.
