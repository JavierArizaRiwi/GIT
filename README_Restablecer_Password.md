# Restablecer Contraseñas y Tokens de Acceso

## Restablecer Contraseña de GitHub

### Método 1: A través de la interfaz web
1. Ve a https://github.com/password_reset
2. Ingresa tu email o username
3. Revisa tu email para el enlace de restablecimiento
4. Haz clic en el enlace y sigue las instrucciones
5. Crea una nueva contraseña segura

### Método 2: Si tienes acceso a la cuenta
1. Ve a Settings > Password and authentication
2. Haz clic en "Change password"
3. Ingresa tu contraseña actual
4. Crea una nueva contraseña

### Si olvidaste tu contraseña y no tienes acceso al email:
- Contacta al soporte de GitHub: https://support.github.com/
- Proporciona información de verificación (repositorios públicos, etc.)

## Restablecer Tokens de Acceso Personal (PAT)

### GitHub:
1. Ve a https://github.com/settings/tokens
2. Revisa los tokens existentes
3. Para regenerar un token existente:
   - Haz clic en el token
   - Haz clic en "Regenerate token"
   - Confirma
4. Para crear uno nuevo:
   - Haz clic en "Generate new token (classic)"
   - Selecciona scopes apropiados
   - Copia el nuevo token (solo se muestra una vez)

### GitLab:
1. Ve a https://gitlab.com/-/profile/personal_access_tokens
2. Para revocar un token: Haz clic en "Revoke" junto al token
3. Para crear nuevo: Sigue el proceso normal de creación

### Bitbucket:
1. Ve a https://bitbucket.org/account/settings/app-passwords/
2. Para revocar: Haz clic en "Revoke" junto a la password
3. Para crear nueva: Sigue el proceso normal

## Restablecer Claves SSH

### Si perdiste la clave privada:
1. Genera una nueva clave SSH:
   ```bash
   ssh-keygen -t ed25519 -C "tu.email@ejemplo.com"
   ```
2. Agrega la nueva clave pública a tu cuenta:
   - GitHub: Settings > SSH and GPG keys > New SSH key
   - GitLab: User Settings > SSH Keys > Add new key
   - Bitbucket: Personal Settings > SSH keys > Add key
3. Actualiza el agente SSH:
   ```bash
   ssh-add ~/.ssh/id_ed25519
   ```
4. Prueba la conexión:
   ```bash
   ssh -T git@github.com
   ```

### Si solo perdiste la clave pública:
1. Muestra tu clave pública actual:
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
2. Si no existe, genera una nueva

## Limpiar Credenciales Almacenadas

### En Linux:
```bash
# Limpiar credential helper
git config --global --unset credential.helper

# O editar manualmente
rm ~/.git-credentials
```

### Para SSH:
```bash
# Ver claves cargadas
ssh-add -l

# Limpiar todas las claves
ssh-add -D

# Recargar
ssh-add ~/.ssh/id_ed25519
```

## Problemas con Autenticación en Equipos Compartidos

### Si alguien más configuró Git en el equipo:

1. **Ver configuración actual:**
   ```bash
   git config --global --list
   ```

2. **Cambiar configuración:**
   ```bash
   git config --global user.name "Tu Nombre"
   git config --global user.email "tu.email@ejemplo.com"
   ```

3. **Limpiar credenciales almacenadas:**
   ```bash
   git config --global --unset-all credential.helper
   rm -f ~/.git-credentials
   ```

4. **Para SSH - verificar claves:**
   ```bash
   ls -la ~/.ssh/
   ssh-add -l
   ```

5. **Generar nuevas claves si es necesario:**
   ```bash
   rm -f ~/.ssh/id_ed25519*
   ssh-keygen -t ed25519 -C "tu.email@ejemplo.com"
   ```

### Configuración por repositorio:
Si trabajas en repositorios de diferentes cuentas, configura por directorio:
```bash
cd /ruta/al/repo-personal
git config user.name "Tu Nombre Personal"
git config user.email "personal@email.com"

cd /ruta/al/repo-trabajo
git config user.name "Tu Nombre Trabajo"
git config user.email "trabajo@email.com"
```

## Verificar y Actualizar Credenciales

### GitHub:
- Ve a Settings > Developer settings > Personal access tokens
- Revisa fechas de expiración
- Regenera tokens que estén por expirar

### GitLab:
- Ve a User Settings > Access Tokens
- Revisa y actualiza según sea necesario

### Probar conexiones después de cambios:
```bash
# SSH
ssh -T git@github.com

# HTTPS con token
git ls-remote https://github.com/usuario/repo.git
```

## Consejos de Seguridad

- **Nunca compartas tokens o claves privadas**
- **Usa tokens con permisos mínimos necesarios**
- **Rota tokens regularmente**
- **Usa SSH en lugar de HTTPS cuando sea posible**
- **Configura autenticación de dos factores (2FA)**
- **Revisa accesos no autorizados regularmente**

## Contacto con Soporte

Si tienes problemas persistentes:
- **GitHub**: https://support.github.com/
- **GitLab**: https://support.gitlab.com/
- **Bitbucket**: https://support.atlassian.com/bitbucket-cloud/