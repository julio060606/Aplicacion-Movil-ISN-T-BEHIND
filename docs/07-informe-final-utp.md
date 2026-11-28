# INFORME FINAL DE PROYECTO DE DESARROLLO DE APLICACIONES MÓVILES

---

## PORTADA

**UNIVERSIDAD TECNOLÓGICA DEL PERÚ (UTP)**  
**FACULTAD DE INGENIERÍA**  
**ESCUELA PROFESIONAL DE INGENIERÍA DE SOFTWARE**

**TÍTULO DEL PROYECTO:**  
*DESARROLLO DE LA APLICACIÓN MÓVIL HÍBRIDA "ISN'T BEHIND" MEDIANTE REACT NATIVE, EXPO SDK 57 E INTEGRACIÓN DE HARDWARE NATIVO*

**AUTORES:**  
- [Nombre y Apellidos del Integrante 1]  
- [Nombre y Apellidos del Integrante 2]  
- [Nombre y Apellidos del Integrante 3]  

**ASESOR:**  
Omar David Machuca Ñuflo

**LIMA – PERÚ**  
**2026**

---

## INTRODUCCIÓN

El presente informe documenta el diseño, desarrollo, pruebas y despliegue de la aplicación móvil híbrida **ISN'T BEHIND**, elaborada en el marco del curso *Desarrollo de Aplicaciones Móviles* de la Escuela Profesional de Ingeniería de Software de la Universidad Tecnológica del Perú.

El proyecto surge con el propósito de demostrar cómo las tecnologías multiplataforma modernas (**React Native 0.86.3**, **Expo SDK 57** y **TypeScript estricto**) permiten construir experiencias interactivas complejas sin sacrificar modularidad, rendimiento energético ni acceso a las capacidades nativas del teléfono inteligente. A lo largo del documento se detalla la transición desde el prototipo conceptual y la arquitectura de navegación multipatrón (Stack, Drawer y Tabs), pasando por el consumo de servicios REST y persistencia local (`AsyncStorage`), hasta la integración diegética de hardware físico (cámara frontal, acelerómetro y notificaciones locales) y la compilación final de un paquete instalable **APK** mediante **Expo Application Services (EAS Build)**.

---

## 1. CAPÍTULO I: ASPECTOS DE LA ORGANIZACIÓN

*(Nota: Aplicado al equipo de desarrollo académico / estudio de software responsable del proyecto).*

### 1.1. Visión
Consolidarnos como un equipo de ingeniería de software capaz de diseñar y desplegar soluciones móviles multiplataforma innovadoras, escalables y centradas en el usuario, aplicando estándares internacionales de arquitectura limpia y calidad de código.

### 1.2. Misión
Desarrollar aplicaciones móviles híbridas funcionales y eficientes que integren interfaces adaptativas, servicios en la nube y sensores nativos de hardware, resolviendo retos interactivos reales mediante metodologías ágiles y buenas prácticas de programación.

### 1.3. Reseña Histórica
El equipo de proyecto se conformó en el periodo académico 2026 en la Facultad de Ingeniería de la Universidad Tecnológica del Perú (UTP) con el objetivo de concebir un prototipo móvil que superara las interfaces convencionales de formularios estáticos. Tomando inspiración de simuladores de gestión documental y tensión ambiental, se definió el concepto **ISN'T BEHIND**, iterando progresivamente durante las 18 semanas del curso desde la concepción visual en Figma hasta el despliegue en dispositivo físico Android.

### 1.4. Organigrama
```text
                  ┌────────────────────────────────────┐
                  │       Asesor / Product Owner       │
                  │      Omar David Machuca Ñuflo      │
                  └─────────────────┬──────────────────┘
                                    │
          ┌─────────────────────────┼─────────────────────────┐
          ▼                         ▼                         ▼
┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐
│ Arquitectura & UI │     │ Lógica, APIs &    │     │ QA, Despliegue    │
│ (Frontend / Figma)│     │ Hardware Nativo   │     │ & Documentación   │
└───────────────────┘     └───────────────────┘     └───────────────────┘
```

### 1.5. Ámbito del Proyecto

