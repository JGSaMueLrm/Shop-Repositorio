# 🚀 Guía para Subir el Proyecto a GitHub

## Opción 1: Usando Git (Línea de Comandos)

### Paso 1: Instalar Git
1. Descarga Git desde: https://git-scm.com/download/win
2. Ejecuta el instalador y sigue las instrucciones (deja las opciones por defecto)
3. Reinicia tu terminal/PowerShell después de la instalación

### Paso 2: Verificar la instalación
```bash
git --version
```

### Paso 3: Configurar Git (solo la primera vez)
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-email@ejemplo.com"
```

### Paso 4: Crear el repositorio en GitHub
1. Ve a https://github.com
2. Haz clic en el botón "+" (arriba a la derecha) → "New repository"
3. Nombre del repositorio: **Shop-Repositorio**
4. Descripción: "E-commerce premium de artesanías peruanas"
5. Selecciona "Public" o "Private"
6. **NO marques** "Add a README file" (ya lo tienes)
7. Haz clic en "Create repository"

### Paso 5: Inicializar Git en tu proyecto
Abre PowerShell o CMD en la carpeta del proyecto y ejecuta:

```bash
cd C:\Users\USUARIO\shop-senati
git init
```

### Paso 6: Crear archivo .gitignore
Ya está creado en tu proyecto. Verifica que contenga:
```
node_modules
dist
.env
.DS_Store
```

### Paso 7: Agregar todos los archivos
```bash
git add .
```

### Paso 8: Hacer el primer commit
```bash
git commit -m "Initial commit: Artesanías Senati - E-commerce Premium"
```

### Paso 9: Conectar con tu repositorio de GitHub
Reemplaza `TU-USUARIO` con tu nombre de usuario de GitHub:

```bash
git remote add origin https://github.com/TU-USUARIO/Shop-Repositorio.git
git branch -M main
```

### Paso 10: Subir el código
```bash
git push -u origin main
```

Si te pide autenticación:
- Usuario: tu nombre de usuario de GitHub
- Contraseña: usa un **Personal Access Token** (no tu contraseña)
  - Genera uno en: https://github.com/settings/tokens
  - Permisos necesarios: `repo`

---

## Opción 2: Usando GitHub Desktop (Más Fácil)

### Paso 1: Descargar GitHub Desktop
1. Ve a: https://desktop.github.com/
2. Descarga e instala GitHub Desktop
3. Inicia sesión con tu cuenta de GitHub

### Paso 2: Agregar tu proyecto
1. Abre GitHub Desktop
2. File → Add Local Repository
3. Selecciona la carpeta: `C:\Users\USUARIO\shop-senati`
4. Si dice "This directory does not appear to be a Git repository", haz clic en "create a repository"

### Paso 3: Hacer el primer commit
1. Verás todos los archivos en la lista de cambios
2. En el campo "Summary", escribe: "Initial commit: Artesanías Senati"
3. Haz clic en "Commit to main"

### Paso 4: Publicar en GitHub
1. Haz clic en "Publish repository"
2. Nombre: **Shop-Repositorio**
3. Descripción: "E-commerce premium de artesanías peruanas"
4. Desmarca "Keep this code private" si quieres que sea público
5. Haz clic en "Publish Repository"

¡Listo! Tu proyecto estará en GitHub.

---

## Opción 3: Subida Manual (Sin Git)

### Paso 1: Crear el repositorio en GitHub
1. Ve a https://github.com
2. Crea un nuevo repositorio llamado **Shop-Repositorio**
3. Marca "Add a README file"

### Paso 2: Subir archivos
1. En la página del repositorio, haz clic en "Add file" → "Upload files"
2. Arrastra TODA la carpeta `shop-senati` (excepto `node_modules`)
3. Escribe un mensaje de commit
4. Haz clic en "Commit changes"

**Nota**: Esta opción no es ideal porque perderás el historial de Git.

---

## 📋 Archivos a Excluir (ya configurado en .gitignore)

Asegúrate de NO subir:
- ❌ `node_modules/` (muy pesado, se instala con `npm install`)
- ❌ `dist/` (se genera con `npm run build`)
- ❌ `.env` (si tienes variables de entorno)
- ❌ `.DS_Store` (archivos de sistema Mac)

---

## 🔄 Comandos Git Útiles para el Futuro

### Ver estado de los archivos
```bash
git status
```

### Agregar cambios
```bash
git add .                    # Todos los archivos
git add archivo.js           # Un archivo específico
```

### Hacer commit
```bash
git commit -m "Descripción del cambio"
```

### Subir cambios
```bash
git push
```

### Descargar cambios
```bash
git pull
```

### Ver historial
```bash
git log --oneline
```

---

## 🌐 URL de tu Repositorio

Una vez creado, tu repositorio estará en:
```
https://github.com/TU-USUARIO/Shop-Repositorio
```

---

## 🎯 Recomendación

**Usa la Opción 2 (GitHub Desktop)** si eres nuevo en Git. Es la más visual y fácil de usar.

**Usa la Opción 1 (Git CLI)** si quieres aprender los comandos de Git y tener más control.

---

## ❓ Problemas Comunes

### "Authentication failed"
- Usa un Personal Access Token en lugar de tu contraseña
- Genera uno en: https://github.com/settings/tokens

### "Permission denied"
- Verifica que el nombre del repositorio sea correcto
- Asegúrate de tener permisos en el repositorio

### "Large files"
- GitHub tiene un límite de 100MB por archivo
- Si tienes archivos grandes, usa Git LFS

---

¿Necesitas ayuda con algún paso específico?
