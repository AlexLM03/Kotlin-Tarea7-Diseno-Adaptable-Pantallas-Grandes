# Tarea 7 · Diseño adaptable para pantallas grandes (Reply)

**Curso:** Kotlin / Android
**Alumno:** AlexLM03
**App:** Reply (`com.example.reply`)
**Codelab:** [Adaptive content for large screens](https://developer.android.com/codelabs/basic-android-kotlin-compose-adaptive-content-for-large-screens?hl=es-419)

## ¿Qué hace la app?

Es un cliente de correo de ejemplo. En teléfonos muestra la lista de correos y navega a una pantalla
de detalle. En tablets y plegables aprovecha el espacio con un **diseño de lista y detalle** (dos
paneles), navegación permanente y contenido adaptado al tamaño de la ventana.

## ¿Qué se practicó?

- **Clases de tamaño de ventana** (`WindowWidthSizeClass`: Compact, Medium, Expanded).
- Navegación adaptable: barra inferior, riel lateral y panel de navegación permanente.
- Diseños canónicos de Material: **lista-detalle** (`LIST_ONLY` / `LIST_AND_DETAIL`).
- Composable `ReplyApp(windowSize = ...)` que decide la estructura según el tamaño.
- Ajustes finos del panel de detalle (`isFullScreen`) y padding por breakpoint.
- Manejo del botón *Back* con `activity.finish()` cuando no hay pantalla anterior.
- **Vistas previas** (`@Preview`) para tamaños compacto, mediano y expandido.
- **Pruebas de UI** con Compose: `createAndroidComposeRule`, `testTag`,
  `StateRestorationTester` y `emulateSavedInstanceStateRestore()`.
- Anotaciones personalizadas (`@TestCompactWidth`, `@TestMediumWidth`, `@TestExpandedWidth`) para
  ejecutar pruebas según el tamaño de pantalla.
- Persistencia del correo seleccionado ante cambios de configuración.

## Cómo ejecutar

1. Abre la carpeta en **Android Studio**.
2. Ejecuta el módulo `app`.
3. Para probar pantallas grandes, crea un emulador de tablet o usa el **modo Tablet** del emulador
   de tamaño variable.

Por consola:

```bash
./gradlew assembleDebug
./gradlew connectedDebugAndroidTest   # requiere emulador/dispositivo
```

## Estructura principal

```
app/src/main/java/com/example/reply/
├── data/                       # Correos, cuentas y datos locales
├── ui/
│   ├── ReplyApp.kt             # Decide navegación y tipo de contenido
│   ├── ReplyHomeScreen.kt      # Lista, riel, drawer y barra inferior
│   ├── ReplyHomeContent.kt     # Diseño lista-detalle
│   ├── ReplyDetailsScreen.kt   # Panel de detalle
│   ├── ReplyViewModel.kt       # Estado de selección y buzón
│   └── utils/WindowStateUtils.kt  # Tamaños y tipos de navegación
└── MainActivity.kt
app/src/androidTest/            # Pruebas de UI y de restauración de estado
```

## Idea clave para la exposición

No se crean dos apps distintas: **una sola UI** reacciona al `WindowWidthSizeClass` y cambia su
navegación y su contenido. Eso es lo que hace una app realmente adaptable.
