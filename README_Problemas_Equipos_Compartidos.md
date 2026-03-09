# Problemas en Equipos Compartidos y Soluciones

## Problemas Comunes en Equipos Compartidos

### 1. Configuración de Git de Otro Usuario

**Síntomas:**
- Commits aparecen con nombre/email incorrecto
- Error de autenticación al hacer push/pull
- "Permission denied" al acceder a repositorios

**Solución:**
```bash
# Ver configuración actual
git config --global --list

# Cambiar a tu configuración
git config --global user.name "Tu Nombre Real"
git config --global user.email "tu.email@real.com"

# Verificar cambios
git config --global user.name
git config --global user.email
```

### 2. Credenciales Almacenadas de Otro Usuario

**Síntomas:**
- Git usa credenciales de otra persona automáticamente
- No pide credenciales pero falla la autenticación

**Solución:**
```bash
# Limpiar credenciales almacenadas
git config --global --unset credential.helper
rm -f ~/.git-credentials

# Para SSH
ssh-add -D  # Limpiar todas las claves SSH
ssh-add ~/.ssh/id_ed25519  # Agregar tu clave
```

### 3. Claves SSH de Múltiples Usuarios

**Síntomas:**
- Confusión sobre qué clave usar para qué repositorio
- Error "Permission denied (publickey)"

**Solución - Configurar múltiples identidades SSH:**

1. **Crear claves separadas:**
   ```bash
   # Para cuenta personal
   ssh-keygen -t ed25519 -C "personal@email.com" -f ~/.ssh/id_ed25519_personal

   # Para cuenta de trabajo
   ssh-keygen -t ed25519 -C "trabajo@email.com" -f ~/.ssh/id_ed25519_trabajo
   ```

2. **Crear archivo ~/.ssh/config:**
   ```
   # GitHub Personal
   Host github-personal
       HostName github.com
       User git
       IdentityFile ~/.ssh/id_ed25519_personal

   # GitHub Trabajo
   Host github-trabajo
       HostName github.com
       User git
       IdentityFile ~/.ssh/id_ed25519_trabajo

   # GitLab
   Host gitlab.com
       HostName gitlab.com
       User git
       IdentityFile ~/.ssh/id_ed25519_gitlab
   ```

3. **Agregar claves al agente:**
   ```bash
   ssh-add ~/.ssh/id_ed25519_personal
   ssh-add ~/.ssh/id_ed25519_trabajo
   ```

4. **Clonar usando hosts específicos:**
   ```bash
   git clone git@github-personal:usuario/repo-personal.git
   git clone git@github-trabajo:usuario/repo-trabajo.git
   ```

### 4. Configuración de Git por Proyecto

**Para repositorios de diferentes cuentas en el mismo equipo:**

1. **Configuración condicional en ~/.gitconfig:**
   ```
   [user]
       name = Tu Nombre Predeterminado
       email = default@email.com

   [includeIf "gitdir:~/proyectos/personales/"]
       path = ~/.gitconfig-personal

   [includeIf "gitdir:~/proyectos/trabajo/"]
       path = ~/.gitconfig-trabajo
   ```

2. **Crear archivos de configuración específicos:**
   
   ~/.gitconfig-personal:
   ```
   [user]
       name = Tu Nombre Personal
       email = personal@email.com
   ```

   ~/.gitconfig-trabajo:
   ```
   [user]
       name = Tu Nombre Trabajo
       email = trabajo@email.com
   ```

### 5. Problemas con Tokens Expirados

**Síntomas:**
- "Authentication failed" al hacer push
- Token funcionaba antes pero ahora no

**Solución:**
1. **Verificar expiración del token:**
   - GitHub: Settings > Developer settings > Personal access tokens
   - Buscar tokens expirados o próximos a expirar

2. **Regenerar token:**
   - Hacer clic en "Regenerate token"
   - Actualizar el token en cualquier script o configuración

