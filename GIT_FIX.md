# 🔧 Solución: Git Instalado pero No Reconocido

## Problema
PowerShell no reconoce el comando `git` aunque esté instalado.

## Solución 1: Reiniciar Terminal (MÁS RÁPIDO)
1. Cierra TODAS las ventanas de PowerShell, CMD o Terminal
2. Abre una NUEVA ventana de PowerShell como Administrador
3. Prueba: `git --version`
4. Si funciona, continúa con los comandos de Git

---

## Solución 2: Agregar Git al PATH Manualmente

### Paso 1: Encontrar la ruta de Git
La ruta típica es una de estas:
- `C:\Program Files\Git\cmd`
- `C:\Program Files (x86)\Git\cmd`

Verifica que exista yendo a esa carpeta en el Explorador de Windows.

### Paso 2: Agregar al PATH del Sistema

#### Método Visual (Recomendado):
1. Presiona `Win + R`
2. Escribe: `sysdm.cpl` y presiona Enter
3. Ve a la pestaña **"Opciones avanzadas"**
4. Haz clic en **"Variables de entorno"**
5. En "Variables del sistema", busca **Path** y haz doble clic
6. Haz clic en **"Nuevo"**
7. Agrega: `C:\Program Files\Git\cmd`
8. Haz clic en **"Aceptar"** en todas las ventanas
9. **Reinicia PowerShell**
10. Prueba: `git --version`

#### Método PowerShell (Avanzado):
Ejecuta PowerShell como Administrador y corre:

```powershell
# Agregar Git al PATH permanentemente
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\Program Files\Git\cmd", "Machine")
```

Luego reinicia PowerShell.

---

## Solución 3: Usar Git Bash (Alternativa)

Si Git está instalado, también tienes **Git Bash**:

1. Busca "Git Bash" en el menú de inicio
2. Ábrelo
3. Navega a tu proyecto:
   ```bash
   cd /c/Users/USUARIO/shop-senati
   ```
4. Ahora puedes usar todos los comandos de Git

---

## Solución 4: Reinstalar Git (Última Opción)

1. Descarga Git desde: https://git-scm.com/download/win
2. Durante la instalación, asegúrate de seleccionar:
   - ✅ "Git from the command line and also from 3rd-party software"
   - ✅ "Use Windows' default console window"
3. Completa la instalación
4. Reinicia tu computadora
5. Abre PowerShell y prueba: `git --version`

---

## Verificar que Funciona

Después de aplicar cualquier solución, ejecuta:

```bash
git --version
```

Deberías ver algo como:
```
git version 2.43.0.windows.1
```

---

## Comandos para Subir a GitHub (Una vez que Git funcione)

```bash
# 1. Ir a la carpeta del proyecto
cd C:\Users\USUARIO\shop-senati

# 2. Inicializar Git
git init

# 3. Agregar todos los archivos
git add .

# 4. Hacer el primer commit
git commit -m "Initial commit: Artesanías Senati E-commerce"

# 5. Conectar con GitHub (reemplaza TU-USUARIO)
git remote add origin https://github.com/TU-USUARIO/Shop-Repositorio.git

# 6. Cambiar a rama main
git branch -M main

# 7. Subir el código
git push -u origin main
```

---

## ¿Cuál Solución Usar?

1. **Prueba primero**: Solución 1 (Reiniciar Terminal)
2. **Si no funciona**: Solución 2 (Agregar al PATH)
3. **Si prefieres interfaz gráfica**: Usa Git Bash (Solución 3)
4. **Si nada funciona**: Reinstala Git (Solución 4)

---

## Alternativa: GitHub Desktop (Sin necesidad de comandos)

Si prefieres no usar la terminal:

1. Descarga GitHub Desktop: https://desktop.github.com/
2. Instala y abre la aplicación
3. Inicia sesión con tu cuenta de GitHub
4. File → Add Local Repository → Selecciona `C:\Users\USUARIO\shop-senati`
5. Haz clic en "Publish repository"
6. Nombre: **Shop-Repositorio**
7. ¡Listo!

Esta es la forma más fácil si no quieres lidiar con la terminal.