#### 1.5.1. Área (donde se va a aplicar el Proyecto)
Sector de **Entretenimiento Interactivo y Simulación Móvil (Edutainment / Serious Games)** en dispositivos Android, orientado a validar mecánicas de atención al detalle, gestión documental e interacción física mediante sensores del dispositivo.

#### 1.5.2. Recursos Humanos (Necesarios para el Proyecto)
- **Equipo Desarrollador:** Estudiantes de Ingeniería de Software encargados de arquitectura TypeScript, interfaces vectoriales, integración de APIs, hardware y compilación EAS.
- **Asesor Académico:** Docente Omar David Machuca Ñuflo, encargado de la evaluación por hitos semanales y validación de rúbricas.

#### 1.5.3. Software (Necesario para el Proyecto)
- **IDE y Control de Versiones:** Visual Studio Code, Git y GitHub.
- **Entorno de Ejecución:** Node.js, npm, Expo CLI (`^57.0.34`) y EAS CLI (`eas-cli`).
- **Framework y Librerías:** React Native `0.86.3`, React `19.2.3`, TypeScript `~6.0.3`, React Navigation v7, `expo-camera`, `expo-sensors`, `expo-notifications`, `expo-haptics`, `AsyncStorage`.
- **Diseño:** Figma (prototipado en lienzo horizontal `1049 × 484 px`) y PlantUML.

#### 1.5.4. Hardware (Necesario para el Proyecto)
- Computadora de desarrollo (Windows, mínimo 16 GB RAM recomendado para compilación y Metro Bundler).
- Teléfono inteligente Android físico con cámara frontal, acelerómetro triaxial y soporte para instalación de `.apk` de pruebas.

#### 1.5.5. Cronograma de Actividades

| Unidad / Fase | Semanas | Actividades Principales | Entregable |
|---|---|---|---|
| **Unidad 1: Fundamentos y UI** | Sem 1 – 5 | Prototipado Figma, pantalla de aviso académico, Stack/Drawer/Tabs y layout adaptativo. | Prototipo navegable y UI base |
| **Unidad 2: Datos y APIs** | Sem 6 – 10 | Servicio REST (`fetch`), clima Open-Meteo, persistencia local en `AsyncStorage`. | Terminal de red y guardado local |
| **Unidad 3: Hardware Nativo** | Sem 11 – 15 | Cámara frontal y permisos, acelerómetro UV, notificaciones `AppState`, bus de logs. | Integración de sensores y auditoría |
| **Unidad 4: Despliegue** | Sem 16 – 18 | Configuración `app.json` y `eas.json`, compilación APK en EAS, pruebas e informe final. | `.apk` instalado e Informe Final |

### 1.6. Descripción de Funciones y Procesos del Negocio
El flujo principal de negocio de la aplicación simula el turno operativo de un empleado en una terminal comercial controlada por el Consorcio Stratton-Tate (C.S.T.):
1. **Inducción y Registro Biométrico:** El operador registra sus credenciales y captura su rostro mediante la cámara frontal para emitir su carnet de identificación (DNI).
2. **Inspección de Mercancías y Documentos:** Durante el turno horizontal, el operador desliza artículos hacia el escáner óptico, verifica sellos de seguridad ocultos mediante una linterna UV controlada por inclinación física del teléfono y consulta directivas en la terminal CRT.
3. **Supervisión y Cumplimiento:** Si el operador abandona el terminal (minimiza la app), el sistema emite alertas disciplinarias automáticas; todo evento de hardware queda auditado en la consola de diagnósticos.

---

## 2. CAPÍTULO II: ASPECTOS DEL PROYECTO

### 2.1. Análisis Situacional
En el desarrollo de aplicaciones móviles híbridas existe con frecuencia una brecha entre la teoría de arquitectura limpia y la implementación práctica de periféricos nativos. Muchas aplicaciones académicas integran cámara, sensores o notificaciones como pantallas aisladas de prueba, generando acoplamiento fuerte, fugas de memoria (*memory leaks*) por listeners no liberados, ausencia de manejo formal de permisos en tiempo de ejecución y dependencia exclusiva del entorno de desarrollo *Expo Go* sin llegar a compilar un binario nativo real.

