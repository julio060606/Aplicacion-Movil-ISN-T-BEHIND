# ISN'T BEHIND — Prototipo de Aplicación Móvil (Expo SDK 57)

> **Curso:** Desarrollo de Aplicaciones Móviles (100000ST91)  
> **Institución:** Universidad Tecnológica del Perú (UTP) — Facultad de Ingeniería  
> **Escuela Profesional:** Ingeniería de Software  
> **Asesor:** Omar David Machuca Ñuflo  
> **Año:** 2026

---

## 1. Información del Proyecto

**ISN'T BEHIND** es una aplicación móvil híbrida desarrollada con **React Native 0.86.3**, **Expo SDK 57** y **TypeScript (Strict Mode)**. Constituye un prototipo interactivo de simulación y gestión en tiempo real donde el usuario asume el rol de operador de una terminal comercial del Consorcio Stratton-Tate (C.S.T.), integrando interfaces adaptativas, consumo de servicios REST, almacenamiento local persistente y hardware nativo del dispositivo móvil.

### Stack Tecnológico

| Tecnología | Versión | Propósito |
|---|---|---|
| **Expo SDK** | `~57.0.34` | Plataforma de desarrollo, runtime y compilación nativa (EAS) |
| **React Native** | `0.86.3` | Framework móvil multiplataforma |
| **React** | `19.2.3` | Biblioteca base de componentes y hooks |
| **TypeScript** | `~6.0.3` | Tipado estático estricto (`strict: true`, sin `any`) |
| **React Navigation** | `v7` | Navegación multipatrón (Stack, Drawer y Bottom Tabs) |
| **Expo Camera** | `~57.0.6` | Captura biométrica con cámara frontal y permisos en runtime |
| **Expo Sensors** | `~57.0.3` | Acelerómetro físico para desplazamiento cinemático de luz UV |
| **Expo Notifications** | `~57.0.26` | Notificaciones locales y canales prioritarios Android |
| **AsyncStorage** | `2.2.0` | Persistencia local de perfil, caché offline y trazas de logs |

### Arquitectura del Proyecto (Clean Architecture — 4 Capas)

Todos los componentes, hooks y servicios siguen el principio de responsabilidad única y se mantienen estrictamente por debajo de las **300 líneas de código**:

```text
src/
├── assets/               # Sprites (.png / .webp) e íconos institucionales
├── components/           # Capa de Presentación (UI modular y vectores)
│   ├── camera/           # Visor biométrico frontal y permisos (OperatorCameraModal)
│   ├── dossier/          # Expediente, red REST y consola de logs en vivo
│   ├── menu/             # Menú principal retro-brutalista y animaciones
│   ├── paper/            # Formularios, DNI y documentos diegéticos
│   ├── radio/            # Radio receptora y telemetría climática
│   ├── scene/            # Escena horizontal 2.5D (1049×484 px), gestos, PC y vectores
│   └── ui/               # Barras de navegación y efectos CRT
├── config/               # Configuración de viewport y escena
├── context/              # Contexto de tema visual (MenuThemeContext)
├── hooks/                # Capa de Dominio (useDeviceTilt, useTurnEngine, useDrawers)
├── models/               # Contratos TypeScript e interfaces de navegación
├── navigation/           # Navegación Stack, Drawer y Tabs
├── screens/              # Pantallas (PrototypeIntro, Menu, Registration, Shift, etc.)
├── services/             # Capa de Infraestructura (Singletons)
│   ├── api/              # cstNetworkService (fetch REST + AbortController + caché)
│   ├── logging/          # loggerService (Patrón Observer + AsyncStorage)
│   ├── notifications/    # notificationService (expo-notifications + AppState)
│   └── storage/          # storageService (AsyncStorage persistente)
├── theme/                # Tokens tipográficos y paleta monocromática/CST azul
└── utils/                # Utilidades de escalado responsivo
```

---

## 2. Despliegue y Ejecución Local

### Requisitos Previos
- **Node.js:** v18 LTS o superior (incluye `npm`).
- **Git:** Para clonar el repositorio.
- **Dispositivo de prueba:** Teléfono Android físico (con la app **Expo Go** instalada o depuración USB habilitada) o un emulador configurado en **Android Studio**.
- **Red Wi-Fi:** La PC y el dispositivo móvil deben estar en la misma red local (o usar túnel con `--tunnel`).

### Pasos para Desplegar Localmente

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/julio060606/Aplicacion-Movil-ISN-T-BEHIND.git
   cd Aplicacion-Movil-ISN-T-BEHIND
   ```

2. **Instalar las dependencias del proyecto:**
   ```bash
   npm install
   ```

3. **Verificar la salud del entorno Expo (opcional recomendado):**
   ```bash
   npx expo-doctor
   ```

4. **Iniciar el servidor de desarrollo local (Metro Bundler):**
   ```bash
   npx expo start
   ```
   *(Si presentas problemas de caché o cambio de red, puedes usar `npx expo start --clear` o `npx expo start --tunnel`).*

5. **Ejecutar en el dispositivo:**
   - **En Android físico con Expo Go:** Escanea el código QR generado en la terminal desde la app **Expo Go**.
   - **En emulador Android local:** Con el emulador abierto, presiona la tecla **`a`** en la terminal de Metro (o ejecuta `npm run android`).
   - **Compilación nativa local directa (requiere Android SDK/Gradle configurado):**
     ```bash
     npx expo run:android
     ```

---

## 3. Compilación de APK y Despliegue en Nube (EAS Build)

Para generar un paquete **`.apk`** autónomo que funcione sin depender de Expo Go:

1. **Iniciar sesión en Expo Application Services:**
   ```bash
   npx eas-cli login
   ```
2. **Generar el APK de pruebas (perfil `preview` definido en `eas.json`):**
   ```bash
   npx eas-cli build -p android --profile preview
   ```
3. **Generar App Bundle para Google Play Store (perfil `production`):**
   ```bash
   npx eas-cli build -p android --profile production
   ```

### Evidencia del Build Oficial Generado
- **Application ID (Android):** `com.cst.isntbehind` (`versionCode: 1`)
- **Bundle Identifier (iOS):** `com.cst.isntbehind`
- **Build en Expo EAS:** https://expo.dev/accounts/jrmu_ev/projects/isnt-behind/builds/f7af3b54-6897-4a73-9602-f85c9b9e9843
