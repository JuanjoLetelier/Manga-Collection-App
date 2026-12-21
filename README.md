
# Manga Collection App

Aplicación móvil híbrida para la gestión de colecciones personales de manga, desarrollada como proyecto académico de Ingeniería en Informática en Duoc UC.

## Tecnologías utilizadas

![Angular](https://img.shields.io/badge/Angular%2018-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Ionic](https://img.shields.io/badge/Ionic%208-3880FF?style=for-the-badge&logo=ionic&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-B7178C?style=for-the-badge&logo=reactivex&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![SASS](https://img.shields.io/badge/SASS-CC6699?style=for-the-badge&logo=sass&logoColor=white)

## Descripción

Manga Collection App permite a los usuarios administrar su colección personal de manga mediante una interfaz móvil integrada con servicios en la nube.

El proyecto aplica conceptos de desarrollo móvil híbrido, programación orientada a componentes, autenticación, bases de datos NoSQL, integración de servicios y almacenamiento multimedia.

## Funcionalidades

- Registro de usuarios.
- Inicio y cierre de sesión.
- Recuperación de contraseña.
- Gestión de perfil de usuario.
- Creación de registros de manga.
- Visualización de colecciones personales.
- Edición y eliminación de registros.
- Operaciones CRUD mediante Cloud Firestore.
- Carga y almacenamiento de imágenes.
- Protección de rutas mediante Angular Guards.
- Consumo de servicios externos mediante Axios.
- Soporte para Android mediante Capacitor.

## Arquitectura del sistema

La aplicación utiliza una arquitectura basada en componentes y servicios, integrando Firebase como Backend as a Service (BaaS).

```mermaid
flowchart TD
    A[Usuario] --> B[Aplicación Ionic / Angular]
    B --> C[Capa de servicios]
    C --> D[Firebase Authentication]
    C --> E[(Cloud Firestore)]
    C --> F[Firebase Storage]
    C --> G[API externas]
    B --> H[Capacitor / Android]
```

## Servicios en la nube

### Firebase Authentication

- Autenticación mediante correo electrónico y contraseña.
- Registro de usuarios.
- Recuperación de contraseña.
- Gestión de sesiones.

### Cloud Firestore

- Base de datos NoSQL.
- Persistencia de información.
- Colecciones asociadas a cada usuario.
- Operaciones de creación, consulta, actualización y eliminación.

### Firebase Storage

- Almacenamiento de imágenes.
- Obtención de referencias y URLs de archivos.
- Eliminación de archivos asociados a los registros.

## Estructura del proyecto

```text
Manga-Collection-App/
├── android/
├── src/
│   └── app/
│       ├── guards/
│       ├── models/
│       ├── pages/
│       │   ├── auth/
│       │   └── main/
│       ├── services/
│       ├── shared/
│       └── app-routing.module.ts
├── angular.json
├── capacitor.config.ts
├── ionic.config.json
└── package.json
```

## Instalación y ejecución

### Requisitos

- Node.js compatible con Angular 18.
- npm.
- Ionic CLI.
- Proyecto Firebase configurado.
- Android Studio, para ejecución nativa.

### Instalación de dependencias

```bash
npm ci
```

### Ejecución en navegador

```bash
npx ionic serve
```

### Compilación para Android

```bash
npm run build
npx cap sync android
npx cap open android
```

## Pruebas y calidad de software

El proyecto incorpora herramientas para pruebas unitarias y análisis de código:

- Jasmine.
- Karma.
- ESLint.
- TypeScript.

## Competencias aplicadas

- Desarrollo de aplicaciones móviles híbridas.
- Desarrollo frontend.
- Arquitectura basada en componentes y servicios.
- Integración de API.
- Bases de datos NoSQL.
- Servicios en la nube.
- Autenticación de usuarios.
- Programación asíncrona.
- Control de versiones.

## Estado del proyecto

Proyecto académico desarrollado con fines educativos y de portafolio profesional.

## Autor

**Juan José Letelier Vidal**

Ingeniería en Informática — Duoc UC.

[![GitHub](https://img.shields.io/badge/GitHub-Perfil-181717?style=for-the-badge&logo=github)](https://github.com/JuanjoLetelier)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Perfil_Profesional-0077B5?style=for-the-badge)](https://www.linkedin.com/in/juanjoletelier)
