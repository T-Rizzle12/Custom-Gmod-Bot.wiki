# How to properly make and edit navmesh (WIP)

# Getting Started
There are three ways to create a navmesh.
* You hand make the mesh, this is the slowest, but most well made kind of navmesh.
* You can generate the navmesh using <code>sv_cheats 1</code> then <code>nav_generate</code> into the console, this is faster and more efficient, but tends to make mistakes and very rarely can miss certain areas.
  * If <code>nav_generate</code> misses an area go to said area look at it, enter <code>nav_mark_walkable</code> then enter <code>nav_generate_incremental</code> into the console. This will tell the navmesh generator to fill in the missing areas without deleting areas that have already been created.
* You incrementally generate the mesh, this is faster than hand making the mesh, but slower than <code>nav_generate</code>. This method is better for computers that tend to crash when using <code>nav_generate</code>. To incrementally generate the mesh find an area without any nav areas, look at it and enter <code>nav_mark_walkable</code> then enter <code>nav_generate_incremental</code> into the console. Keep doing this until the entire map has navmesh.

After you finish creating the mesh you can use it immediately, “unless you made the mesh by hand then you need to run nav_analyze first,” but most of the time the mesh will have errors in it. The rest of this guide will show and explain how to recognize these errors and how to fix them. This guide will also show you how to use navmesh attributes to make most bots run more efficiently and control most bots behavior and pathfinding.

# Explanation of the Navmesh
Make sure that <code>nav_edit</code> is set to 1. You can tell it’s on if a white cursor appears where you character is looking at or if you see the nav_areas. There are a few things you should know. There are two types of connections: one way, “dark blue lines,” and bi-directional, “light blue lines”. The names are self explanatory and they tells the bots what direction they can travel between each areas. 

There are also green and pink lines, these are hiding and sniper spots. Green lines are hiding spots and tell bots this a great area to hide in, “the green lines also show exposed hiding spots that bots rarely use.” The Pink lines are exposed hiding spots and tell the bots where should not hide.

There are also nav attributes. You can tell what attribute is applied to an area by looking at the shape on the area, “it should also be labeled with the attribute as well.” Some bots will take certain attributes into account when pathfinding. So you can use them to control some bots pathfinding.

Here are the attributes you can use and find on the mesh:
- Jump: green X, tells bots to jump in order to reach the higher connected area and that this area is not usable as a hiding/sniper spot
- Crouch: blue diagonal slash, forces bots to crouch when moving through this area
- No Jump: red rhombus, forces bots not to jump and is useful to stop bots from excessive jumping, However bots can get stuck if jumping is required to keep going
- Precise: green +, prevents bots from skipping this area and stops bots form avoiding obstacles. The precise attribute can help in places where bots can easily fall of, like catwalks with no railings or when setting up specific routes for a jump
- Stop: red octagon, tells bots to stand still for a short moment when entering this areas. Useful to slow bots down to line up tricky jumps more accurately
- Run: two blue arrows, tells bots explicitly run in this area
- Walk: one green arrow, tells bots explicitly walk silently in this area
- Avoid: two red triangles, tells bots not to use the area unless the normal route has become to dangerous
- Don’t Hide: tells nav_analyze not to create hiding spots here, great for stopping the bots from hiding in the open because the engine said it was a great hiding spot
- Stand: tells bots not to crouch while hiding in the area
- No hostages: tells hostage NPC’s not to use this areas
- Transient: dashed outline, tells bots the area could potentially become blocked later and should be check periodically
- Blocked: blue rectangle, tells bot not to use this area. This attribute is only set automatically by the game in certain cases when bots can’t or shouldn’t use a nav_area. Examples include: func_nav_blocker entities, closed func_door entities, and locked prop_door_rotating entities.
- Stairs: green lines, used to tell bots not to jump and not to climb on it. Used so the bot would properly walk up and down stairs and ramps. 