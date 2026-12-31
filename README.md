# Consultas Médicas

Aplicación Android de consultas médicas remotas. Se compila en dos variantes, `baseline` y `optimized`, para comparar el efecto de cada mejora de rendimiento. Proyecto académico de IPCHILE, hecho con Kotlin y Jetpack Compose.

Los pacientes, médicos y consultas son ficticios.

## Pantallas

- **Historial clínico:** 220 consultas guardadas en el teléfono, con la foto de cada médico.
- **Videoconsulta:** llamada WebRTC de prueba, con cámara y micrófono, entre dos conexiones del mismo teléfono.
- **Clínicas cercanas:** mapa y distancia a once centros de salud de Santiago, Coquimbo y La Serena.

## Qué cambia entre variantes

| Parte | `baseline` | `optimized` |
|---|---|---|
| Historial | Carga los 220 registros juntos | Páginas de 20 con Paging 3 |
| Fotos | JPG de unos 2,4 MB, sin caché | WebP de 70 a 200 KB, con caché |
| Ubicación | GPS de alta precisión cada 2 s | Precisión equilibrada cada 30 s |
| Videoconsulta | Se prepara en el hilo principal | Se prepara en `Dispatchers.Default` |

Las mediciones están pendientes: [RESULTADOS_METRICAS.csv](RESULTADOS_METRICAS.csv) tiene los escenarios definidos, sin valores todavía. Las guías explican cómo tomarlas:

- [Red e imágenes](GUIA_NETWORK_INSPECTOR.md)
- [Ubicación y energía](GUIA_UBICACION_ENERGIA.md)
- [CPU en la videoconsulta](GUIA_CPU_WEBRTC.md)

## Ejecutar

Necesitas Android Studio 2025.3.4, el SDK 36.1 y Node.js para servir las fotos. Funciona desde Android 7.0.

1. Abre la carpeta del repositorio en Android Studio y espera la sincronización de Gradle.
2. En **Build Variants**, elige `baselineDebug` o `optimizedDebug`.
3. Inicia el servidor de fotos:

   ```bash
   node scripts/image_server.js
   ```

4. Pulsa **Run**. En un teléfono conectado por USB, ejecuta antes `adb reverse tcp:8085 tcp:8085`.

Para compilar ambas variantes desde PowerShell:

```powershell
$env:JAVA_HOME = 'C:\Program Files\Android\Android Studio\jbr'
.\gradlew.bat assembleBaselineDebug assembleOptimizedDebug
```

Los APK quedan en `app\build\outputs\apk\`. Las dos variantes se pueden instalar a la vez.

## Pruebas

```powershell
.\gradlew.bat testBaselineDebugUnitTest
```

Cubren los datos ficticios, el cálculo de distancias y los estados de la videoconsulta. La prueba de la base de datos necesita un emulador: `.\gradlew.bat connectedBaselineDebugAndroidTest`.

## Tecnologías

Room y Paging 3 para el historial, Coil para las fotos, Google Play Services Location y Leaflet para el mapa, y Stream WebRTC para la videoconsulta.

El proyecto usa el BOM de Compose 2025.12.01 porque las versiones 2026 exigen el SDK 37.