### 2.2. Formulación del Problema

#### 2.2.1. Problema General
¿Cómo diseñar, implementar y desplegar una aplicación móvil híbrida modular en React Native y Expo SDK 57 que integre interfaces adaptativas, consumo de APIs REST, persistencia local y hardware nativo sin comprometer el rendimiento, la estabilidad ni la mantenibilidad del código?

#### 2.2.2. Problemas Específicos
- ¿Cómo evitar la duplicación de código y el acoplamiento directo entre la interfaz gráfica y las APIs nativas de cámara, acelerómetro y notificaciones?
- ¿Cómo distinguir y manejar adecuadamente un permiso denegado por el usuario frente a un error de ejecución real en runtime?
- ¿Cómo prevenir el drenaje innecesario de batería cuando se utilizan sensores continuos como el acelerómetro?
- ¿Cómo compilar un archivo `.apk` autónomo listo para dispositivos Android reales fuera de Expo Go?

### 2.3. Objetivo del Proyecto

#### 2.3.1. Objetivo General
Desarrollar y desplegar la aplicación móvil híbrida **ISN'T BEHIND** aplicando arquitectura limpia en React Native (Expo SDK 57) y TypeScript estricto, integrando navegación multipatrón, servicios REST, almacenamiento persistente, periféricos nativos de hardware y compilación APK mediante EAS Build.

#### 2.3.2. Objetivos Específicos
1. Implementar una arquitectura modular de 4 capas (Presentación, Dominio/Hooks, Servicios e Infraestructura Nativa) manteniendo cada componente por debajo de las 300 líneas de código.
2. Integrar consumo de APIs REST (`fetch`) con respaldo ante fallos de red y persistencia local mediante `AsyncStorage`.
3. Incorporar cámara frontal (`expo-camera`) con flujo formal de permisos en runtime, acelerómetro (`expo-sensors`) con filtro de paso bajo para control cinemático, y notificaciones locales (`expo-notifications`) vinculadas al ciclo de vida (`AppState`).
4. Implementar un bus centralizado de auditoría (`loggerService`) con patrón Observer y política energética *Zero-Leak*.
5. Configurar el proyecto para producción (`app.json`, `eas.json`) y generar el binario `.apk` instalable mediante EAS Build.

### 2.4. Fundamentación Teórica
- **React Native (`0.86.3`):** Framework de código abierto que permite construir aplicaciones móviles nativas utilizando JavaScript/TypeScript y React, renderizando componentes nativos reales de Android e iOS.
- **Expo SDK (`57`):** Plataforma y conjunto de herramientas sobre React Native que simplifica el acceso unificado a módulos nativos (cámara, sensores, notificaciones) y automatiza compilaciones en la nube.
- **Custom Hooks:** Funciones reutilizables de React (`useDeviceTilt`, `useCameraPermissions`) que encapsulan estado y efectos secundarios, separando la lógica de negocio de la interfaz.
- **APIs REST (`fetch`):** Arquitectura de comunicación cliente-servidor basada en HTTP/JSON para consultar recursos externos de forma asíncrona.
- **AsyncStorage:** Sistema de almacenamiento clave-valor asíncrono y persistente en el dispositivo móvil para guardar configuraciones, partidas y logs de diagnóstico.
- **Sensores Móviles (`Accelerometer`):** Hardware triaxial que mide la aceleración en los ejes $X, Y, Z$ permitiendo detectar inclinación física en tiempo real.
- **Permisos en Tiempo de Ejecución:** Modelo de seguridad de Android/iOS que exige autorización explícita del usuario antes de acceder a recursos sensibles como la cámara o notificaciones.
- **Notificaciones Locales y `AppState`:** Mecanismo del sistema operativo para mostrar alertas en barra de estado programadas desde la propia aplicación según el estado activo o en segundo plano.
- **EAS Build (Expo Application Services):** Servicio de compilación en la nube de Expo que empaqueta el código JS y los módulos nativos en archivos `.apk`, `.aab` (Google Play) o `.ipa` (App Store) gestionando firmas digitales (Keystore).

