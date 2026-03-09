# Comandos Básicos de Git

## Comandos Esenciales para Empezar

### Inicializar un repositorio:
```bash
git init
```

### Clonar un repositorio:
```bash
git clone https://github.com/usuario/repositorio.git
# o con SSH
git clone git@github.com:usuario/repositorio.git
```

### Ver estado del repositorio:
```bash
git status
```

### Agregar archivos al staging area:
```bash
# Agregar archivo específico
git add archivo.txt

# Agregar todos los archivos modificados
git add .

# Agregar todos los archivos (incluyendo nuevos y modificados)
git add -A
```

### Hacer commit de los cambios:
```bash
git commit -m "Mensaje descriptivo del commit"
```

### Ver historial de commits:
```bash
git log
git log --oneline  # versión compacta
git log --graph --decorate  # con gráfico de ramas
```

## Trabajar con Ramas (Branches)

### Ver ramas existentes:
```bash
git branch
git branch -a  # incluir ramas remotas
```

### Crear nueva rama:
```bash
git branch nombre-rama
```

### Cambiar a otra rama:
```bash
git checkout nombre-rama
# o con Git 2.23+
git switch nombre-rama
```

### Crear y cambiar a nueva rama:
```bash
git checkout -b nueva-rama
# o
git switch -c nueva-rama
```

### Fusionar ramas:
```bash
# Cambiar a la rama principal
git checkout main
# o
git switch main

# Fusionar rama feature
git merge feature-rama
```

### Eliminar rama:
```bash
# Rama local
git branch -d nombre-rama

# Rama remota
git push origin --delete nombre-rama
```

## Trabajar con Repositorios Remotos

### Ver repositorios remotos:
```bash
git remote -v
```

### Agregar repositorio remoto:
```bash
git remote add origin https://github.com/usuario/repositorio.git
```

### Cambiar URL del remoto:
```bash
git remote set-url origin git@github.com:usuario/repositorio.git
```

### Hacer push de commits:
```bash
# Push de rama actual
git push

# Push específico
git push origin main

# Push de nueva rama
git push -u origin nueva-rama
```

### Hacer pull de cambios:
```bash
git pull
# equivalente a:
git fetch origin
git merge origin/main
```

### Fetch sin merge:
```bash
git fetch origin
```

## Deshacer Cambios

### Deshacer cambios en archivo no commited:
```bash
git checkout -- archivo.txt
# o con Git 2.23+
git restore archivo.txt
```

### Deshacer add (sacar del staging):
```bash
git reset HEAD archivo.txt
# o
git restore --staged archivo.txt
```

### Deshacer último commit (manteniendo cambios):
```bash
git reset --soft HEAD~1
```

### Deshacer último commit (eliminando cambios):
```bash
git reset --hard HEAD~1
```

### Crear commit para deshacer cambios:
```bash
git revert HEAD
```

## Ver Diferencias

### Ver cambios no staged:
```bash
git diff
```

### Ver cambios staged:
```bash
git diff --staged
```

### Ver diferencias entre commits:
```bash
git diff commit1 commit2
```

### Ver cambios en archivo específico:
```bash
git diff archivo.txt
```

## Stashing (Guardar cambios temporalmente)

### Guardar cambios:
```bash
git stash
```

### Ver stashes guardados:
```bash
git stash list
```

### Aplicar último stash:
```bash
git stash apply
```

### Aplicar y eliminar stash:
```bash
git stash pop
```

### Eliminar stash:
```bash
git stash drop stash@{0}
```

## Trabajo Colaborativo

### Crear pull request (en GitHub):
```bash
# Crear rama para feature
git checkout -b feature-nueva
# Hacer cambios y commits
git add .
git commit -m "Implementar nueva feature"
# Push de la rama
git push -u origin feature-nueva
# Luego crear PR en GitHub
```

### Actualizar rama con cambios del main:
```bash
git checkout main
git pull
git checkout feature-rama
git rebase main
# o
git merge main
```

### Resolver conflictos de merge:
```bash
# Después de git merge o git rebase con conflictos
# Editar archivos con conflictos
# Marcar como resueltos
git add archivo-conflicto.txt
git commit
```

## Comandos Útiles para Debugging

### Ver quién modificó cada línea:
```bash
git blame archivo.txt
```

### Buscar en historial:
```bash
git log --grep="palabra"
git log -S "código específico"
```

### Ver cambios en archivo a través del tiempo:
```bash
git log --follow -- archivo.txt
```

### Ver estadísticas de contribución:
```bash
git shortlog -sn
```

## Configuración Avanzada

### Aliases útiles:
```bash
git config --global alias.st status
git config --global alias.ci commit
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --decorate"
```

### Configurar rebase automático en pull:
```bash
git config --global pull.rebase true
```

### Ignorar archivos globalmente:
Crear ~/.gitignore_global:
```
*.log
.DS_Store
Thumbs.db
```

Configurar:
```bash
git config --global core.excludesfile ~/.gitignore_global
```

## Flujo de Trabajo Típico

1. **Empezar trabajo:**
   ```bash
   git checkout -b feature-nueva
   ```

2. **Hacer cambios:**
   ```bash
   # Editar archivos
   git add .
   git commit -m "Descripción de cambios"
   ```

3. **Mantener actualizado:**
   ```bash
   git fetch origin
   git rebase origin/main
   ```

4. **Enviar cambios:**
   ```bash
   git push -u origin feature-nueva
   ```

5. **Crear Pull Request en la plataforma (GitHub/GitLab/etc.)**

Recuerda: ¡Haz commits frecuentes con mensajes descriptivos!