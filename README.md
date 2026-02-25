# ☕ Café Lote 32 — Landing Page

Página web oficial de **Café Lote 32**, café gourmet de Chinchiná, Caldas.

---

## 🚀 Cómo desplegar en GitHub Pages (paso a paso)

### Paso 1 — Editá el número de WhatsApp

Antes de subir, abrí `index.html` y buscá esta línea:

```html
href="https://wa.me/573XXXXXXXXXX?text=...
```

Reemplazá `573XXXXXXXXXX` con el número de WhatsApp del papá en formato internacional:
- Colombia → `57` + número sin el cero inicial
- Ejemplo: si el número es `315 123 4567` → ponés `573151234567`

---

### Paso 2 — Subir a GitHub

1. Entrá a [github.com](https://github.com) e iniciá sesión (o creá una cuenta gratis)
2. Hacé click en **"New repository"** (botón verde arriba a la derecha)
3. Nombre del repositorio: `cafelote32` (o el que quieras)
4. Marcá como **Public** ✅
5. NO marques "Add a README file"
6. Click en **"Create repository"**

---

### Paso 3 — Subir los archivos

En la página del nuevo repositorio vacío, hacé click en **"uploading an existing file"** y arrastrá todos estos archivos/carpetas:

```
index.html
style.css
.github/
  workflows/
    deploy.yml
```

> ⚠️ **Importante:** La carpeta `.github` puede estar oculta en tu computador (empieza con punto). Si no la ves, activá "mostrar archivos ocultos" en el explorador de archivos.

Escribí un mensaje de commit (ej: `"Primer deploy de Café Lote 32"`) y hacé click en **"Commit changes"**.

---

### Paso 4 — Activar GitHub Pages

1. En tu repositorio, andá a **Settings** (⚙️ arriba a la derecha)
2. En el menú izquierdo, click en **"Pages"**
3. En "Source", seleccioná **"GitHub Actions"**
4. ¡Listo! GitHub va a empezar a desplegar el sitio automáticamente.

---

### Paso 5 — Ver el resultado

En 2-3 minutos, tu sitio va a estar en:

```
https://TU-USUARIO.github.io/cafelote32/
```

(Reemplazá `TU-USUARIO` con tu usuario de GitHub)

Para verificar que el deploy funcionó, andá a la pestaña **"Actions"** en tu repositorio y vas a ver el workflow ejecutándose con una ✅ verde cuando termine.

---

## ✏️ Cómo actualizar el sitio después

Cualquier cambio que hagas y subas a la rama `main` se despliega automáticamente.

Para actualizar un archivo:
1. Abrí el archivo en GitHub (click en el nombre del archivo)
2. Click en el ícono del lápiz ✏️
3. Hacé los cambios
4. Click en **"Commit changes"**
5. En ~2 minutos el sitio se actualiza

---

## 📁 Estructura del proyecto

```
cafelote32/
├── index.html          ← La página completa
├── style.css           ← Los estilos y diseño
├── README.md           ← Este archivo
└── .github/
    └── workflows/
        └── deploy.yml  ← El robot que despliega automáticamente
```

---

## 🔧 Personalización rápida

| Qué cambiar | Dónde está en index.html |
|---|---|
| Número de WhatsApp | Buscar `wa.me/573XXXXXXXXXX` |
| Precio de la bolsa | Buscar `$35.000 COP` |
| Frase de Jorge | Buscar `Tostado artesanal, bolsa a bolsa` |
| Instagram | Buscar `@cafelote32` |

---

## 🆘 Problemas comunes

**"No veo la carpeta .github"**
→ En Windows: Abrí el Explorador de Archivos → Ver → Elementos ocultos ✅

**"El sitio dice 404"**
→ Esperá 3-5 minutos y recargá. Si sigue, verificá que en Settings > Pages esté seleccionado "GitHub Actions".

**"El workflow falla (X roja)"**
→ Fijate que el repositorio sea Public, no Private.

---

**¿Dudas?** Escribile a Juan por Telegram y él te ayuda.
