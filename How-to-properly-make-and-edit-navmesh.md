# TODO: This page is a WIP, you can help create this guide in issue 32

# Getting Started
There are three ways to create a navmesh.
1. You hand make the mesh, this is the slowest, but most well made kind of navmesh.
2. You can generate the navmesh using sv_cheats 1 then nav_generate, this is faster and more efficient, but tends to make mistakes and very rarely can miss certain areas.
3. You incrementally generate the mesh, this is faster than hand making the mesh, but slower than nav_generate. This method is better for computers that tend to crash when using nav_generate. To incrementally generate the mesh find an area without any nav areas, look at it and enter nav_mark_walkable then enter nav_generate_incremental. Keep doing this until the entire map has navmesh.

After you finish creating the mesh you can use it immediately, “unless you made the mesh by hand then you need to run nav_analyze first,” but most of the time the mesh will have errors in it. The rest of this guide will show and explain how to recognize these errors and how to fix them. This guide will also show you how to use navmesh attributes to make most bots run more efficiently and control most bots behavior and pathfinding.