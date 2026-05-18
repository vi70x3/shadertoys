# ShaderToys

A collection of GLSL shaders for use with [GLPaper](https://github.com/vi70x3/glpaper).
You can find more shaders at [GLSL Sandbox](https://glslsandbox.com/).

## Usage
To use these shaders, ensure you have [GLPaper](https://github.com/vi70x3/glpaper) installed.

### Example
```bash
glpaper <output-name> <shader-name>.glsl
```

To find <output-name>:
- **Hyprland:**
  ```bash
  hyprctl monitors
  ```
- **Sway:**
  ```bash
  swaymsg -t get_outputs
  ```
- **Wayfire:**
  ```bash
  wf-info
  ```
