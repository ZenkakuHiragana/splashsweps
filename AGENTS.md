# Agent notes

## Language and commits

- Write project documentation, ADRs, and code comments in English.
- Follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) in English.
    Use `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `build`, or `chore`. The scope is optional.
- When writing a commit message, follow the concise subject with a blank line and a detailed body
    explaining what changed, why, and any important trade-offs or consequences for maintainers.

## Design decisions

Stop and ask the user before making a decision if:

- You would change, abandon, or make an exception to an approved decision, including
    an ADR or an agreed principle or policy. This includes editing documentation to
    match the implementation.
- Your approach to a requested fix would introduce user-visible behavior or a new
    trade-off, such as additional network traffic, memory use, or a new limit.
- Several options remain and the goal does not determine which to choose.

A broad request such as "fix everything" does not delegate design decisions.

### Trial: improvements beyond the request

If an improvement is unnecessary to satisfy the request and existing agreements,
do not implement it or ask just to get approval for it. Still perform necessary
checks and ask when the conditions above apply. Do not treat the current state as
evidence of approval.

## Architecture decision records (ADRs)

### Before and after implementation

- Before implementing a change, read the relevant ADRs in `docs/adr/`. Identify the
    decisions to preserve and the purpose of the feature that motivated them.
    For code structure and optimization, see [ADR 0001](docs/adr/0001-keep-effects-local.md).
- If the implementation and an approved decision cannot both stand, stop. Explain
    the conflict and why it arises, and ask the user. Do not edit the ADR to resolve it.
- After implementation, verify that the changed feature both follows the decision
    and still serves its original purpose.

### Writing an ADR

Keep one decision per file in `docs/adr/`. Make the reasoning clear to a future reader.

- Title: the number and what was decided.
- `Status` and `Date`: approval status and date.
- `Context`: the feature's purpose, the values that matter, and why a decision was needed.
- `Decision`: what was chosen and why.
- `Consequences`: the benefits and the constraints or costs accepted in return.

Do not include lists of implementation files, progress reports, or descriptions of
the current implementation status.

### Approval and changes

- Record a decision as `accepted` only if the user approved it, even when writing
    the ADR after implementation. Existing code, passing tests, and the agent's
    interpretation do not constitute approval.
- Get user approval before implementing a change, withdrawal, or exception to an
    accepted decision. Record what changes and how in a new ADR.
- Do not rewrite an accepted ADR. Only when the user approves a replacement may
    you change the old ADR's `Status` to `superseded` and add a link to its successor
    there. Leave the rest intact.

## Repo shape

- This is a Garry's Mod addon, not a conventional app/library build. Runtime entrypoint is
    `lua/autorun/splashsweps_includes.lua`.
- Module files are loaded by `ss.import "<path under lua/ without .lua>"` at the top of each file that uses them, not by
    `autorun.lua`. See `lua/splashsweps/shared/import.lua`.
- `lua/autorun/splashsweps_includes.lua` sends every Lua file under `splashsweps/shared/` and `splashsweps/client/`,
    including subdirectories, to clients.

## High-value paths

- `lua/weapons/weapon_splashsweps_test.lua` is the fastest in-game smoke-test surface. It defines the spawnable weapon
    `Inkling base`.
- The server and each client read the map cache through `CacheBuilder.Load`
    (`lua/splashsweps/shared/mapcache/cachebuilder.lua`) from their `autorun.lua`, and each machine builds its own
    `data/splashsweps/<map>.dat` when it is missing or outdated; the server does not send it. Debug map-cache issues
    against that file.
- Ink types are loaded by `InkType.Load()` (`lua/splashsweps/shared/inktype.lua`) from ink materials,
    `materials/splashsweps/inks/**/*.vmt`, not from a separate JSON content directory. Ink shapes are loaded by
    `InkShape.Load()` from `materials/splashsweps/inkshapes/**/*.vmt`. Only the server enumerates those folders; it
    sends the list in `PlayerInitialSpawn` (`server/autorun.lua`), and each client loads the listed VMTs it has,
    defining the same ink types and ink shapes in the same order at `InitPostEntity` and drawing the ones it does not
    have as errors (`materials/splashsweps/inkerror.vmt`, the `error` texture).

## Runtime and debugging gotchas

- Large maps are a real stress case. `README.md` explicitly warns that 32-bit GMOD can crash on some large maps; do not
    treat those reports as ordinary logic regressions until you rule out build/VRAM limits.
- If paint stops working after map load, check generated cache artifacts before touching gameplay code. Cache rebuild is
    gated by `MapCache.ReadFile`, which checks `ss.CACHE_VERSION` (`shared/autorun.lua`) and the map revision of the BSP
    header (`BSP.ReadRevision`) at the head of the file.
- The client chooses HDR vs LDR lightmap info at runtime in `lua/splashsweps/client/autorun.lua`; lighting or surface
    mismatches can be cache-selection issues, not shader math bugs.
- Multiplayer testing has an asset-distribution constraint from `README.md`: all players need the addon assets. Missing
    materials on one client can look like a code bug.
- Client readiness is explicit networking state, not just player spawn. `Players.Ready`
    (`lua/splashsweps/shared/players.lua`) is filled only after the client sends `SplashSWEPs: PlayerInitialSpawn` in
    `client/autorun.lua` and `server/playerconnection.lua`.

## Runtime access via MCP bridge

- MCP-driven sessions run with the game window unfocused. Frame-rate limiters that apply while unfocused (such as
    `fps_max_nofocus`) are readable through the `cvar_state_cl` tool of the `gmod` MCP server, but their values are
    environment-dependent. Do not assume or document a fixed value.

## Terms

Use these terms in names and comments.

- ink type: a kind of ink, identified by an index over the network.
- ink material: the VMT under `materials/splashsweps/inks` that defines an ink type.
- ink mesh material: the material of the meshes that draw the paint on world geometry (`InkMeshMaterial`, `InkMesh`).
- ink sprp material: the material that draws the paint on a static prop (`StaticPropBuilder`). "Sprp" and "StaticProp"
    both mean static prop.
- underlay: the material under the paint that shows through it (`UnderlaySync`).
- paintable grid: the grid-shaped data the server and the clients use to detect paint (`PaintableGrid`).
- ink shape texture: the texture of an ink shape VMT (`InkShape.Texture`), whose channel `InkShape.Channel` draws the
    shape.
- ink shape mask: the binarized ink shape texture the server and the clients use to update paintable grids
    (`InkShape.Mask`).
- ink map: the render target the paints are drawn into; `InkMapSnapshot` is its copy taken before drawing a batch.
- paint atlas: the atlases of ink material textures and ink shape textures that the paint material (`drawink`) reads
    when drawing paints into the ink map (`PaintAtlas`).
- ink detail atlas: the atlas of the detail images of ink materials (`InkDetailAtlas`), with the ink data below them.
- ink data: texels of the ink detail atlas holding the parameters of ink types, one column per ink type and one texel
    per parameter slot (`InkData`).
- face: a face of the BSP in `LUMP_FACES`. A face index is an index to that lump (e.g. `FaceLumpIndex`).
- surface: a paintable surface in `PaintableSurface.Surfaces`, or a record of `MapCache.Surfaces` built from a face.
    `PaintableSurface.Surfaces` has the surfaces made from the records in the same order, followed by the sides of the
    bounding boxes of static props. A surface index is an index to `PaintableSurface.Surfaces`, which is also the index
    to `MapCache.Surfaces` for the surfaces made from its records.
- side: a side of the bounding box of a static prop (`PaintableSurface.StaticPropBoxSide`, made from
    `PaintableSurface.BoxSideTemplate`). It is a surface but not a face.
- batch: a vertex batch, the vertices written into one `IMesh` (`VertexBatches`), or the paints drawn into the ink map
    at once. The ink meshes of a BSP model are not a batch (`InkMesh.ModelMeshes`).
- ink contact: an entity being in contact with ink on a surface (`InkContact`, `ContactState`, `shared/contact/`). Use
    "contact", not "touch", in names and comments.

## Code conventions that matter here

- A module file starts with `local M = ss.module "<its import path>"` and ends with `return M`. Keep state that must
    survive hot reload in `ss.state("<its import path>", { ... })`. A class-like module is its own metatable
    (`M.__index = M`, constructor `M.new`, methods `function M:Method()`), as in `client/mapload/rbtree.lua`. Do not
    copy fields of an imported module into locals when the file is loaded; hot reload replaces them in the module table.
- Map cache records are defined in `lua/splashsweps/shared/mapcache/mapcache.lua` as binary structures of
    `BinaryStruct.Define`, listing their fields in file order, created by `MapCache.<Record>.new()`, with the `---@type`
    of its `new` right above its definition. Every field is written, and the code building the cache sets the length
    field before each array. An array of no elements is read as nil. Cache files are written and read only through
    `MapCache.WriteFile`, `MapCache.CompressFile`, and `MapCache.ReadFile`.
- A type is declared with LuaLS `---@class` and belongs to the file that creates it. A module table is `ss.<M>Module`
    and its state `ss.<M>Module.State`, where `<M>` is the name the module is imported as, except that the table of a
    class-like module is its class `ss.<M>` (e.g. `ss.RBTree`). The main type of a module (e.g. `ss.InkType`,
    `ss.Paint`) and an interface for other addons (`ss.I<Name>`) are `ss.<Name>`; the other types of a module are
    `ss.<M>.<Name>`. A type without methods is a table literal built in that file (exported as `M.new` only when another
    file creates it, like `PaintableGrid.new`). Only a type with methods becomes a class-like module. A module that owns
    state exposes its tables as module fields (e.g. `InkType.Types`) and scalars through getters (e.g.
    `InkType.GetNumBits()`).
- Do not give a local variable, a parameter, or a local function the name of a Lua built-in or of the GMOD API, such as
    a global (`include`), a library (`surface`, `list`, `draw`), or a function of a standard library (`math.floor`,
    `string.format`), unless it is an alias of that very thing, like `local floor = math.floor`. A local `floor` holding
    something about a floor, or a local `surface` holding a surface, is not allowed. A name that only contains such a
    word, like `surfaces`, is fine. The same applies to the shaders: do not give a variable, a parameter, a function, or
    a macro the name of an HLSL intrinsic function, such as `distance`, `length`, or `step`.
- The `SplashSWEPs` table holds the module loader and the shared constants assigned in `shared/autorun.lua`. Do not add
    other state or functions to it.
- Other addons extend ink types with modules, not with registration functions: an ink material names its ink feature
    modules (`ss.IInkFeature`) in `$features`, and its `InkDetailUpdate` proxy names its updater module
    (`ss.IInkDetailUpdater`) by the `updater` key.
- Prefer designs where one file owns one responsibility. State belongs to the module that writes it, in its `ss.state`;
    other files read it through that module's fields or getters.
- Files that only register hooks, net receivers, or console commands, such as `client/render/inkpass.lua` and
    `shared/contact/player.lua`, are included from the `autorun.lua` of their realm instead of being modules. Do not
    include files from anywhere else.
- `ss.state` and the bootstrap blocks of `autorun.lua` are the hot-reload boundary. Do not add per-field `or {}`
    reinitialization guards.

## Verification and tooling

- There is no repo test suite or CI lint/typecheck workflow. `.github/workflows/actions.yml` only uploads a
    `git archive` zip on pushes to `master`.
- Use the correct LuaLS realm config for edits, and check through warnings, not only errors. `.luarc.server.json` treats
    `lua/autorun/client` and `lua/splashsweps/client` as ignored, while `.luarc.client.json` ignores the server
    equivalents.
- Run LuaLS checks from the repo root and keep `--check=.` as the workspace when using the repo configs. The relative
    `workspace.ignoreDir` and `workspace.library` entries in `.luarc.client.json` and `.luarc.server.json` are written
    for that workspace shape.
- Gate-style LuaLS commands:
    `lua-language-server --check=. --configpath=.luarc.client.json --checklevel=Error --check_format=pretty` and
    `lua-language-server --check=. --configpath=.luarc.server.json --checklevel=Error --check_format=pretty`.
- For warning review, rerun the same realm command without narrowing to `--checklevel=Error`, then separate real code
    warnings from environment noise caused by missing generated type libraries.
- `lua/types/` is gitignored/generated but referenced by both `.luarc.*.json` files as workspace library input.
    Diagnostics in a clean clone may differ until those types exist.
- Do not revert or normalize a modified file just because the change looks like generated churn or a temporary value.
    Revert it only when project rules or the user's request call for it; otherwise leave it alone. These look like churn
    but are intentional:
    - The numbered shader names that `shaders/src/build.ps1` writes into `materials/splashsweps/shaders/*.vmt`, such as
        `splashsweps/2_inkmesh_ps30`, and the `.vcs` files it writes. They are hot-reload targets while GMOD is running.
    - Sampler bindings in the shader material stubs, such as `$texture7 "shadertest/cubemap"`, which may be shader-input
        probes.
    - Radius, ink type, or debug tweaks in `lua/weapons/weapon_splashsweps_test.lua`, which are in-game smoke-test
        controls.

## Exact commands worth knowing

- Compile shaders with the repo's wrapper from `shaders/src`, as it looks up the given files in the current directory:
    `pwsh -ExecutionPolicy Bypass -File build.ps1 debug_vs30.hlsl`
- `shaders/src/build.ps1` compiles only the given shader files, in the given order
    (for example `build.ps1 inkmesh_vs30.hlsl inkmesh_ps30.hlsl`), rewrites every `materials/splashsweps/shaders/*.vmt`
    whose `$vertexshader` or `$pixshader` refers to a built shader, writes `shaders/fxc/splashsweps/*.vcs`,
    and bumps `.vscode/refresh_count_{vs,ps}.txt` for hot reload when GMOD is running.
    It does not build the other stage; build both when the data passed from the vertex shader to the pixel shader
    changes.
- GMOD loads a shader file into memory only the first time that shader name is read.
    `build.ps1` hot reload works for material stubs because it writes new numbered shader names
    into every VMT that refers to the shader.
    Materials created through `CreateMaterial` do not get that VMT rewrite automatically;
    after compiling, update those live `IMaterial`s with
    `SetString("$vertexshader", "splashsweps/<numbered>_..._vs30")`,
    `SetString("$pixshader", "splashsweps/<numbered>_..._ps30")`, then `Recompute()`.
- Do not run multiple `shaders/src/build.ps1` shader compiles in parallel;
    the wrapper uses shared intermediate/output paths and can race with itself.
    List several shader files in one invocation instead; it compiles them in order.
