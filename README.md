# Affirmations 🌅 — Lista desplazable e ícono de app (Jetpack Compose)

App de la ruta de aprendizaje **"Crea una lista desplazable"** (Android Basics with Compose · Unidad 3 · Ruta 2).

Un solo proyecto que cubre **dos** ejercicios, porque el segundo es continuación del primero:

1. **Cómo agregar una lista desplazable**
   https://developer.android.com/codelabs/basic-android-kotlin-compose-training-add-scrollable-list
2. **Cómo cambiar el ícono de la app**
   https://developer.android.com/codelabs/basic-android-kotlin-compose-training-change-app-icon

## ¿Qué hace la app?

Muestra una lista desplazable de afirmaciones (mensajes motivacionales), cada una con
una imagen y un texto, dentro de tarjetas de Material 3.

### Lista desplazable (codelab 1)
- Lista con `LazyColumn` que recorre los datos con `items(...)`.
- Cada elemento es una `AffirmationCard` (`Card`) con imagen (`Image`) y texto (`Text`).
- Modelo de datos `Affirmation` y origen de datos `Datasource` con 10 afirmaciones.

### Ícono de la app (codelab 2)
- Íconos de launcher **adaptables** (`ic_launcher` / `ic_launcher_round`) en
  `mipmap-anydpi-v26/` más las densidades `mdpi` … `xxxhdpi`.
- Capas de primer plano y fondo (`ic_launcher_foreground` / `ic_launcher_background`).

## Cómo ejecutar

1. Abrir la carpeta del proyecto en **Android Studio**.
2. Dejar que Gradle sincronice.
3. Ejecutar en un emulador o dispositivo (minSdk 24).

## Estructura principal

```
app/src/main/java/com/example/affirmations/
├── MainActivity.kt          # UI: LazyColumn + AffirmationCard
├── data/Datasource.kt       # lista de afirmaciones
├── model/Affirmation.kt     # data class Affirmation
└── ui/theme/                # Color, Theme
app/src/main/res/
├── drawable/                # image1..image10
└── mipmap-*/                # iconos del launcher (ejercicio 2)
```

---
Codigo base y assets: Android Open Source Project (Apache License 2.0). Ver `LICENSE`.