---

## 3. CAPÍTULO III: MÉTODO DE DESARROLLO DEL PRODUCTO OBSERVABLE

### 3.1. Análisis de Requerimiento

#### Requerimientos Funcionales (RF)
- **RF-01 (Aviso de Prototipo):** Al iniciar, la app debe mostrar una pantalla introductoria declarando su naturaleza de prototipo académico y sus alcances.
- **RF-02 (Navegación Multipatrón):** Permitir navegar entre menú principal, expediente (Dossier con pestañas), ajustes y turno de juego mediante Stack, Drawer y Bottom Tabs.
- **RF-03 (Registro Biométrico):** Permitir al operador capturar su fotografía con la cámara frontal tras conceder permisos y reflejarla en su credencial DNI.
- **RF-04 (Inspección con Acelerómetro):** Al equipar la linterna UV, la inclinación física del teléfono debe desplazar el haz de luz sobre la mesa para revelar sellos antifraude invisibles.
- **RF-05 (Consumo REST y Persistencia):** Consultar directivas y telemetría climática externa mediante `fetch`, guardando el estado del operador y los logs en `AsyncStorage`.
- **RF-06 (Alertas por Abandono):** Detectar cuando la aplicación pasa a segundo plano durante el turno y programar una notificación local a los 5 segundos.
- **RF-07 (Auditoría en Vivo):** Proveer una consola visual dentro del Dossier que muestre logs en tiempo real filtrables por subsistema y permita simular errores controlados.

#### Requerimientos No Funcionales (RNF)
- **RNF-01 (Modularidad / Ley T5):** Ningún componente, hook o servicio debe exceder las 300 líneas de código.
- **RNF-02 (Tipado Estricto):** Uso obligatorio de TypeScript estricto sin `any` ni `@ts-ignore`.
- **RNF-03 (Eficiencia Energética / Zero-Leak):** El acelerómetro debe suscribirse solo mientras la herramienta está en mano y destruirse al enfundar o desmontar.
- **RNF-04 (Responsividad):** El escenario horizontal debe escalar proporcionalmente a partir del lienzo canónico de `1049 × 484 px`.
- **RNF-05 (Despliegue Autónomo):** El proyecto debe compilarse en un `.apk` instalable en Android sin requerir Expo Go.

### 3.2. Diseño

#### Arquitectura del Sistema
Se adoptó una **Arquitectura Limpia en 4 Capas**:
1. **Capa de Presentación (UI):** Pantallas y componentes vectoriales (`PrototypeIntroScreen`, `OperatorCameraModal`, `ShiftScreen`, `InHandToolOverlay`, `HardwareSystemLogsViewer`).
2. **Capa de Dominio (Hooks):** Lógica reactiva desacoplada (`useDeviceTilt`, `useCameraPermissions`, `useTurnEngine`, `useDrawers`).
3. **Capa de Servicios e Infraestructura:** Singletons (`loggerService` con patrón Observer, `notificationService`, `cstNetworkService`, `storageService`).
4. **Capa Nativa (Expo SDK 57):** Drivers subyacentes (`expo-camera`, `expo-sensors`, `expo-notifications`, `AsyncStorage`, `AppState`).

#### Navegación entre Pantallas
- **Stack Navigator (`App.tsx`):** `PrototypeIntro` $\rightarrow$ `MenuDrawer` $\rightarrow$ `OperatorRegistration` / `DailyIntro` / `Shift` (bloqueado en `landscape`).
- **Drawer Navigator (`MenuDrawerNavigator.tsx`):** Menú lateral institucional con acceso rápido al menú principal, Dossier y Ajustes.
- **Tab Navigator (`DossierScreen.tsx`):** Pestañas inferiores para Directivas, Anomalías y Terminal de Red / Hardware Logs.

#### Diseño Visual
Estética **retro-brutalista monocromática** inspirada en terminales CRT corporativas de los años 80-90, utilizando tonos acero oscuro, carbón, papel kraft y azul institucional C.S.T. (`#2E86C1`), evitando colores neón saturados.

