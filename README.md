# 🌌 Grimorio Entrópico — El Universo Decide

[![License: MIT](https://img.shields.io/badge/License-MIT-dfb15b.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-19-0284c7.svg?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5%2B-3178c6.svg?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8%20%2B%20PWA-646cff.svg?style=for-the-badge&logo=vite)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8.svg?style=for-the-badge&logo=tailwindcss)](https://tailwindcss.com/)
[![Entropy](https://img.shields.io/badge/Entropy-TRNG_%2B_CSPRNG-10b981.svg?style=for-the-badge)](https://www.random.org/)

> **«El Universo Decide — no el procesador.»**  
> Un oráculo de toma de decisiones cuántico-esotérico y laboratorio estadístico que fusiona la estética de un grimorio alquímico oscuro con **entropía física atmosférica real (TRNG)**, **generación criptográfica sin sesgo de módulo (CSPRNG)** y verificación empírica mediante pruebas de bondad de ajuste **Chi-Cuadrado ($\chi^2$)**.

Diseñado, desarrollado y mantenido por **[E. Sierra Ruiz (@sierra88-en)](https://github.com/sierra88-en)**.

---

## ✨ Características Técnicas y Funcionales

### 🪙 1. Moneda Alquímica 3D (*Sol Invictus* / *Luna Regalis*)
* **Sello de Intención:** Campo opcional para formular tu consulta (*ej. "¿Acepto la oferta?"*) antes de lanzar.
* **Física & Partículas:** Rotación 3D (`preserve-3d`) con curvas Bézier y sistema de partículas radial (*polvo de estrellas y arcos de estática*) al asentarse el veredicto.
* **Tarjeta Compartible PNG:** Genera al instante un sello visual descargable en PNG con la pregunta, el veredicto y la huella criptográfica (`seedHex` y latencia en `ms`).

### 🎲 2. Dados Poliédricos RPG 3D con Física de Colisión
* **Configuración flexible:** De 1 a 5 dados simultáneos (`d4`, `d6`, `d8`, `d10`, `d12`, `d20` y `d100`).
* **Cinemática de rebote (Framer Motion):** Los dados convergen, colisionan entre sí con deformación elástica (*squash & stretch*) y rebotan con retroalimentación táctil y acústica.
* **Desglose matemático tabular:** Suma en tiempo real y recibo criptográfico por tirada.

### 🎡 3. Ruleta Estocástica en Tonos Joya
* **Paleta Alquímica:** Gajos en tonos joya profundos (ámbar oro antiguo, esmeralda abisal, borgoña rubí, índigo astral, amatista, zafiro jade y bronce).
* **Presets y Persistencia Local:** Selector rápido (*Oráculo Sí/No*, *¿Qué cenar?*, *Números 1–6*, *Acción/Pausa*) y guardado de listas personalizadas en `localStorage`.
* **Modos duales:** Vista de disco giratorio SVG o vista de lista editable.

### 🃏 4. Tarot Entrópico (22 Arcanos Mayores)
* **Modo 1 Carta o Tirada de 3 Cartas (Pasado · Presente · Futuro):** La tirada de 3 cartas utiliza muestreo sin reemplazo (`fetchDistinctHybridEntropy`) para garantizar **3 Arcanos únicos sin repetición**.
* **Enfoque de lectura:** Interpretaciones adaptadas a *Amor*, *Proyectos* o *Espíritu*.
* **Respaldo Vectorial Infallible (`ImageWithFallback`):** Si una ilustración externa no carga o estás sin conexión, se renderiza una carta ceremonial SVG con su símbolo alquímico y numeración romana.

### 📜 5. Bitácora del Oráculo, Auditoría y Laboratorio $\chi^2$
* **Bitácora del Oráculo:** Historial local persistente (hasta 50 decisiones) con filtros por herramienta, pregunta, marca temporal y huella hexadecimal.
* **Laboratorio Chi-Cuadrado ($\chi^2$) In-App:** Ejecuta **600.000 tiradas en vivo** en lotes no bloqueantes sobre `d6`, `d20`, `Ruleta de 7 opciones` o `Moneda` para calcular frecuencias observadas vs. esperadas, estadístico $\chi^2$, grados de libertad ($df$) y $p$-valor.
* **Audio Procedural y Háptica Física:** Síntesis sonora sin archivos externos (Web Audio API) + vibración web (`navigator.vibrate`). La configuración de Capacitor es preliminar; aún no se incluye el proyecto nativo Android.
* **PWA:** Configurada con `vite-plugin-pwa` (Workbox), rutas relativas (`base: './'`), manifiesto `manifest.webmanifest` y política de privacidad (`public/privacy.html`). La compatibilidad y políticas de Google Play deben validarse antes de publicar.

---

## ⚡ Arquitectura de Aleatoriedad (TRNG + CSPRNG sin Sesgo de Módulo)

El software convencional suele depender de `Math.random()`, un generador pseudoaleatorio determinista (PRNG) no apto para imprevisibilidad criptográfica. **Grimorio Entrópico** prohíbe `Math.random()` en todas las mecánicas de decisión y opera mediante un **Motor de Entropía Híbrida** (`src/utils/entropyEngine.ts`):

```text
                 [ Solicitud de Decisión (min, max) ]
                                  │
          ┌───────────────────────┴───────────────────────┐
          ▼ (Online & Cuota disponible)                   ▼ (Offline / Timeout / Cuota agotada)
   RANDOM.ORG (TRNG)                             Kernel Local (CSPRNG)
   Ruido atmosférico físico                      window.crypto.getRandomValues()
   Timeout estricto (AbortController)            Muestreo por Rechazo en 2^32
          │                                               │
          └───────────────────────┬───────────────────────┘
                                  ▼
         [ Entrega Veredicto + Huella seedHex + Fuente Etiquetada ]
```

### 1. Resiliencia y No Reutilización (*Anti-Stale Failover*)
* Si RANDOM.ORG supera el tiempo límite (`AbortController`), devuelve error HTTP `429`/`503` o el dispositivo está sin conexión (`navigator.onLine === false`), el motor activa una ventana de enfriamiento y conmuta al instante a `getLocalCsprngInteger(min, max)`.
* **Nunca se reutiliza un valor en caché ni un resultado previo**: cada tirada solicita entropía fresca del sistema operativo (`/dev/urandom` / `BCryptGenRandom` vía `window.crypto.getRandomValues`).
* La interfaz etiqueta con transparencia el origen real de cada resultado (`RANDOM_ORG_ATMOSPHERIC` vs. `CSPRNG_KERNEL_LOCAL`).

### 2. Eliminación del Sesgo de Módulo (*Rejection Sampling*)
Mapear un entero de 32 bits directamente mediante `randomVal % range` introduce sesgo matemático cuando $2^{32} = 4\,294\,967\,296$ no es divisible exactamente entre `range` (por ejemplo, para un dado de 6 caras, $2^{32} \bmod 6 = 4$, lo que favorece ligeramente las caras `1, 2, 3, 4`).

`getLocalCsprngInteger` implementa **muestreo por rechazo estricto**:

$$\text{limit} = 2^{32} - \left(2^{32} \bmod \text{range}\right)$$

```typescript
const totalStates = 0x100000000; // 2^32 estados exactos
const limit = totalStates - (totalStates % range);
do {
  cryptoObj.getRandomValues(buffer);
  randomValue = buffer[0];
} while (randomValue >= limit); // Descarta la cola asimétrica
return min + (randomValue % range);
```

De este modo, cada resultado del intervalo cerrado `[min, max]` posee exactamente la misma cantidad de representaciones equiprobables en el espacio de 32 bits.

### 3. Verificación Estadística Reproducible (CLI)
Puedes auditar directamente la función real de producción (`getLocalCsprngInteger`) ejecutando **600.000 tiradas** desde la terminal:

```bash
npx tsx scripts/verify-entropy-bias.ts
```

> **Nota metodológica (NIST SP 800-22):** Las pruebas $\chi^2$ verifican la ausencia de sesgos o asimetrías detectables en la muestra analizada, garantizando que la capa de mapeo de software no degrada la uniformidad del generador subyacente.

---

## 🛠️ Stack Tecnológico

* **Frontend:** React 19 · TypeScript · Tailwind CSS 4
* **Animaciones y Física:** Framer Motion (`motion`) · Lucide React
* **Empaquetado y Offline:** Vite 8 · `vite-plugin-pwa` (Workbox)
* **Móvil Nativo:** Capacitor Android (`com.sierra88.grimorioentropico`)
* **Entropía Externa:** RANDOM.ORG HTTP API

---

## Instalación, ejecución y build reproducible

### Requisitos

- Git.
- Node.js **22.12 o superior** (o 20.19 o superior) y npm. Vite 8 no admite Node 18.
- No se requieren claves API ni variables de entorno para arrancar la aplicación. El archivo `.env.example` se conserva como referencia y no contiene secretos.

### Descargar e iniciar

```bash
git clone https://github.com/sierra88-en/grimorio-entropico.git
cd grimorio-entropico
npm ci
npm run dev
```

Abre <http://localhost:3000>. Para detener el servidor, pulsa `Ctrl+C`. En la terminal, `npm run lint` comprueba los tipos de TypeScript y `npm run build` genera la versión de producción en `dist/`.

El proyecto conserva `bun.lock` histórico, incompatible con Bun actual. Para ofrecer una instalación estable con npm se incluye `package-lock.json`; `.npmrc` registra `legacy-peer-deps=true`, necesario por una incompatibilidad declarada entre el peer opcional de esbuild exigido por Vite 8 y la versión de esbuild fijada en `package.json`. No uses `npm install` para despliegues limpios: usa `npm ci` y no elimines ni regeneres el lockfile inadvertidamente.

### Verificar el build y preparar un paquete web

```bash
npm ci
npm run lint
npm run build
npm run preview
```

`npm run preview` permite probar localmente el contenido compilado (Vite mostrará la URL). El artefacto publicable está en `dist/`; para una copia comprimida reproducible desde Bash:

```bash
tar -czf grimorio-entropico-dist.tar.gz -C dist .
```

Para reproducir una release, parte de una revisión concreta (`git checkout <tag-o-commit>`), usa la versión de Node indicada, ejecuta `npm ci`, `npm run lint` y `npm run build`, y publica el contenido de `dist/` junto con el identificador del commit. El build no cambia la lógica del producto.

### Estado de Android / Google Play

Este repositorio **todavía no está listo para generar una APK/AAB nativa**: aunque existe `capacitor.config.json` y un script de iconos, no están declaradas las dependencias de Capacitor ni existe el directorio `android/`. El build actual entrega una aplicación web/PWA. Para Google Play habrá que preparar y probar el wrapper nativo, revisar permisos, política de privacidad y cumplimiento de Play, y firmar el AAB; no se deben seguir los comandos `npx cap add/sync/open` hasta que se configure esa plataforma de forma explícita. La publicación en Play Console requiere además cuenta de desarrollador y sus verificaciones correspondientes.

### Variables de entorno

No se encontraron referencias en el código de ejecución que requieran `GEMINI_API_KEY` o `APP_URL`; esos valores presentes anteriormente en `.env.example` eran marcadores de otra plantilla, no requisitos de esta app. La integración con RANDOM.ORG se intenta sin clave desde el cliente; el proxy `/api/random-org` está configurado por Vite para desarrollo local y no constituye por sí solo un proxy de producción. Si RANDOM.ORG no está disponible, la aplicación dispone del fallback CSPRNG descrito arriba.

---

## 📁 Estructura Principal del Proyecto

```text
grimorio-entropico/
├── public/
│   ├── icon.svg / pwa-*.png     # Iconos PWA, iOS y máscara adaptable
│   ├── manifest.json            # Manifiesto PWA con rutas relativas
│   └── privacy.html             # Política de Privacidad lista para GitHub Pages / Play Store
├── scripts/
│   ├── verify-entropy-bias.ts   # Auditoría estadística Chi-Cuadrado (600k tiradas)
│   └── setup-android-icons.sh   # Despliegue de Adaptive Icons en res/mipmap-*
├── src/
│   ├── components/              # Modales de Auditoría, Bitácora, Tarjeta PNG, Pro y Benchmark χ²
│   ├── data/tarotData.ts        # 22 Arcanos Mayores con interpretaciones por intención
│   ├── hooks/usePWAInstall.ts   # Hook nativo de instalación PWA
│   ├── utils/
│   │   ├── entropyEngine.ts     # Motor híbrido TRNG + CSPRNG con rechazo y modo offline
│   │   ├── audio.ts             # Sintetizador acústico Web Audio API
│   │   ├── haptics.ts           # Motor háptico Web Vibration / Capacitor
│   │   ├── oracleHistory.ts     # Persistencia local de Bitácora y Presets
│   │   └── billingArchitecture.ts # Base preparada para Google Play Billing (v1.1)
│   └── App.tsx
├── capacitor.config.json        # Configuración Capacitor Android (El Universo Decide)
└── vite.config.ts               # Configuración Vite + Workbox PWA (base: './')
```

---

## 👤 Autor y Créditos

* **Autor Principal:** **E. Sierra Ruiz** — [@sierra88-en](https://github.com/sierra88-en)
* **Especialidad:** *Data & Entropy Developer* · Análisis cuantitativo, aleatoriedad física real (TRNG) y ciberseguridad.
* **Apoyo al desarrollo:** Si este laboratorio te resulta útil, puedes apoyar el proyecto a través de GitHub Sponsors / perfil en [github.com/sierra88-en](https://github.com/sierra88-en) o en [Buy Me a Coffee](https://buymeacoffee.com/sierra88).

---

## 📜 Licencia

Este proyecto se distribuye bajo la **Licencia MIT**. Consulta el texto íntegro a continuación:

```text
MIT License

Copyright (c) 2026 E. Sierra Ruiz

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
