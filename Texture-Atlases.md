# Texture Atlases 

Texture Atlases are used to speed up rendering by using a single texture and sampling from particular locations from that image.

# Using it

The ``TextureAtlas`` Class allows you to do that. The `Sample()` function is used to sample a texture using non-UV coords that gets multiplied with the TileX and TileY. 

The ``CustomSample()`` function allows you to sample a texture from your own pixel coordinates

# A Note

The UV Coordinates origin of a texture is at the bottom left of a texture.