# How the structures work

The System is based on structures which are categorized in different topics. The following categories are used to have a pool of different possible generated modules

## Structure module groups

Structure module groups are used to randomly choose structure modules based on a specified chance.
In the Jigsaw Block, use `Target Pool: ...`  using the implemented module groups. This will place the possible structure modules next to the Jigsaw Block. If you want to add more groups, you will have to add new target pool `.json` files in `data/worldgen/template_pool`.

#### Basic structures group

- `create-the-server:dsms/generic` (all modules)
- `create-the-server:dsms/rooms_end` ("dead-end" modules)
- `create-the-server:dsms/rooms_trap` (punishing or even deadly modules)
- `create-the-server:dsms/rooms_treasure` (rewarding modules)

#### Excluded structures group

- `create-the-server:dsms/save` (no trap modules)
- `create-the-server:dsms/no_treasure` (no treasure modules)
- `create-the-server:dsms/no_end` (no "dead-end" modules)

---

## Connecting the structure modules

For example, in the Deepslate Mineshaft (dsms) structure, there are modules connected by different lengths of segments in the build. Short connecting sides are placed on long connecting sides and vice versa.

In the Jigsaw Block, this is defined as `Name: ...` and `Target Name: ...`

- `create-the-server:dsms/short`
- `create-the-server:dsms/long`

# Available structure modules

- `create-the-server:dsms/center`
- `create-the-server:dsms/turn_v1`
- `create-the-server:dsms/turn_v2`
- `create-the-server:dsms/iron_generic_v1`
- `create-the-server:dsms/iron_generic_v2`
- `create-the-server:dsms/iron_end`
- `create-the-server:dsms/iron_trapped`
- `create-the-server:dsms/copper_generic_v1`
- `create-the-server:dsms/copper_generic_v2`
- `create-the-server:dsms/copper_trapped`
- `create-the-server:dsms/copper_trapped_end`
- `create-the-server:dsms/hall_v1`
- `create-the-server:dsms/hall_v2`
- `create-the-server:dsms/hall_end`
- `create-the-server:dsms/hall_long_v1`
- `create-the-server:dsms/hall_long_v2`
- `create-the-server:dsms/hall_deadly`
- `create-the-server:dsms/vertical`
- `create-the-server:dsms/hall_spawner`
- `create-the-server:dsms/hall_collapsed`
- `create-the-server:dsms/s_bend_v1`
- `create-the-server:dsms/s_bend_v2`
- `create-the-server:dsms/t_cross`
- `create-the-server:dsms/turn_v3`
- `create-the-server:dsms/turn_v4`
- `create-the-server:dsms/iron_generic_flipped_v2`
- `create-the-server:dsms/iron_trapped_flipped`
- `create-the-server:dsms/iron_generic_v2`
- `create-the-server:dsms/copper_generic_flipped`
- `create-the-server:dsms/copper_generic_flipped_v2`


If you want to add more structure modules, add the `.nbt` files in `data/structures`.