# InfinityEaxmple
EaxmpleProject for InfinityRenderPipeline.

# RenderPipeline
[InfinitRenderPipeline(Click for jump)](https://github.com/haolange/InfinityRenderPipeline)

# ProjectSettings
First need Download InfinityRenderPipeline and move all file to Packages/com.infinity.render-pipeline. 

# Asset organization

`Assets/Scenes/<ContentName>/` owns each scene or closely related scene variants and their scene-specific assets. Keep scene files in its `Scenes/` subfolder, with each scene’s Unity-generated lighting data beside the scene. Keep models, materials, textures, prefabs, terrain data, and profiles inside the content directory, using subfolders when needed. Keep model companion folders such as `<model>.fbm` beside their model.

`Assets/Shared/` owns resources intentionally used by multiple scene groups. Promote an asset here only after checking its actual consumers; shared edits affect every consumer. The four Spazon brick and column textures used by BoxMatrix and Landscape are shared even though their filenames retain their source names.

`Assets/Settings/Rendering/` contains project-level render pipeline settings and shader variants. Scene-specific volume and lighting profiles remain with their scenes. `Assets/Generated/InfinityMeshAssets/` contains the shared one-level MeshAssets created by Infinity's editor tooling. InfinityRP implementation assets remain in `Packages/com.infinity.render-pipeline`.

When importing or moving assets, preserve their `.meta` files and GUIDs; use Unity's Project window or AssetDatabase. Before promoting or moving existing assets, inspect references, including project settings and path-based editor tools. Verify Build Settings, scene rendering, and any baked lighting after a move. Directory ownership does not determine runtime loading or Addressables grouping.