### 3.3. Desarrollo
- **Configuración del entorno Expo:** Proyecto inicializado sobre Expo SDK 57 y React Native 0.86.3, validado con `npx expo-doctor` (21/21 verificaciones exitosas) incluyendo dependencias peer (`expo-asset`, `react-native-worklets`).
- **Implementación de componentes y Hooks:** `useDeviceTilt.ts` lee el acelerómetro cada `32 ms` (~30 FPS) aplicando un filtro exponencial de paso bajo ($\alpha = 0.22$) para eliminar vibraciones involuntarias de la mano.
- **Consumo de APIs externas:** `cstNetworkService.ts` consume endpoints REST (`JSONPlaceholder` y `Open-Meteo`) mediante `fetch` con manejo de errores y fallback offline.
- **Persistencia local:** `storageService.ts` y `loggerService.ts` almacenan datos del operador y las últimas 60 trazas diagnósticas en `AsyncStorage`.
- **Manejo de sensores, permisos y notificaciones:**
  - `OperatorCameraModal.tsx` gestiona `useCameraPermissions()` diferenciando estados `undetermined`, `denied` y `granted`, con botón `[ REINTENTAR PERMISO ]` y compresión `quality: 0.75`.
  - `notificationService.ts` registra el canal Android `cst-security-channel` (`AndroidImportance.HIGH`) y escucha `AppState` para programar o cancelar alertas.
- **Generación de APK con EAS Build:** Configuración de `app.json` (`package: "com.cst.isntbehind"`, `versionCode: 1`, plugins nativos de cámara y notificaciones) y `eas.json` (perfil `preview` con `buildType: "apk"`).

### 3.4. Pruebas
- **Pruebas de Integridad Estática:** Validación de tipos con TypeScript y chequeo integral de dependencias nativas con `npx expo-doctor` (21/21 aprobados).
- **Pruebas Funcionales y de Ciclo de Vida:** Verificación de permisos denegados en runtime, desmontaje limpio de listeners del acelerómetro, disparo y cancelación de notificaciones en segundo plano, y prueba en vivo de error controlado mediante el botón `[ 💥 ERROR ]` en `HardwareSystemLogsViewer.tsx`.
- **Pruebas en Dispositivo Real:** Instalación y ejecución directa del `.apk` generado por EAS Build en teléfono Android físico sin dependencia de Expo Go.

---

## 4. CAPÍTULO IV: RESULTADOS

*(En esta sección del documento final en Word se insertan las capturas reales tomadas durante la ejecución)*

- **4.1. Capturas de pantalla de la app funcionando:**
  - `[Insertar Captura: Pantalla inicial PrototypeIntroScreen]`
  - `[Insertar Captura: Menú Principal y Drawer]`
  - `[Insertar Captura: Registro Biométrico con Cámara Frontal y DNI]`
  - `[Insertar Captura: Escena Horizontal 1049×484 con Linterna UV revelando sello invisible]`
- **4.2. Ejemplo de requests / responses de la API:**
  - Petición `GET` a `Open-Meteo` / `JSONPlaceholder` desde `cstNetworkService.ts` y su visualización en `RadioBroadcastView` / `NetworkTerminalTab`.
- **4.3. Validación del almacenamiento local (`AsyncStorage`):**
  - Persistencia del carnet registrado y de las trazas diagnósticas al cerrar y reabrir la aplicación.
- **4.4. Uso de sensores (Cámara, Acelerómetro, Notificaciones):**
  - Evidencia del visor de cámara con retícula CCTV, desplazamiento del cono UV y notificación desplegada en barra de estado Android (`"⚠️ CONSORCIO STRATTON-TATE // ALERTA"`).
- **4.5. Evidencia del APK generado (`expo.dev` / instalación):**
  - `[Insertar las 4 capturas del proceso EAS Build e instalación del APK]`
  - **Enlace oficial del Build en Expo EAS:** `https://expo.dev/accounts/jrmu_ev/projects/isnt-behind/builds/f7af3b54-6897-4a73-9602-f85c9b9e9843`
  - **ID del paquete Android:** `com.cst.isntbehind` (`versionCode: 1`, Perfil `preview`).
