# React Native Tools (2026 Guide)

Guía completa del stack moderno para desarrollar apps con React Native en 2026.

---

## 🧠 Core del Proyecto

* **React Native** → Base para desarrollo mobile cross-platform
* **Expo** → Simplifica setup, APIs nativas y despliegue
* **TypeScript** → Tipado estático para escalabilidad
* **Expo Router** → Routing basado en archivos

---

## 🤖 IDEs con IA

* VS Code + GitHub Copilot
* Cursor (AI-first IDE)
* WebStorm con AI Assistant

💡 Recomendación: Cursor + extensiones de React Native para máxima productividad.

---

## 🔄 Manejo de Estado

### Estado local

* Zustand → Simple, minimalista y escalable

### Estado de servidor

* TanStack Query → Fetching, caching y sincronización

💡 Combo ideal: Zustand + TanStack Query

---

## 💾 Almacenamiento Local

* SQLite → Base de datos local robusta
* Drizzle ORM → Tipado sobre SQLite
* MMKV → Key-value storage ultra rápido

💡 Uso recomendado:

* MMKV → Configuración / tokens
* SQLite + Drizzle → Datos complejos

---

## 🎨 UI Libraries Esenciales

### Listas

* FlashList (Shopify)

### Formularios

* React Hook Form + Zod

### Animaciones

* Reanimated
* Moti

### Gestos

* React Native Gesture Handler

### Iconos

* Expo Vector Icons

---

## 🎨 Styling Moderno

* StyleSheet → Base nativa
* UniStyles → Theming avanzado
* Uniwind (Tailwind para RN)
* Expo UI → Componentes modernos

💡 Recomendación: Uniwind + UniStyles

---

## 🚀 Infraestructura

* Expo Application Services (EAS)

  * Build
  * Submit
  * Updates (OTA)

---

## 🔐 Producción

### Autenticación

* Supabase Auth
* Clerk

### Monitoreo

* Sentry

### Analítica

* PostHog
* Firebase Analytics

---

## ⚙️ Backend Moderno

### Opciones principales

* Supabase → Backend completo (DB + Auth + Storage)
* InstantDB → Realtime + sync simple
* Expo API Routes → Backend dentro del proyecto

💡 Elección:

* MVP rápido → Supabase
* App realtime → InstantDB
* Full control → API Routes

---

## 🧩 Stack Recomendado (2026)

```bash
Expo + TypeScript + Expo Router
Zustand + TanStack Query
SQLite + Drizzle + MMKV
Uniwind + UniStyles
Reanimated + Gesture Handler
EAS
Supabase
Sentry + PostHog
```

---

## 📌 Tips Finales

* Priorizá performance desde el inicio (FlashList, MMKV)
* Separá estado local vs remoto
* Usá OTA updates con EAS para iterar rápido
* Mantené tipado fuerte con TypeScript + Zod

---

## 🔗 Recursos

* [https://expo.dev](https://expo.dev)
* [https://tanstack.com/query](https://tanstack.com/query)
* [https://zustand-demo.pmnd.rs](https://zustand-demo.pmnd.rs)
* [https://supabase.com](https://supabase.com)
* [https://docs.expo.dev](https://docs.expo.dev)

---

🚀 Listo para construir apps modernas en React Native en 2026.
