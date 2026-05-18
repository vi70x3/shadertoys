# ShaderToys

A collection of GLSL shaders for use with [GLPaper](https://github.com/vi70x3/glpaper).

## Usage
To use these shaders, ensure you have [GLPaper](https://github.com/vi70x3/glpaper) installed.

### Example
```bash
glpaper <output-name> <shader-name>.glsl
```

You can find your output name using the command corresponding to your Wayland compositor:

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