- **4.6. Pruebas en dispositivo real:**
  - Prueba controlada de error (`ERR_HW_CALIBRATION_TIMEOUT`) demostrando retroalimentación háptica, filtro rojo en UI y registro técnico `[ERROR]` en `loggerService`.

---

## 5. CAPÍTULO V: CONCLUSIONES

1. **Arquitectura Escalable y Mantenible:** La separación en 4 capas bajo Clean Architecture y el límite estricto de 300 líneas por archivo permitieron integrar múltiples características complejas sin duplicar lógica ni generar código espagueti.
2. **Integración Nativa Significativa:** Se demostró que los recursos de hardware (cámara frontal, acelerómetro, hápticos y notificaciones locales) pueden integrarse de forma orgánica dentro de la narrativa y jugabilidad de una aplicación móvil, superando el enfoque de simples pruebas aisladas.
3. **Resiliencia y Eficiencia Energética:** La distinción formal entre permisos denegados, servicios no disponibles y excepciones en runtime (junto a la política *Zero-Leak* de destrucción inmediata de listeners y el bus `loggerService`) garantizan estabilidad y bajo consumo de batería.
4. **Dominio del Ciclo Completo de Despliegue:** La configuración de `app.json`, `eas.json` y la generación exitosa del `.apk` en Expo EAS Build validan la capacidad del equipo para llevar un proyecto desde el diseño en Figma hasta un binario instalable listo para distribución en tiendas.

---

## 6. CAPÍTULO VI: RECOMENDACIONES

1. **Integración con Backend o BaaS:** Migrar el almacenamiento local de partidas y logs hacia un servicio en la nube como **Supabase** o **Firebase Firestore/Auth** para permitir sincronización multi-dispositivo y rankings globales.
2. **Publicación Oficial en Tiendas:** Para publicar en **Google Play Store** (\$25 USD pago único), compilar en formato `.aab` usando el perfil `production` de `eas.json` (`eas build -p android --profile production`) y adjuntar una Política de Privacidad pública por el uso de cámara. Para **App Store** (\$99 USD/año), utilizar TestFlight y validar `NSCameraUsageDescription`.
3. **Mantenimiento Continuo (OTA):** Implementar `expo-updates` para distribuir correcciones de código JavaScript e interfaces *Over-The-Air* sin esperar aprobaciones de tienda ante cambios menores.
4. **Pruebas Automatizadas:** Incorporar pruebas unitarias con **Jest** y **React Native Testing Library** sobre los hooks de dominio (`useDeviceTilt`, `useTurnEngine`) para prevenir regresiones futuras.

---

## 7. REFERENCIAS BIBLIOGRÁFICAS (APA 7.ª Edición)

- Expo. (2026). *Expo SDK 57 Documentation: Camera, Sensors, Notifications and EAS Build*. https://docs.expo.dev/
- Meta Platforms, Inc. (2026). *React Native Documentation: Core Components, Native APIs and Performance*. https://reactnative.dev/
- Microsoft Corporation. (2026). *TypeScript Handbook: Strict Mode and Type Checking*. https://www.typescriptlang.org/docs/
- React Navigation. (2026). *React Navigation v7: Stack, Drawer and Tab Navigators*. https://reactnavigation.org/
- Martin, R. C. (2017). *Clean Architecture: A Craftsman's Guide to Software Structure and Design*. Prentice Hall.
- Google LLC. (2026). *Android Developers: Permissions, Notification Channels and App Bundles*. https://developer.android.com/

---

## 8. ANEXOS

- **Anexo A:** Diagramas de Arquitectura Limpia (4 capas) y Flujo Integrado de Hardware (PlantUML incluidos en `docs/06-avance-3-academic.md`).
- **Anexo B:** Fragmentos de código clave (`useDeviceTilt.ts`, `OperatorCameraModal.tsx`, `notificationService.ts`, `loggerService.ts`, `PrototypeIntroScreen.tsx`).
- **Anexo C:** Manual de Instalación y Despliegue (`README.md`, `app.json` y `eas.json`).
- **Anexo D:** Capturas del proceso de compilación del `.apk` en Expo EAS Build y ejecución en dispositivo Android físico.
