# 🚗 GeoCar — Geolocalización de Talleres & Asistencia Vial

[![Flutter](https://img.shields.io/badge/Flutter-Dart_3.11-02569B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Firebase](https://img.shields.io/badge/Backend-Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Google Maps](https://img.shields.io/badge/Maps-Google_Maps_Flutter-4285F4?style=flat-square&logo=googlemaps&logoColor=white)](https://developers.google.com/maps)
[![Cloud Firestore](https://img.shields.io/badge/DB-Cloud_Firestore-FFA611?style=flat-square&logo=firebase&logoColor=white)](https://firebase.google.com/docs/firestore)

> **Arquitectura:** Aplicación móvil multiplataforma (Flutter / Dart) + Backend Serverless (Firebase Auth, Cloud Firestore, Storage, Messaging y Cloud Functions)  
> **Enfoque:** Geolocalización en tiempo real de talleres mecánicos, rutas guiadas y comunicación directa entre conductores y talleres

**GeoCar** es una aplicación móvil multiplataforma desarrollada en **Flutter** que conecta a **conductores** con **talleres mecánicos** cercanos mediante mapas interactivos, trazado de rutas, asistencia por voz, notificaciones push y mensajería directa.

---

## 🌟 Características Principales

### 🗺️ Módulo Conductor (`conductor_mapa`)
- **Geolocalización y mapas interactivos:** ubicación del usuario en tiempo real y visualización de talleres con `google_maps_flutter` y `geolocator`.
- **Trazado de rutas:** cálculo y renderizado de recorridos hacia el taller seleccionado (`flutter_polyline_points`).
- **Asistencia por voz:** guía hablada mediante `flutter_tts` (`voice_service.dart`).
- **Acciones rápidas:** enlaces externos (`url_launcher`) y bandeja de chat directo (`chat_inbox_screen.dart`).

### 🔧 Módulo Taller (`taller_dashboard`)
- **Panel de gestión para talleres:** administración de perfil, imágenes (`image_picker` + `firebase_storage`) y atención de solicitudes de conductores.
- **Notificaciones push:** alertas en tiempo real mediante **Firebase Cloud Messaging (FCM)**.

### 🔐 Autenticación, Offline y Conectividad
- **Autenticación dual:** correo/contraseña y **Google Sign-In** (`firebase_auth` + `google_sign_in`).
- **Persistencia local:** manejo de sesión offline con `shared_preferences`.
- **Monitoreo de red:** servicio dedicado (`connectivity_service.dart`) para detectar cambios de conectividad.

---

## 🏗️ Arquitectura

```mermaid
flowchart LR
    APP["GeoCar App<br/>Flutter / Dart"] --> AUTH["Firebase Auth<br/>+ Google Sign-In"]
    APP --> FS[("Cloud Firestore")]
    APP --> ST["Firebase Storage"]
    APP --> FCM["Firebase Messaging (FCM)"]
    APP --> MAPS["Google Maps + Geolocator<br/>+ Polylines"]
    APP --> CF["Cloud Functions<br/>(functions/)"]
```

---

## 🛠️ Stack Tecnológico

- **Frontend / Mobile:** Flutter (Dart SDK `^3.11.5`), Material Design, `google_fonts`.
- **Backend Serverless:** Firebase (`firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_storage`, `firebase_messaging`) y Cloud Functions (`functions/`).
- **Geolocalización y Mapas:** `google_maps_flutter`, `geolocator`, `flutter_polyline_points`.
- **Utilidades:** `google_sign_in`, `shared_preferences`, `image_picker`, `flutter_tts`, `url_launcher`, `http`, `intl`.

---

## 📁 Estructura del Repositorio

```text
geocar/
├── lib/
│   ├── core/
│   │   ├── config/             # Configuración general de la app
│   │   └── theme/              # Estilos y tema visual
│   ├── features/
│   │   ├── auth/               # Autenticación y sesión
│   │   ├── conductor_mapa/     # Mapa interactivo, rutas y búsqueda de talleres
│   │   └── taller_dashboard/   # Panel de gestión para talleres
│   ├── models/                 # Pantallas/modelos de mensajería (chat_inbox_screen.dart)
│   ├── services/               # Conectividad, notificaciones, push y voz (TTS)
│   ├── widgets/                # Componentes UI reutilizables
│   ├── firebase_options.dart   # Configuración de proyecto Firebase
│   └── main.dart               # Punto de entrada
├── functions/                  # Firebase Cloud Functions
├── manual_de_usuario/          # Manual interactivo web (HTML/CSS/JS)
├── test/                       # Pruebas automatizadas
└── pubspec.yaml                # Dependencias Flutter
```

---

## 🚀 Guía Rápida de Inicio

### Requisitos previos
- **Flutter SDK** compatible con Dart `^3.11.5`.
- Proyecto configurado en **Firebase** (Auth, Firestore, Storage y Cloud Messaging).
- API Key de **Google Maps Platform** habilitada para Android/iOS/Web.

### Pasos
1. Clona el repositorio:
   ```bash
   git clone https://github.com/Jesus64000/geocar.git
   cd geocar
   ```
2. Instala las dependencias:
   ```bash
   flutter pub get
   ```
3. Configura tus credenciales de Firebase (`firebase_options.dart` / archivos nativos) y tu API Key de Google Maps.
4. Ejecuta la aplicación:
   ```bash
   flutter run
   ```

---

## 📖 Recursos Adicionales

- **Manual de usuario web:** disponible en [`manual_de_usuario/index.html`](manual_de_usuario/index.html).
- **Cloud Functions:** código serverless en [`functions/`](functions/).

---

<p align="center">
  <b>Jesus Paz</b> · <a href="https://github.com/Jesus64000">GitHub</a> · <a href="https://www.linkedin.com/in/jesus-paz-32b69b204/">LinkedIn</a>
</p>
