
# 🎨 [Game Title] - Art Technical Notes

## Overview

This document establishes the technical requirements and production guidelines for creating, preparing, organizing, and importing art assets into **[Game Title]**.

These guidelines help ensure that assets are consistent, optimized, and compatible with the game's development environment and target platform.

All assets should be created with the project's target platform and performance requirements in mind. Since the game is intended primarily for WebGL, asset efficiency and optimization are important considerations.

## Development Environment

Document the software and tools used to create and prepare the game's art assets.

| Tool | Purpose | Version |
|---|---|---|
| Unity | Game engine and asset integration | [Version] |
| Blender | 3D modeling, animation, and asset preparation | [Version] |
| [Software] | [Purpose] | [Version] |

Include any required plugins, extensions, or supporting tools.

## Asset File Formats

Use appropriate file formats for each asset type. Whenever possible, retain editable source files and export assets into formats supported by Unity.

| Asset Type | Recommended Format | Notes |
|---|---|---|
| 3D Models | FBX (.fbx) | Preferred interchange format for models and animated meshes |
| 3D Source Files | BLEND (.blend) | Retain editable Blender project files when applicable |
| 2D Sprites & Textures | PNG (.png) | Supports transparency |
| Textures (Opaque) | JPG (.jpg) | Suitable for images that do not require transparency |
| Texture Source Files | PSD (.psd), BLEND (.blend) | Retain editable source files when applicable |
| Animation | FBX (.fbx) | Used for importing animation with 3D models |
| Audio | See Audio Technical Notes | Follow the project's audio requirements |
| Fonts | TTF (.ttf), OTF (.otf) | Use fonts with appropriate licensing and Unity compatibility |

Additional formats may be used when justified by the project.

## 3D Modeling & Optimization

3D models should be designed with performance and visual requirements in mind.

### Polygon & Mesh Complexity

- Keep polygon counts as low as reasonably possible while maintaining the required visual quality.
- Avoid unnecessary geometry, hidden surfaces, and excessive mesh detail.
- Use normal maps and textures to represent smaller surface details when appropriate.
- Establish polygon budgets for major assets based on their importance, screen size, and expected viewing distance.
- Use Level of Detail (LOD) models when appropriate for larger or more complex environments.

### Mesh Organization

- Use sensible mesh organization and naming conventions.
- Avoid unnecessary separate mesh objects when they can reasonably be combined.
- Use shared materials where appropriate.
- Set model origins and pivots appropriately for placement, animation, and interaction.
- Apply transforms and check model scale before exporting.

### Model Optimization Requirements

Document any project-specific polygon budgets or modeling requirements.

| Asset Category | Target Polygon Budget | Additional Requirements |
|---|---|---|
| Player Character | [Budget] | [Requirements] |
| Enemies / NPCs | [Budget] | [Requirements] |
| Environment Objects | [Budget] | [Requirements] |
| Large Environment Assets | [Budget] | [Requirements] |
| Small Props | [Budget] | [Requirements] |

Budgets should be appropriate for the game's visual style, camera perspective, and target hardware.

## Textures & Materials

Textures and materials should be created and configured to minimize unnecessary memory usage and rendering overhead.

### Texture Requirements

- Use appropriate texture resolutions for each asset.
- Avoid unnecessarily large textures.
- Use texture compression appropriate for the target platform.
- Use power-of-two dimensions when practical, especially when mipmaps or compression requirements make them beneficial.
- Enable mipmaps for 3D textures where appropriate.
- Avoid unnecessary texture channels and excessive texture variations.

Document project-specific texture requirements.

| Texture Type | Recommended Resolution | Format / Notes |
|---|---|---|
| Small Props | [Resolution] | [Requirements] |
| Characters | [Resolution] | [Requirements] |
| Environment Assets | [Resolution] | [Requirements] |
| UI Graphics | [Resolution] | [Requirements] |

### Texture Atlases

A **texture atlas** combines multiple smaller textures into one larger texture. This allows multiple objects to share the same texture and, when configured with compatible materials and shaders, can reduce material changes and draw calls.

Whenever practical:
- Group related objects into texture atlases.
- Reuse materials and textures across multiple assets.
- Avoid creating unnecessary unique materials.
- Organize UV layouts to use texture space efficiently.
- Keep texture resolution appropriate for the assets using the atlas.

### Materials & Shaders

- Reuse materials when multiple objects share the same visual properties.
- Avoid unnecessary material variations.
- Use standard or project-approved shaders whenever possible.
- Avoid expensive shader effects unless they provide meaningful visual value.
- Consider how transparent materials affect rendering performance.

## Asset Naming & Organization

All art assets must follow the project's established **[Asset Naming Conventions](Asset-Naming-Conventions)** and **[Project Organization](Project-Organization)** guidelines.

## Unity Import Requirements

Check asset import settings before using assets in the game.

Consider the following:
- Confirm that models import at the correct scale and orientation.
- Verify mesh, material, and animation import settings.
- Configure texture compression and maximum texture size appropriately.
- Disable unnecessary Read/Write access on meshes and textures.
- Configure mipmaps based on how textures are used.
- Check that materials use appropriate shaders.
- Verify that imported assets appear correctly in the game.

## WebGL & Performance Considerations

Because the game targets WebGL, assets should be optimized for browser-based delivery and runtime performance.

- Keep polygon counts and mesh complexity reasonable.
- Limit the number of unique materials and textures.
- Reuse meshes, materials, and textures where possible.
- Use texture atlases where appropriate.
- Avoid unnecessarily large texture files and excessive memory usage.
- Use compressed textures supported by the target WebGL configuration.
- Avoid excessive transparency and overlapping transparent geometry.
- Optimize lighting, shadows, and visual effects.
- Test performance in an actual WebGL build rather than relying only on the Unity Editor.

## Additional Technical Requirements

Document any additional technical requirements that apply to the game's art production.

Examples:
- Required model scale or measurement conventions
- Specific export settings
- Rigging and animation requirements
- Shader or material restrictions
- Texture atlas specifications
- Asset compression settings
- Special platform or performance constraints

## Technical References & Resources

Include links to relevant documentation, tutorials, software references, or technical specifications that support the art production process.

| Resource | Description | Link |
|---|---|---|
| [Resource Name] | [What it covers] | [URL] |

## Art Technical Guidelines

- Follow the established Art Brief and visual direction.
- Use the required file formats and naming conventions.
- Optimize assets for the target platform.
- Retain editable source files when applicable.
- Check asset import settings before integrating assets into the game.
- Test assets in the actual game environment.
- Document project-specific technical decisions and exceptions.
