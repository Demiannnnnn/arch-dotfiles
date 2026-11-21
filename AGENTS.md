# Guía del Repositorio para Agentes — arch-dotfiles

## Propósito del proyecto
Repositorio de archivos de configuración (*dotfiles*) modulares para el gestor de ventanas/compositor Wayland **Hyprland** y la barra de estado **Waybar** en **Arch Linux**.

## Stack tecnológico
- **Compositor**: Hyprland (Wayland)
- **Barra de estado**: Waybar (JSONC para estructura de módulos, CSS para estilos visuales)
- **Terminal & Lanzador**: Kitty, Wofi
- **Utilidades del sistema**: Cliphist, wl-clipboard, Blueman, Pulseaudio, Playerctl, Spotifyd, systemd, DBus
- **Tipografías**: FontAwesome, Roboto

## Estructura de carpetas
```text
arch-dotfiles/
├── .gitignore          # Reglas de exclusión de git (SO, IDEs, cachés, secretos)
├── AGENTS.md           # Guía de contexto, arquitectura y normas para agentes
├── README.md           # Documentación general y manual de usuario
├── hypr/
│   └── hyprland.conf   # Configuración de Hyprland (monitores, teclado, binds, autostart)
└── waybar/
    ├── config.jsonc    # Configuración de módulos y posiciones de Waybar
    └── style.css       # Estilos visuales CSS y animaciones de Waybar
```

## Instalación, Ejecución y Verificación

### Instalación en el sistema de destino (Arch Linux)
```bash
# Crear directorio de configuración si no existe
mkdir -p ~/.config

# Enlazar simbólicamente las configuraciones
ln -snf "$(pwd)/hypr" ~/.config/hypr
ln -snf "$(pwd)/waybar" ~/.config/waybar
```

### Verificación y Linting de configuraciones
Como el repositorio no utiliza compiladores binarios, las pruebas consisten en la validación sintáctica de sus archivos:

1. **Validación de sintaxis JSONC de Waybar:**
   ```bash
   python3 -c "
   import re, json
   with open('waybar/config.jsonc') as f:
       text = f.read()
   no_comments = re.sub(r'//.*', '', text)
   no_comments = re.sub(r'/\*.*?\*/', '', no_comments, flags=re.DOTALL)
   no_trailing_commas = re.sub(r',\s*([\]}])', r'\1', no_comments)
   data = json.loads(no_trailing_commas)
   print(f'JSONC válido: {len(data)} módulos/propiedades')
   "
   ```

2. **Verificación de balanceo y sintaxis CSS:**
   ```bash
   python3 -c "
   with open('waybar/style.css') as f:
       css = f.read()
   open_b = css.count('{')
   close_b = css.count('}')
   assert open_b == close_b, f'Desbalance de llaves: {open_b} abiertas vs {close_b} cerradas'
   print(f'CSS válido: {open_b} bloques balanceados')
   "
   ```

3. **Verificación de directivas de Hyprland:**
   Verificar que `hypr/hyprland.conf` no contenga directivas duplicadas ni errores ortográficos en palabras clave (`monitor`, `bind`, `submap`, `exec-once`).

## Convenciones de código
- **JSONC (`config.jsonc`)**: Indentación estándar de 4 espacios. Comentarios descriptivos permitidos. No dejar llaves duplicadas ni comas sueltas.
- **CSS (`style.css`)**: Selectores semánticos acordes a los módulos de Waybar (`#clock`, `#battery`, etc.). Reglas agrupadas lógicamente.
- **Hyprland (`hyprland.conf`)**: Directivas agrupadas por sección con comentarios explicativos en español (`#idioma teclado`, `#Workspace`, `#redimensionar ventanas`). Asegurarse de cerrar submapas con `submap = reset`.
- **Modificaciones mínimas**: No alterar bindings de usuario sin justificación explícita ni alterar el comportamiento existente.

## Reglas de seguridad
- **Secretos NUNCA en el repositorio**: No comitear credenciales, contraseñas, tokens de API, llaves privadas SSH/TLS (`*.pem`, `*.key`) ni archivos `.env`.
- **Variables de entorno**: Toda configuración sensible debe ser suministrada mediante variables de entorno del sistema o gestores de secretos.
- **Archivos ignorados**: `.env`, `.env.*` (salvo `.env.example`), `.DS_Store`, y directorios de editores (`.vscode/`, `.idea/`) deben mantenerse siempre en `.gitignore`.

## Flujo Git
- **Ramas de trabajo**: Los agentes trabajan en ramas de tipo `dev/*` (ej. `dev/cleanup-2026-11`).
- **Destino de integración**: Las ramas `dev/*` se integran hacia `develop-AGENTS`. **NUNCA** hacer commits directos ni merge directo a `main` o `develop`.
- **Commits**: Mensajes locales pequeños, atómicos y bajo el estándar Conventional Commits en inglés (`chore:`, `fix:`, `docs:`, `refactor:`).
- **Prohibido tocar remotos**: No ejecutar `git push`, `git fetch`, `git remote` ni reescribir historia existente.
