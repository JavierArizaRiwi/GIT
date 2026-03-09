# Configuración de Autenticación en Git

## Autenticación con SSH

### Generar nueva clave SSH:
```bash
ssh-keygen -t ed25519 -C "tu.email@ejemplo.com"
```

### Si ya tienes una clave, verificar:
```bash
ls -la ~/.ssh/
```

### Agregar clave al agente SSH:
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### Copiar clave pública al portapapeles:
```bash
# En sistemas con xclip
xclip -sel clip < ~/.ssh/id_ed25519.pub

# O simplemente mostrar y copiar manualmente
cat ~/.ssh/id_ed25519.pub
```

### Configurar SSH para múltiples cuentas:

Crear archivo `~/.ssh/config`:
```
# GitHub personal
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal

# GitHub trabajo
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work

# GitLab
Host gitlab.com
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/id_ed25519_gitlab
```

### Probar conexiones:
```bash
ssh -T git@github.com
ssh -T git@github-work
ssh -T git@gitlab.com
```

## Autenticación con Tokens de Acceso Personal

### GitHub:
1. Ve a https://github.com/settings/tokens
2. Haz clic en "Generate new token (classic)"
3. Selecciona los scopes necesarios (repo, workflow, etc.)
4. Copia el token generado

### GitLab:
1. Ve a https://gitlab.com/-/profile/personal_access_tokens
2. Crea un nuevo token con los permisos requeridos
3. Copia el token

### Bitbucket:
1. Ve a https://bitbucket.org/account/settings/app-passwords/
2. Crea una nueva app password
3. Copia la password generada

### Usar tokens en Git:
```bash
# Para clonar
git clone https://oauth2:TOKEN@github.com/usuario/repo.git

# O configurar credential helper
git config --global credential.helper store
# Luego Git pedirá username y token
```

## Autenticación con OAuth

### GitHub CLI:
```bash
# Instalar GitHub CLI
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh

# Autenticar
gh auth login
```

### GitLab CLI:
```bash
# Instalar
sudo apt install glab

# Autenticar
glab auth login
```

## Manejo de múltiples cuentas

### Configuración de Git para múltiples identidades:

Archivo `~/.gitconfig`:
```
[user]
    name = Tu Nombre
    email = personal@email.com

[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work

[includeIf "gitdir:~/personal/"]
    path = ~/.gitconfig-personal
```

Archivo `~/.gitconfig-work`:
```
[user]
    name = Tu Nombre Trabajo
    email = trabajo@email.com
```

Archivo `~/.gitconfig-personal`:
```
[user]
    name = Tu Nombre Personal
    email = personal@email.com
```

### Para HTTPS con diferentes cuentas:
```bash
# Usar credential helper por host
git config --global credential.https://github.com.username usuario1
git config --global credential.https://gitlab.com.username usuario2
```

## Verificar autenticación

### Probar SSH:
```bash
ssh -T git@github.com
# Debería mostrar: "Hi username! You've successfully authenticated..."
```

### Probar HTTPS:
```bash
git ls-remote https://github.com/usuario/repo.git
# Si pide credenciales, ingresa username y token
```

## Solución de problemas comunes

### Error "Permission denied (publickey)":
- Verificar que la clave SSH esté agregada al agente
- Verificar que la clave pública esté en la cuenta correcta
- Verificar el archivo ~/.ssh/config

### Error "Authentication failed":
- Verificar que el token no haya expirado
- Verificar que el token tenga los permisos correctos
- Intentar regenerar el token

### Claves SSH no funcionan después de reinicio:
- Agregar `ssh-add ~/.ssh/id_ed25519` al archivo ~/.bashrc o ~/.profile