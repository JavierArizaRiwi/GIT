# Instalación y Configuración Básica de Git en Linux

## Instalación de Git

### En distribuciones basadas en Debian/Ubuntu:
```bash
sudo apt update
sudo apt install git
```

### En distribuciones basadas en Red Hat/CentOS/Fedora:
```bash
# Para CentOS/RHEL
sudo yum install git  # o dnf install git en versiones recientes

# Para Fedora
sudo dnf install git
```

### En Arch Linux:
```bash
sudo pacman -S git
```

### Verificar instalación:
```bash
git --version
```

## Configuración Inicial

### Configurar nombre y email globales:
```bash
git config --global user.name "Tu Nombre Completo"
git config --global user.email "tu.email@ejemplo.com"
```

### Ver configuración actual:
```bash
git config --list
```

### Configurar editor por defecto:
```bash
# Para usar nano
git config --global core.editor nano

# Para usar vim
git config --global core.editor vim

# Para usar VS Code
git config --global core.editor "code --wait"
```

### Configurar colores en la terminal:
```bash
git config --global color.ui auto
```

## Crear un repositorio local

### Inicializar un nuevo repositorio:
```bash
cd /ruta/a/tu/proyecto
git init
```

### Clonar un repositorio existente:
```bash
git clone https://github.com/usuario/repositorio.git
# o usando SSH
git clone git@github.com:usuario/repositorio.git
```

## Configuración de SSH (Recomendado)

### Generar clave SSH:
```bash
ssh-keygen -t ed25519 -C "tu.email@ejemplo.com"
```

### Iniciar el agente SSH:
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### Copiar la clave pública:
```bash
cat ~/.ssh/id_ed25519.pub
```

### Agregar la clave a GitHub/GitLab/etc:
1. Ve a Settings > SSH and GPG keys
2. Haz clic en "New SSH key"
3. Pega el contenido de la clave pública
4. Guarda

### Probar la conexión:
```bash
ssh -T git@github.com
```

## Configuración de credenciales

### Usar credential helper:
```bash
git config --global credential.helper store
```

### Para HTTPS con token (GitHub):
1. Ve a Settings > Developer settings > Personal access tokens
2. Genera un nuevo token con los permisos necesarios
3. Cuando Git pida credenciales, usa tu username y el token como password

## Configuración específica por repositorio

Si necesitas configuración diferente para un proyecto específico:
```bash
cd /ruta/al/repositorio
git config user.name "Nombre Diferente"
git config user.email "email.diferente@ejemplo.com"
```

## Verificar configuración
```bash
git config --global --list
git config --local --list  # para configuración del repositorio actual
```