3. **Para tokens almacenados:**
   ```bash
   # Limpiar y volver a configurar
   git config --global --unset credential.helper
   # Luego hacer un push para que pida nuevas credenciales
   ```

### 6. Conflictos de Permisos en el Sistema de Archivos

**En equipos compartidos, especialmente con sudo:**

```bash
# Verificar permisos de archivos Git
ls -la .git/

# Corregir permisos si es necesario
chmod 700 .git/
find .git/ -type f -exec chmod 600 {} \;
find .git/ -type d -exec chmod 700 {} \;
```

### 7. Problemas con el Agente SSH

**Síntomas:**
- Claves SSH no se recuerdan después de reinicio
- "Could not open a connection to your authentication agent"

**Solución:**
1. **Agregar al ~/.bashrc o ~/.profile:**
   ```bash
   # Iniciar agente SSH si no está corriendo
   if [ -z "$SSH_AGENT_PID" ]; then
       eval "$(ssh-agent -s)"
   fi

   # Agregar claves automáticamente
   ssh-add ~/.ssh/id_ed25519 2>/dev/null
   ```

2. **O crear un alias para iniciar manualmente:**
   ```bash
   alias start-ssh='eval "$(ssh-agent -s)" && ssh-add ~/.ssh/id_ed25519'
   ```

### 8. Manejo de Repositorios con Diferentes Remotes

**Para proyectos que necesitan múltiples remotes:**

```bash
# Ver remotes actuales
git remote -v

# Cambiar URL del remote
git remote set-url origin git@github-personal:usuario/repo.git

# Agregar remote adicional
git remote add upstream git@github-trabajo:empresa/repo.git
```

### 9. Limpiar Configuración Antigua

**Si el equipo tiene configuraciones de múltiples usuarios:**

```bash
# Backup de configuración actual
cp ~/.gitconfig ~/.gitconfig.backup
cp ~/.ssh/config ~/.ssh/config.backup

# Limpiar configuración global
git config --global --unset-all user.name
git config --global --unset-all user.email
git config --global --unset credential.helper

# Limpiar SSH
ssh-add -D
rm -f ~/.ssh/known_hosts.old
```

### 10. Verificación Final

**Script para verificar configuración completa:**
```bash
#!/bin/bash
echo "=== Configuración de Git ==="
git config --global --list
echo
echo "=== Claves SSH cargadas ==="
ssh-add -l
echo
echo "=== Conexión SSH a GitHub ==="
ssh -T git@github.com
echo
echo "=== Prueba de repositorio (cambiar URL) ==="
# git ls-remote git@github.com:usuario/repo.git
```

## Mejores Prácticas para Equipos Compartidos

1. **Usar SSH en lugar de HTTPS** para evitar almacenar credenciales
2. **Configurar identidades por directorio** con includeIf
3. **No compartir claves privadas** - cada usuario debe tener las suyas
4. **Usar tokens de acceso personal** con permisos mínimos
5. **Configurar 2FA** en todas las cuentas
6. **Documentar configuraciones** para nuevos usuarios del equipo
7. **Hacer backup de configuraciones** antes de cambios
8. **Usar git config --local** para configuraciones específicas de proyecto

## Troubleshooting Avanzado

### Si nada funciona:
1. **Reiniciar desde cero:**
   ```bash
   # Limpiar todo
   rm -rf ~/.gitconfig
   rm -rf ~/.ssh/
   rm -f ~/.git-credentials
   
   # Reinstalar Git si es necesario
   sudo apt reinstall git
   ```

2. **Verificar variables de entorno:**
   ```bash
   env | grep -i git
   env | grep -i ssh
   ```

3. **Revisar logs del sistema:**
   ```bash
   journalctl -u ssh | tail -20
   ```

Recuerda que en equipos compartidos, la responsabilidad de la seguridad recae en todos los usuarios. Siempre verifica que tus cambios no afecten a otros desarrolladores.