# 🚀 Guía Rápida para Subir a GitHub

## ⚠️ ANTES DE EMPEZAR

### 1. Crea el repositorio en GitHub
1. Ve a: https://github.com/new
2. Nombre del repositorio: `Shop-Repositorio`
3. Descripción: `E-commerce premium de artesanías peruanas`
4. **NO marques** "Add a README file"
5. Haz clic en "Create repository"

### 2. Crea un Personal Access Token
1. Ve a: https://github.com/settings/tokens
2. Haz clic en "Generate new token" → "Generate new token (classic)"
3. Nombre: `Shop-Senati`
4. Marca el checkbox: ✅ `repo`
5. Haz clic en "Generate token"
6. **COPIA EL TOKEN** (solo se muestra una vez)
7. Guárdalo en un lugar seguro

---

## 📋 OPCIÓN 1: Usar el Script Automático (MÁS FÁCIL)

### Paso 1: Abre Git Bash
1. Presiona `Win`
2. Escribe: `Git Bash`
3. Abre Git Bash

### Paso 2: Ve a la carpeta del proyecto
```bash
cd /c/Users/USUARIO/shop-senati
```

### Paso 3: Ejecuta el script
```bash
bash push-to-github.sh
```

### Paso 4: Ingresa tus credenciales cuando te las pida
- **Usuario**: `JGSaMueLrm`
- **Contraseña**: Pega tu Personal Access Token (el que copiaste antes)

¡Listo! Tu proyecto estará en: https://github.com/JGSaMueLrm/Shop-Repositorio

---

## 📋 OPCIÓN 2: Comandos Manuales (Paso a Paso)

Si prefieres hacerlo manualmente, copia y pega estos comandos uno por uno en Git Bash:

```bash
# 1. Ir a la carpeta del proyecto
cd /c/Users/USUARIO/shop-senati

# 2. Configurar Git
git config --global user.name "JGSaMueLrm"
git config --global user.email "1559447@senati.pe"

# 3. Inicializar Git
git init

# 4. Agregar todos los archivos
git add .

# 5. Hacer el primer commit
git commit -m "Initial commit: Artesanías Senati E-commerce Premium"

# 6. Conectar con GitHub
git remote add origin https://github.com/JGSaMueLrm/Shop-Repositorio.git

# 7. Cambiar a rama main
git branch -M main

# 8. Subir el código
git push -u origin main
```

Cuando te pida credenciales:
- **Usuario**: `JGSaMueLrm`
- **Contraseña**: Tu Personal Access Token

---

## ✅ Verificación

Una vez completado, tu proyecto estará disponible en:
```
https://github.com/JGSaMueLrm/Shop-Repositorio
```

---

## 🔄 Comandos para Futuras Actualizaciones

Cuando hagas cambios en el futuro:

```bash
# 1. Ver qué cambió
git status

# 2. Agregar cambios
git add .

# 3. Hacer commit
git commit -m "Descripción de los cambios"

# 4. Subir a GitHub
git push
```

---

## ❓ Problemas Comunes

### "remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/JGSaMueLrm/Shop-Repositorio.git
```

### "Authentication failed"
- Asegúrate de usar el Personal Access Token, NO tu contraseña de GitHub

### "Repository not found"
- Verifica que hayas creado el repositorio en GitHub primero
- Verifica que el nombre sea exactamente: `Shop-Repositorio`

---

## 🎯 Recomendación

**Usa la OPCIÓN 1** (el script automático). Es más rápido y menos propenso a errores.
