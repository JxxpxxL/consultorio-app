# 🏥 Aplicación de Citas Médicas

<p align="center">
  📱 Aplicación móvil desarrollada con <b>Kotlin</b> y <b>Jetpack Compose</b> para la gestión eficiente de citas médicas.
</p>

---

## 📌 Descripción

Esta aplicación permite a los usuarios gestionar citas médicas de manera sencilla mediante un flujo intuitivo de tres pasos:

1. Ingreso de datos personales  
2. Selección de fecha y hora  
3. Confirmación y resumen de la cita  

El diseño está enfocado en la simplicidad, validación de datos y una experiencia de usuario clara.

---

## ✨ Características principales

- ✔️ Interfaz moderna con Jetpack Compose  
- ✔️ Validación en tiempo real de formularios  
- ✔️ Navegación entre pantallas con Navigation Compose  
- ✔️ Selección de fecha con DatePicker  
- ✔️ Selección de hora con TimePicker  
- ✔️ Confirmación visual de la cita  
- ✔️ Diseño limpio basado en Material 3  

---

## 🧠 Arquitectura y funcionamiento

La aplicación sigue una estructura basada en componentes reutilizables y navegación declarativa:

- **State Management:** `remember` + `mutableStateOf`  
- **Navegación:** `NavHost` + `NavController`  
- **UI:** Composables con Material 3  
- **Flujo:** Lineal y controlado por validaciones  

---

## 🗂 Estructura del proyecto

```bash
com.example.consultorio
│
├── navigation
│   └── AppNavigation.kt       # Manejo de rutas y navegación
│
├── screens
│   ├── PersonalDataScreen.kt  # Formulario inicial
│   ├── AppointmentDateTimeScreen.kt  # Selección de cita
│   └── AppointmentSummaryScreen.kt   # Resumen final
│
├── ui.theme
│   ├── Color.kt
│   ├── Theme.kt
│   └── Type.kt
│
└── MainActivity.kt            # Punto de entrada
