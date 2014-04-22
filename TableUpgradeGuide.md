## Upgrading legacy VP9 tables for DirectX9

Legacy tables are all tables created for a DirectX 7 version of VP9, i.e., VP 9.2.1 and earlier. VP 9.9, the initial DirectX 9 release of VP, generally has very good compatibility with legacy tables, but some aspects may need tweaking.

### Lights with transparent textures

It's a common technique in VP9 to have lights covering parts of the playfield, for instance for simulating GI. The used textures typically have black areas which are intended to be transparent. In legacy VP, these areas were transparent automatically, however in DX9, the transparency color has to be set accordingly.

This issue most commonly manifests itself through blacked-out playfield lights.

To fix this, go to Table > Image Manager, find the textures in question, click on the Transparency color, and set it to pure black (RGB 0/0/0).