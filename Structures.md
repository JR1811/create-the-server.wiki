# How the structures work

The System is based on structures which are categorized in different categories. The following categories are used to have a pool of different possible generated modules

## Connecting the structure modules

For example, in the Deepslate Mineshaft (dsms) structure, there are modules connected by different lengths of segments in the build. Short connecting sides are placed on long connecting sides and vice versa.

In the Jigsaw Block, this is defined as `Name: ...` and `Target Name: ...`

- create-the-server:short
- create-the-server:long

## Structure groups

The structure groups are used to randomly choose structure modules based on a specified chance.

In the Jigsaw Block, this is defined with `Target Pool: ...`

#### Basic structures group

- `create-the-server:generic` (all modules)
- `create-the-server:rooms_end` ("dead-end" modules)
- `create-the-server:rooms_trap` (punishing or even deadly modules)
- `create-the-server:rooms_treasure` (rewarding modules)

#### Excluding structures group

- `create-the-server:save` (no trap modules)
- `create-the-server:no_treasure` (no treasure modules)
- `create-the-server:no_end` (no "dead-end" modules)

---

# Available structure modules

- `create-the-server:center`
- `create-the-server:turn_v1`
- `create-the-server:turn_v2`
- `create-the-server:iron_generic_v1`
- `create-the-server:iron_generic_v2`
- `create-the-server:iron_end`
- `create-the-server:iron_trapped`
- `create-the-server:copper_generic_v1`
- `create-the-server:copper_generic_v2`
- `create-the-server:copper_trapped`
- `create-the-server:copper_trapped_end`
- `create-the-server:hall_v1`
- `create-the-server:hall_v2`
- `create-the-server:hall_end`
- `create-the-server:hall_long_v1`
- `create-the-server:hall_long_v2`
- `create-the-server:hall_deadly`
- `create-the-server:vertical`

Structure names are defined with the Structure Blocks.