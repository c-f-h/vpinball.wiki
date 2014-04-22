## Upgrading legacy VP9 tables for DirectX 9

Legacy tables are all tables created for a DirectX 7 version of VP9, i.e., VP 9.2.1 and earlier. VP 9.9, the initial DirectX 9 release of VP, generally has very good compatibility with legacy tables, but some aspects may need tweaking.

### Lights with transparent textures

It's a common technique in VP9 to have lights covering parts of the playfield, for instance for simulating GI. The used textures typically have black areas which are intended to be transparent. In legacy VP, these areas were transparent automatically, however in DX9, the transparency color has to be set accordingly.

This issue most commonly manifests itself through blacked-out playfield lights.

To fix this, go to Table > Image Manager, find the textures in question, click on the Transparency color, and set it to pure black (RGB 0/0/0).

### Draw order problems

VP 9.9 uses an automatic depth ordering system for transparent objects like flashers, alpha ramps, primitives with transparent textures, and so on. The order of these elements in the editor does not matter, VP tries to determine a proper ordering itself which is based on the height (z-coordinate) of the object. This works well in most cases, but sometimes VP needs a little help to figure out the proper order. In general, transparent objects need to be drawn from back to front in order to get correct results.

This issue can manifest itself as lights not showing or being partly cut off, alpha ramps having visual glitches, light halos overwriting table elements which are supposed to be visible, and so on.

To fix this, a new Depth Bias parameter has been introduced to these objects. A negative Depth Bias value pulls the object closer to the camera (for the purpose of depth sorting only, the objects are not actually moved) and therefore makes it render later. A positive Depth Bias value makes the object render earlier.

The most common problem of transparent lights (realized through alpha ramps or similar methods) not rendering properly is usually easily fixed by assigning them a negative Depth Bias.
