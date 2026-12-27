# Tellus3D MCP guide (for AI agents)

This file is written for an AI agent (Claude Code, Claude Desktop, Cursor, Codex or any other
Model Context Protocol client) that drives **Tellus3D**, a three-dimensional geotechnical finite
element program, through its MCP server. Read it before the first tool call. The engineer's
manual is `manual/Tellus3D_User_Manual.pdf`; the tool reference at the end of this file is
generated from the running server (`python3 manual/user/gen_mcp_md.py target/release/tellus3d`),
so it lists exactly the 47 tools that `tools/list` returns.

## 1. Connect

The server is the Tellus3D program itself started with `--mcp`. It speaks MCP over stdin and
stdout, keeps one project in memory, and writes files only where a tool is told to.

| Installation | Command the client starts |
|---|---|
| macOS app (release) | `/Applications/Tellus3D.app/Contents/MacOS/tellus3d --mcp` |
| Windows (release zip) | `C:\path\to\Tellus3D\tellus3d.exe --mcp` |
| Built from source | `<source>/target/release/tellus3d --mcp` |

The free Tellus3D Academic (0.2.1a) needs no key, so its server works at once, within the
Academic limits. The full release (0.2.0) needs the licence that the Tellus3D app activated on
the same computer: open the app once and enter the key, or run `tellus3d --activate <key>`
(`tellus3d --licence` shows the state). Without it every tool answers that Tellus3D is not
activated.

**Claude Code**, once per user:

```bash
claude mcp add -s user tellus3d -- /Applications/Tellus3D.app/Contents/MacOS/tellus3d --mcp
claude mcp list            # tellus3d: ... - Connected
```

Inside a Claude Code session, `/mcp` shows the server and its tools. For a one-off headless run,
put the server in a file and pass it:

```bash
cat > mcp.json <<'EOF'
{"mcpServers": {"tellus3d": {"command": "/Applications/Tellus3D.app/Contents/MacOS/tellus3d", "args": ["--mcp"]}}}
EOF
claude -p "Use the Tellus3D tools to ..." --mcp-config mcp.json --allowedTools "mcp__tellus3d"
```

**Claude Desktop**: Settings, Developer, Edit Config opens `claude_desktop_config.json`
(macOS `~/Library/Application Support/Claude/`, Windows `%APPDATA%\Claude\`). Add the server and
restart Claude Desktop:

```json
{
  "mcpServers": {
    "tellus3d": {
      "command": "/Applications/Tellus3D.app/Contents/MacOS/tellus3d",
      "args": ["--mcp"]
    }
  }
}
```

**Cursor, VS Code, Codex and other clients** take the same command and `--mcp` argument in their
own MCP configuration (for Codex: `codex mcp add tellus3d -- <path>/tellus3d --mcp`).

**Over HTTP** (a GPU machine, a shared server): `tellus3d-server --http 0.0.0.0:8787 --token TOKEN`
serves MCP Streamable HTTP at `/mcp` with a bearer token:

```bash
claude mcp add -s user --transport http tellus3d-gpu http://HOST:8787/mcp --header "Authorization: Bearer TOKEN"
```

## 2. Conventions

- Units: m, kN, kPa, kN/m³, days (consolidation, creep), seconds (dynamics). Permeability m/day.
- Axes: x and y in plan, z upwards. A vertical load is **negative downwards**.
- Stress and pore pressure: tension positive (as in PLAXIS), so pore pressure below the water
  table is negative.
- Indices: model-editing tools (`update_phase`, `delete_phase`, `add_phase start_from`) count the
  construction phases from 0, without the initial phase. Result tools (`get_results`,
  `show_picture`, `get_structure_forces`) count calculated phases with 0 = the initial phase.
  **Prefer names** (`phase: "Footing 200 kPa"`), which mean the same in both.
- Materials, loads, plates, piles, clusters and drains are referenced by index or name.
- Model sides are normally fixed (rollers) and the bottom fully fixed unless `set_boundaries`
  says otherwise.

## 3. Workflow

1. `new_project` (`footing`, `empty` or `drawn`) or `open_project`.
2. `set_extent`; the soil from `set_soil_layers` (boreholes) or `add_cluster` (drawn model);
   `add_soil_material` / `update_soil_material` for each soil.
3. Structures and loads: `add_load`, `add_plate`, `add_embedded_pile`, `add_volume`, `add_tunnel`,
   `add_drains`.
4. Water and the initial phase: `set_initial_phase` (`k0` for level ground, `gravity` for sloping
   ground; `water_level`).
5. Construction: `add_phase` / `update_phase` per stage (`plastic`, `consolidation` with
   `time_days`, `safety`, `dynamic`). A phase copies the previous one, then applies its changes.
6. `set_mesh` coarse first, then `validate`, then `calculate`.
7. Read: `get_results` (max/min, or values at points), `get_structure_forces`.
8. Show and record: `show_picture` (with `file` outside the Tellus3D chat), `write_report`,
   `save_project`.

## 4. Rules for a sound model

- **Boundaries**: keep the sides at least 3 footing or embankment widths beyond it, 3 excavation
  depths from an excavation, and 3 slope heights beyond crest and toe. The bottom should be well
  below the zone of influence (about 2 to 3 B under a footing).
- **Mesh**: start coarse (`element_size` about 1/15 of the model width, or `distribution:
  coarse`); a fine 3D mesh takes minutes. Refine once the model behaves, and compare the two
  answers before quoting one.
- **Check every calculate result**: each phase must say `converged: true`. "Soil body collapses at
  ΣMstage = x" means the soil cannot carry that stage: reduce the load, add support or report the
  collapse load (start value + x × increment). A phase that does not finish stops the phases that
  start from it.
- **Safety phases** reduce c' and tan φ' until failure (φ-c reduction). The factor ΣMsf is a
  strength factor, not a load factor. `failure_reached: false` means the value is a lower bound.
- **Report only numbers the tools returned**, with their phase and location. Compare settlements
  and capacities with a hand estimate before trusting them.
- Mohr-Coulomb has one stiffness for loading and unloading; for excavations and tunnels prefer
  `hardening_soil` or `hs_small`, and say that an MC tunnel trough is too wide and shallow.
- Undrained soil builds excess pore pressure in plastic phases; only consolidation phases let it
  dissipate. Safety phases keep the undrained state of the phase they start from.
- Dynamics: use at least 8 to 10 elements per shortest wavelength (Vs / f_max).
- Do not rent a cloud GPU (`cloud_up`) unless the engineer allowed it; it costs money while it runs.

## 5. A minimal session

```text
new_project        {"template": "footing"}
update_soil_material {"material": 0, "name": "Dense sand", "E": 40000, "phi": 34, "psi": 4}
set_initial_phase  {"method": "k0", "water_level": -2}
update_phase       {"phase": "Footing load", "name": "Footing 100 kPa", "loads": [{"load": 0, "value": -100}]}
add_phase          {"name": "Footing 200 kPa", "loads": [{"load": 0, "value": -200}]}
add_phase          {"name": "Safety", "calc": "safety"}
set_mesh           {"element_size": 1.5}
validate           {}
calculate          {}
get_results        {"phase": "Footing 200 kPa", "quantity": "uz", "points": [[10, 10, 0]]}
show_picture       {"phase": "Footing 200 kPa", "quantity": "uz", "view": "iso", "cut": {"axis": "y", "at": 10}, "file": "uz.png"}
write_report       {"file": "report.pdf", "title": "Square footing", "notes": "..."}
save_project       {"path": "footing.tellus3d"}
```

## 6. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Client shows the server as failed | Wrong path, or the binary is not executable. Run the command by hand: it should wait silently on stdin. |
| "Tellus3D is not activated" | Activate the licence in the app or with `tellus3d --activate <key>`. |
| `calculate` hangs or reports a server error | `get_compute` shows a compute server that no longer answers; `set_compute` with `local`, or `calculate {"on": "local"}`. |
| Soil body collapses in the first steps | Check boundary conditions, a vertical cut in cohesionless soil, a load too close to a side, or flat elements (`set_mesh` warnings). |
| Results look tiny or huge | Check signs (loads negative downwards) and units (kPa, not MPa). |

## 7. Server instructions (as sent by `initialize`)


> Tellus3D: three-dimensional geotechnical finite element analysis (10-node tetrahedra; soil linear elastic, Mohr-Coulomb, Hardening Soil or HS small, drained, with a phreatic level; staged construction with soil volumes switched on and off; surface and point loads; safety by phi-c reduction; update_soil_material sets the model and its parameters; undrained soil builds excess pore pressure in plastic phases, which consolidation phases (calc consolidation, time_days) let dissipate by flow to the ground and excavated faces). Units: m, kN, kPa; x and y in plan, z upwards; a negative load acts downwards. The soil comes from boreholes: each has a plan position (x, y), a top level, a thickness per layer and optionally its ground water level (water_level), and the layer boundaries are interpolated in plan between the boreholes (sloping strata, layers that thin out with thickness 0). The ground water is one level z per phase, or 'boreholes': a phreatic surface through the boreholes' water levels, interpolated in plan (set_initial_phase / update_phase water_level). Soil volumes are boxes (min and max corners) over the layers with their own material: an excavation is a volume of the soil there that a phase switches off; an embankment or a fill is a volume above the ground that a phase switches on. Structures: plates (add_plate: walls and slabs on planes x, y or z = constant) and embedded piles (add_embedded_pile), switched on per phase; get_structure_forces gives their forces. TBM tunnels (add_tunnel): a bore along x or y excavated ring by ring, with the face support pressure, the shield, the grout pressure in the tail void and the jack thrust on the newest lining ring; add_tunnel adds one phase per ring (the machine advancing) and a finished phase. The sides of the model are fixed normally and the bottom fully. Typical flow: new_project -> set_extent, set_soil_layers (materials, layers, boreholes), add_soil_material / update_soil_material -> add_volume, add_load -> add_phase / update_phase per construction stage -> validate -> calculate -> get_results; show_picture and write_report in the Tellus3D chat. get_model returns the whole project as JSON and set_model edits any part of it. Model extent: the side boundaries must not affect the result: at least 3 times the slope height beyond crest and toe, 3 times the excavation depth from an excavation, and 3 times the width of a footing or embankment beyond it. Meshes: element_size sets the mesh; a fine 3D mesh takes minutes to calculate, so start coarse; with a compute server set (set_compute: a tellus3d-server on a machine with a GPU, get_compute shows it) calculate runs there and is many times faster. Tunnels: Mohr-Coulomb soil has one stiffness for loading and unloading, so the settlement trough over a tunnel is wider and shallower than measured (the sides may heave) and the volume loss is low. Dynamics (time in seconds): add_signal (harmonic, Ricker pulse, or a table / accelerogram file), Rayleigh damping per material (update_soil_material damping {xi, f1, f2} or rayleigh [alpha, beta]), then a phase with calc 'dynamic' and dynamic {time, dt, x_min .. y_max ('viscous', 'free-field', 'tied', 'none'), base ('viscous', 'none' = rigid: the record is the within motion, 'compliant': the outcrop motion), base_x / base_y / base_z (signal), base_scale (9.81 for g), loads [{load, signal, q}]}; set_monitors chooses the recorded points; get_dynamic returns their histories and response spectra; get_results peak_acceleration and peak_velocity map the peaks. Use at least 8 to 10 elements per shortest wavelength (Vs / f_max) and put free-field or viscous sides far enough away.

## 8. Tool reference

Server `tellus3d` 0.1.0, 47 tools.

### Project

#### `new_project`

Start a new model: 'footing' (a 2 x 2 m footing on sand over clay, the default), 'empty' (one borehole layer, no loads) or 'drawn' (no boreholes: the soil is only the clusters you add with add_cluster / add_cluster_from_section, as a drawn model in Tellus 2D; set_extent first).

| Parameter | Type | Meaning |
|---|---|---|
| `template` | `footing`, `empty`, `drawn` |  |

#### `open_project`

Open a .tellus3d project file.

| Parameter | Type | Meaning |
|---|---|---|
| `path` (required) | string |  |

#### `save_project`

Save the project as a .tellus3d file.

| Parameter | Type | Meaning |
|---|---|---|
| `path` | string |  |

#### `get_model`

The whole project as JSON (the .tellus3d format) and a summary.

No parameters.

#### `set_model`

Edit any part of the project JSON (merged into it; replace: true replaces it).

| Parameter | Type | Meaning |
|---|---|---|
| `model` (required) | object |  |
| `replace` | boolean |  |

#### `validate`

Check the model: the error that stops a calculation, and notes.

No parameters.

### Geometry and soil

#### `set_extent`

The model in plan: x_min, y_min, x_max, y_max [m].

| Parameter | Type | Meaning |
|---|---|---|
| `x_max` | number |  |
| `x_min` | number |  |
| `y_max` | number |  |
| `y_min` | number |  |

#### `add_soil_material`

Add a soil material (missing properties copy the first material).

| Parameter | Type | Meaning |
|---|---|---|
| `E` | number | kPa |
| `c` | number | kPa |
| `damping` | object | dynamic phases: Rayleigh damping from damping ratios: {xi (0.05), f1 [Hz] (1), f2 [Hz] (10)} or xi1, xi2 for different ratios at f1 and f2; sets 'rayleigh' |
| `drainage` | `drained`, `undrained` | undrained: excess pore pressure in plastic phases (Kw/n from nu_u = 0.495), dissipated by consolidation phases |
| `e50_ref` | number | Hardening Soil: secant stiffness at 50 % of failure in drained triaxial compression at sigma3 = p_ref, kPa |
| `eoed_ref` | number | tangent oedometer stiffness at sigma1 = p_ref, kPa |
| `eur_ref` | number | unloading-reloading stiffness at p_ref, kPa (typically 3 E50ref) |
| `g0_ref` | number | HS small: shear modulus at very small strains at p_ref, kPa (2.5 to 10 Gur,ref) |
| `gamma_07` | number | HS small: shear strain at which the secant shear modulus is 0.722 G0 (1e-4 to 3e-4) |
| `gamma_sat` | number |  |
| `gamma_unsat` | number | kN/m3 |
| `k` | number | both permeabilities, m/day |
| `k0` | number or null |  |
| `k0_nc` | number or null | K0 in normal consolidation; null: 1 - sin phi |
| `k_h` | number | horizontal permeability, m/day (consolidation) |
| `k_v` | number | vertical permeability, m/day |
| `kappa_star` | number | Soft Soil: modified swelling index, about 2 Cs/(2.3 (1 + e0)) |
| `lambda_star` | number | Soft Soil: modified compression index Cc/(2.3 (1 + e0)) |
| `m` | number | power of the stress dependency (0.5 sand to 1 soft clay) |
| `model` | `mohr_coulomb`, `linear_elastic`, `hardening_soil`, `hs_small`, `soft_soil`, `soft_soil_creep` | soft_soil uses lambda_star, kappa_star, nu_ur, k0_nc, ocr, pop with c, phi, psi as its failure criterion; soft_soil_creep adds mu_star and creeps over each phase's time_days (drained; there is no consolidation). hardening_soil uses e50_ref, eoed_ref, eur_ref, nu_ur, m, p_ref, k0_nc, r_f, ocr, pop with c, phi, psi as its failure criterion (E and nu are then not used); hs_small adds g0_ref and gamma_07. Unset parameters start from E50ref = E: Eoedref = E50ref, Eurref = 3 E50ref, nu_ur 0.2, m 0.5, G0ref = 2.5 Gur,ref, gamma_07 2e-4 |
| `mu_star` | number | Soft Soil Creep: modified creep index Calpha/(2.3 (1 + e0)), lambda*/mu* usually 15 to 25 |
| `name` (required) | string |  |
| `nu` | number |  |
| `nu_ur` | number |  |
| `ocr` | number | initial over-consolidation ratio |
| `p_ref` | number | reference stress, kPa (100) |
| `phi` | number | degrees |
| `pop` | number | initial pre-overburden pressure, kPa |
| `psi` | number |  |
| `r_f` | number | failure ratio (0.9) |
| `rayleigh` | array of number | dynamic phases: Rayleigh damping [alpha 1/s, beta s], C = alpha M + beta K |
| `unsaturated` | object or boolean | suction above the water level (off by default): false switches it off, true uses the defaults, or an object with the van Genuchten alpha [1/m] and n (> 1), s_res (residual saturation), l (Mualem, 0.5), porosity (null: gamma_unsat above the water; given: the unit weight follows the saturation) and suction_max [kPa] (the largest suction that counts, 100; null: no limit). Effective stress sigma' = sigma - Se p, so the strength gains Se s tan phi; steady seepage takes the relative permeability from the curve. Pore pressures are then positive (suction) above the water level. No wetting collapse |

#### `update_soil_material`

Change properties of a soil material.

| Parameter | Type | Meaning |
|---|---|---|
| `E` | number | kPa |
| `c` | number | kPa |
| `damping` | object | dynamic phases: Rayleigh damping from damping ratios: {xi (0.05), f1 [Hz] (1), f2 [Hz] (10)} or xi1, xi2 for different ratios at f1 and f2; sets 'rayleigh' |
| `drainage` | `drained`, `undrained` | undrained: excess pore pressure in plastic phases (Kw/n from nu_u = 0.495), dissipated by consolidation phases |
| `e50_ref` | number | Hardening Soil: secant stiffness at 50 % of failure in drained triaxial compression at sigma3 = p_ref, kPa |
| `eoed_ref` | number | tangent oedometer stiffness at sigma1 = p_ref, kPa |
| `eur_ref` | number | unloading-reloading stiffness at p_ref, kPa (typically 3 E50ref) |
| `g0_ref` | number | HS small: shear modulus at very small strains at p_ref, kPa (2.5 to 10 Gur,ref) |
| `gamma_07` | number | HS small: shear strain at which the secant shear modulus is 0.722 G0 (1e-4 to 3e-4) |
| `gamma_sat` | number |  |
| `gamma_unsat` | number | kN/m3 |
| `k` | number | both permeabilities, m/day |
| `k0` | number or null |  |
| `k0_nc` | number or null | K0 in normal consolidation; null: 1 - sin phi |
| `k_h` | number | horizontal permeability, m/day (consolidation) |
| `k_v` | number | vertical permeability, m/day |
| `kappa_star` | number | Soft Soil: modified swelling index, about 2 Cs/(2.3 (1 + e0)) |
| `lambda_star` | number | Soft Soil: modified compression index Cc/(2.3 (1 + e0)) |
| `m` | number | power of the stress dependency (0.5 sand to 1 soft clay) |
| `material` (required) | integer or string | index or name |
| `model` | `mohr_coulomb`, `linear_elastic`, `hardening_soil`, `hs_small`, `soft_soil`, `soft_soil_creep` | soft_soil uses lambda_star, kappa_star, nu_ur, k0_nc, ocr, pop with c, phi, psi as its failure criterion; soft_soil_creep adds mu_star and creeps over each phase's time_days (drained; there is no consolidation). hardening_soil uses e50_ref, eoed_ref, eur_ref, nu_ur, m, p_ref, k0_nc, r_f, ocr, pop with c, phi, psi as its failure criterion (E and nu are then not used); hs_small adds g0_ref and gamma_07. Unset parameters start from E50ref = E: Eoedref = E50ref, Eurref = 3 E50ref, nu_ur 0.2, m 0.5, G0ref = 2.5 Gur,ref, gamma_07 2e-4 |
| `mu_star` | number | Soft Soil Creep: modified creep index Calpha/(2.3 (1 + e0)), lambda*/mu* usually 15 to 25 |
| `name` | string |  |
| `nu` | number |  |
| `nu_ur` | number |  |
| `ocr` | number | initial over-consolidation ratio |
| `p_ref` | number | reference stress, kPa (100) |
| `phi` | number | degrees |
| `pop` | number | initial pre-overburden pressure, kPa |
| `psi` | number |  |
| `r_f` | number | failure ratio (0.9) |
| `rayleigh` | array of number | dynamic phases: Rayleigh damping [alpha 1/s, beta s], C = alpha M + beta K |
| `unsaturated` | object or boolean | suction above the water level (off by default): false switches it off, true uses the defaults, or an object with the van Genuchten alpha [1/m] and n (> 1), s_res (residual saturation), l (Mualem, 0.5), porosity (null: gamma_unsat above the water; given: the unit weight follows the saturation) and suction_max [kPa] (the largest suction that counts, 100; null: no limit). Effective stress sigma' = sigma - Se p, so the strength gains Se s tan phi; steady seepage takes the relative permeability from the curve. Pore pressures are then positive (suction) above the water level. No wetting collapse |

#### `set_soil_layers`

The soil profile: the layers' materials top down, and one or more boreholes, each with its plan position, top level and a thickness per layer (0 where a layer is missing). Boundaries are interpolated in plan between boreholes; the bottom is the lowest borehole bottom.

| Parameter | Type | Meaning |
|---|---|---|
| `boreholes` (required) | array of object |  |
| `layers` (required) | array of ['integer', 'string'] |  |

#### `add_volume`

A soil volume: a box (min and max corners) with its own material, over the layers. For an excavation, a volume of the soil there that a phase switches off; for an embankment or fill, one above the ground that a phase switches on. Not in place in the initial phase unless in_initial_phase.

| Parameter | Type | Meaning |
|---|---|---|
| `in_initial_phase` | boolean |  |
| `material` (required) | integer or string | index or name |
| `max` (required) | array of number | [x, y, z] in m |
| `min` (required) | array of number | [x, y, z] in m |
| `name` | string |  |

#### `add_cluster`

A drawn soil cluster: a polygon in plan ('plan' [[x, y], ...] or 'rect' [x0, y0, x1, y1]) between a bottom and a top surface, with its own material. A surface is a number (level z), "ground" (top of the borehole layers), {"ground": dz}, {"on": "Name", "face": "top"\|"bottom", "offset": dz} (build on an EARLIER cluster: a fill on top of it, a layer under it), {"points": [[x, y, z], ...]} (linear between them: sloping ground, a ramp) or {"section": {"along": "x", "points": [[x, z], ...]}} (a profile along x or y, the same across: a dam or embankment cross-section). Each vertical line must cross the cluster once (no overhangs). Clusters touching or overlapping share their mesh nodes; a later cluster lies over earlier ones and over the layers, so draw an excavation stage or a replaced zone as a cluster inside another. bottom defaults to "ground". in_initial_phase defaults to true when the cluster is not above the ground (it is existing soil) and false for fills above it. Use it instead of add_volume for anything that is not a box; a model may have no boreholes at all (new_project template "drawn").

| Parameter | Type | Meaning |
|---|---|---|
| `bottom` | object |  |
| `coarseness` | number | coarseness factor as in PLAXIS: its element size over the model's, 0.0625 to 8 (0.5: twice as fine) |
| `in_initial_phase` | boolean |  |
| `material` (required) | integer or string | index or name |
| `name` | string |  |
| `plan` | array of array |  |
| `rect` | array of number |  |
| `size` | number | its own element size, m |
| `top` (required) | object |  |

#### `add_cluster_from_section`

A drawn cluster from a polygon in a vertical section (as in Tellus 2D), extruded across it: 'along' is the section's horizontal axis ("x" or "y"), 'polygon' its points [[s, z], ...], and the cluster runs from 'from' to 'to' in the other axis. The polygon must be single-valued in z (no overhang): a dam, an embankment, a berm, a trench. For a dam crossing a valley, make the dam this way and then abutment clusters over its ends.

| Parameter | Type | Meaning |
|---|---|---|
| `along` (required) | `x`, `y` |  |
| `from` (required) | number |  |
| `in_initial_phase` | boolean |  |
| `material` (required) | integer or string | index or name |
| `name` | string |  |
| `polygon` (required) | array of array |  |
| `to` (required) | number |  |

#### `update_cluster`

Change a cluster (by name or index): name (the clusters building on it follow), material, plan or rect, top, bottom (surfaces as in add_cluster), size (null: the model's).

| Parameter | Type | Meaning |
|---|---|---|
| `bottom` | object |  |
| `cluster` (required) | integer or string | index or name |
| `coarseness` | object |  |
| `material` | integer or string | index or name |
| `name` | string |  |
| `plan` | array |  |
| `rect` | array |  |
| `size` | object |  |
| `top` | object |  |

#### `delete_cluster`

Delete a cluster (by name or index) and its staging; refused while another cluster builds on it.

| Parameter | Type | Meaning |
|---|---|---|
| `cluster` (required) | integer or string | index or name |

#### `split_cluster`

Split a cluster in two, both staged as it was: by a straight 'line' [[x, y], [x, y]] in plan (the part right of the line, looking from the first point to the second, becomes a new cluster), or at a 'level' z (the part above becomes a new cluster: dam lifts, excavation stages). The new part is drawn right after the original and covers it there; the original keeps its shape, so clusters building on it are unchanged. new_name names the new part.

| Parameter | Type | Meaning |
|---|---|---|
| `cluster` (required) | integer or string | index or name |
| `level` | number |  |
| `line` | array |  |
| `new_name` | string |  |

#### `bring_to_front`

Draw a cluster last, so it lies over every other where they overlap (its staging moves with it).

| Parameter | Type | Meaning |
|---|---|---|
| `cluster` (required) | integer or string | index or name |

#### `recluster`

Intersect and recluster, as in PLAXIS: where a cluster drawn later reaches beyond an earlier one it overlaps (in plan and in height), the part over the earlier one becomes a cluster of its own ('B in A'), staged as B was, so the parts can be switched on and off apart. Running it again adds nothing.

No parameters.

#### `list_clusters`

The clusters: name, index, material, box or drawn, polygon, top and bottom, z range, plan area, what each builds on, in the initial phase or not. Use the names to build on a cluster or to stage it.

No parameters.

#### `cluster_at`

What soil is at a point [x, y, z]: the cluster (the last drawn one containing it) or the layer, or none.

| Parameter | Type | Meaning |
|---|---|---|
| `point` (required) | array of number | [x, y, z] in m |

#### `set_boundaries`

The boundary conditions. 'sides': per side of the model {x_min, x_max, y_min, y_max, bottom} a condition: normal (roller: no displacement across it; the default of the sides), horizontal (no horizontal displacement, free to settle), fixed (no displacement; the default of the bottom) or free. 'add': boundaries on vertical faces of the soil, each {name, line: [[x, y], ...] in plan (along a cluster's edge for drawn soil with an irregular outline), z: [bottom, top] (default the whole height), condition}; on a face not along x or y, normal is applied as horizontal. 'remove': a boundary's name or index. Faces of the soil with no boundary are free.

| Parameter | Type | Meaning |
|---|---|---|
| `add` | array |  |
| `remove` | object |  |
| `sides` | object |  |

### Loads and structures

#### `add_load`

A load: kind 'surface' (a uniform traction on the horizontal rectangle rect [x0, y0, x1, y1] at level z, default the ground), 'side' (a uniform traction on a vertical rectangle: on a model boundary with side x_min, x_max, y_min or y_max, or on the face x = at or y = at with axis x or y; over span [a, b] along the other horizontal axis (default the model's width) and z_range [z0, z1] (default the whole height); its support must leave the load's direction free: set_boundaries side 'free') or 'point' (a force at 'at'). direction [dx, dy, dz] is the direction of a positive value (any vector, made a unit one): default vertical [0, 0, 1] for surface and point loads (negative acts downwards), the outward normal for a side load (negative presses on the soil). Its value is set per phase (update_phase loads): kPa for surface and side loads, kN for point loads.

| Parameter | Type | Meaning |
|---|---|---|
| `at` | object | point: [x, y, z]; side with axis: the face's coordinate [m] |
| `axis` | `x`, `y` |  |
| `direction` | array of number | [x, y, z] in m |
| `kind` | `surface`, `side`, `point` |  |
| `name` | string |  |
| `rect` | array of number |  |
| `side` | `x_min`, `x_max`, `y_min`, `y_max` |  |
| `span` | array of number |  |
| `z` | number |  |
| `z_range` | array of number |  |

#### `add_plate`

A plate (diaphragm wall, sheet pile wall, slab): a rectangle on the plane normal to 'axis' at 'at' (x: a wall in the y-z plane, y: a wall in the x-z plane, z: a horizontal slab), from 'lo' to 'hi' in the other two coordinates in x, y, z order (for axis x: [y, z]). Thickness d [m], E [kPa], nu, weight w [kN/m2]. An interface between the plate and the soil: 'interface' {r_inter, G [kPa], nu, thickness [m], k_n, k_s [kN/m3], c [kPa], phi [deg], tension [kPa]} (every value optional; what is not given follows from the soil and r_inter, default 1: G_i = r_inter^2 G_soil, k_n = Eoed_i/t_v, k_s = G_i/t_v, c_i = r_inter c', tan phi_i = r_inter tan phi'), or just 'r_inter'; the plate then gets its own nodes joined to the soil by springs with Coulomb strength, gaping past the tensile strength where the soil is on one side only. Without one it shares the soil's nodes; switch it on per phase (update_phase plates).

| Parameter | Type | Meaning |
|---|---|---|
| `E` | number |  |
| `at` (required) | number |  |
| `axis` (required) | `x`, `y`, `z` |  |
| `d` | number |  |
| `hi` (required) | array of number |  |
| `interface` | object or boolean | interface between the structure and the soil; every value optional, the rest from the soil and r_inter (true: all from the soil; false: none) |
| `lo` (required) | array of number |  |
| `name` | string |  |
| `nu` | number |  |
| `r_inter` | number |  |
| `w` | number |  |

#### `add_embedded_pile`

An embedded pile (a beam tied to the soil around it by skin and base springs) from head to tip [x, y, z]: diameter d [m], E [kPa], weight w [kN/m], skin resistance t_top at the head to t_bot at the tip [kN/m], base resistance f_max [kN]. A point load at its head acts on the pile. Switch it on per phase (update_phase piles).

| Parameter | Type | Meaning |
|---|---|---|
| `E` | number |  |
| `d` | number |  |
| `f_max` | number |  |
| `head` (required) | array of number | [x, y, z] in m |
| `name` | string |  |
| `t_bot` | number |  |
| `t_top` | number |  |
| `tip` (required) | array of number | [x, y, z] in m |
| `w` | number |  |

#### `add_tunnel`

A TBM tunnel driven along 'axis' (x or y) from 'start' to 'end' [m], its axis at 'center' [across, z] (across: y for a drive along x, x for one along y), 'diameter' [m], excavated in rings of 'ring' m. Segment lining: lining_d [m], lining_E [kPa], lining_nu, lining_w [kN/m2]; shield: shield_d, shield_E, shield_nu, shield_w (the machine's weight over its skin), shield_rings (its length in rings). The machine: face_pressure at the axis [kPa] rising by face_gradient [kPa/m] with depth, grout_pressure in the tail void (the ring behind the shield) [kPa], thrust of the jacks on the newest lining ring [kN in all], contraction Cref [%] of the shield (its taper: the reduction of the bore's cross-section area, applied as a hoop strain of the shield skin), an interface between the lining and shield and the soil: 'interface' {r_inter, G, nu, thickness, k_n, k_s, c, phi, tension} as for add_plate, or just 'r_inter' (none: the shells share the soil's nodes). Adds one phase per ring and a finished phase after the last phase (add_phases false: none). Start the drive at a model side.

| Parameter | Type | Meaning |
|---|---|---|
| `add_phases` | boolean |  |
| `axis` | `x`, `y` |  |
| `center` (required) | array of number |  |
| `contraction` | number |  |
| `diameter` (required) | number |  |
| `end` (required) | number |  |
| `face_gradient` | number |  |
| `face_pressure` | number |  |
| `grout_pressure` | number |  |
| `interface` | object or boolean | interface between the structure and the soil; every value optional, the rest from the soil and r_inter (true: all from the soil; false: none) |
| `lining_E` | number |  |
| `lining_d` | number |  |
| `lining_nu` | number |  |
| `lining_w` | number |  |
| `name` | string |  |
| `r_inter` | number |  |
| `ring` | number |  |
| `shield_E` | number |  |
| `shield_d` | number |  |
| `shield_nu` | number |  |
| `shield_rings` | integer |  |
| `shield_w` | number |  |
| `start` (required) | number |  |
| `thrust` | number |  |

#### `add_tunnel_phases`

Add one phase per ring of a tunnel (from where the last phase left it) and a finished phase.

| Parameter | Type | Meaning |
|---|---|---|
| `tunnel` (required) | integer or string | index or name |

#### `add_drains`

Prefabricated vertical drains (PVD) or wells over a rectangle 'rect' [x0, y0, x1, y1] in a square or triangular 'pattern' of 'spacing' [m], from 'top' (default the ground) down to 'bottom' [m]. mode explicit: each drain a line of nodes held at the drain's pore pressure (0, or the vacuum), the mesh follows the drains (fine for a few drains or a unit cell); mode equivalent (default): the treated zone's vertical permeability is raised (Chai et al. 2001) with drain diameter dw [m, 0.066], smear ratio ds/dw [3], kh_ks of the smear zone [3] and discharge capacity qw [m3/day, 100]. Drains act in consolidation phases; vacuum [kPa] per phase (update_phase drains) holds the drains and the ground surface over the rectangle (the membrane) at the suction. installed_from_phase: the first phase with the drains.

| Parameter | Type | Meaning |
|---|---|---|
| `bottom` (required) | number |  |
| `dw` | number |  |
| `installed_from_phase` | integer |  |
| `kh_ks` | number |  |
| `mode` | `equivalent`, `explicit` |  |
| `name` | string |  |
| `pattern` | `square`, `triangular` |  |
| `qw` | number |  |
| `rect` (required) | array of number |  |
| `smear_ratio` | number |  |
| `spacing` (required) | number |  |
| `top` | number |  |

### Water and phases

#### `set_initial_phase`

The initial phase: method k0 (level ground) or gravity (sloping ground), and the ground water: a level z, or "boreholes" for the surface through the boreholes' water levels (interpolated in plan); or a measured 'pore_pressure_profile' [[z, u kPa], ...] from the top down (linear between the points, zero above the first, the last gradient below the last; for every phase, e.g. drawdown from deep wells; [] removes it).

| Parameter | Type | Meaning |
|---|---|---|
| `free_water_level` | number or null | level z of open water (river, lake, sea) standing on the ground: its pressure acts on every exposed soil face below it in all phases, so ground dredged or excavated under water keeps the water's weight; null: none (dry or dewatered excavations) |
| `method` | `k0`, `gravity` |  |
| `pore_pressure_profile` | array of array |  |
| `water_level` | number or string |  |

#### `add_phase`

Add a construction phase after the last (it copies the last phase's soil, loads and water; then the changes given here).

| Parameter | Type | Meaning |
|---|---|---|
| `calc` | `plastic`, `consolidation`, `safety`, `dynamic` | consolidation: coupled consolidation over time_days (the phase's changes applied over that time); dynamic: a time history (Newmark) with the settings in 'dynamic' |
| `drains` | array of object | vertical drains: installed in this phase, and the vacuum [kPa] (consolidation phases only; carried to later phases) |
| `dynamic` | object | dynamic phase settings (merged into the phase's; giving them makes the phase dynamic): time [s] (the dynamic time), dt [s] (null: from the signals), x_min, x_max, y_min, y_max ('viscous' default, 'free-field', 'tied' (in pairs), 'none'), base ('viscous' default, 'none' = rigid base: the earthquake is the within motion, 'compliant': the earthquake is the outcrop motion entering through dashpots), base_x, base_y, base_z (signal index or name of the base acceleration), base_scale (m/s2 per signal unit, 9.81 for records in g), loads [{load, signal, q: [qx, qy, qz]}] (dynamic load components: amplitude x signal, kPa or kN), newmark [beta, gamma] (0.25, 0.5), relaxation [C1, C2] (1, 1), bedrock [gamma kN/m3, Vs, Vp m/s] below a compliant base (default the soil at the base) |
| `layers` | array of object |  |
| `loads` | array of object |  |
| `name` | string |  |
| `piles` | array of object |  |
| `plates` | array of object |  |
| `start_from` | integer or string or null |  |
| `time_days` | number | the phase's duration in days: Soft Soil Creep creeps over it (drained) |
| `tunnels` | array of object |  |
| `volumes` | array of object |  |
| `water_level` | number or string | the phreatic level: a level z [m], or "boreholes" for the surface through the boreholes' water levels |

#### `update_phase`

Change a phase: calculation type, the phase it starts from, water level, load values, volumes and layers in place.

| Parameter | Type | Meaning |
|---|---|---|
| `calc` | `plastic`, `consolidation`, `safety`, `dynamic` | consolidation: coupled consolidation over time_days (the phase's changes applied over that time); dynamic: a time history (Newmark) with the settings in 'dynamic' |
| `drains` | array of object | vertical drains: installed in this phase, and the vacuum [kPa] (consolidation phases only; carried to later phases) |
| `dynamic` | object | dynamic phase settings (merged into the phase's; giving them makes the phase dynamic): time [s] (the dynamic time), dt [s] (null: from the signals), x_min, x_max, y_min, y_max ('viscous' default, 'free-field', 'tied' (in pairs), 'none'), base ('viscous' default, 'none' = rigid base: the earthquake is the within motion, 'compliant': the earthquake is the outcrop motion entering through dashpots), base_x, base_y, base_z (signal index or name of the base acceleration), base_scale (m/s2 per signal unit, 9.81 for records in g), loads [{load, signal, q: [qx, qy, qz]}] (dynamic load components: amplitude x signal, kPa or kN), newmark [beta, gamma] (0.25, 0.5), relaxation [C1, C2] (1, 1), bedrock [gamma kN/m3, Vs, Vp m/s] below a compliant base (default the soil at the base) |
| `layers` | array of object |  |
| `loads` | array of object |  |
| `name` | string |  |
| `phase` (required) | integer or string | index or name |
| `piles` | array of object |  |
| `plates` | array of object |  |
| `start_from` | integer or string or null |  |
| `time_days` | number | the phase's duration in days: Soft Soil Creep creeps over it (drained) |
| `tunnels` | array of object |  |
| `volumes` | array of object |  |
| `water_level` | number or string | the phreatic level: a level z [m], or "boreholes" for the surface through the boreholes' water levels |

#### `delete_phase`

Remove a phase.

| Parameter | Type | Meaning |
|---|---|---|
| `phase` (required) | integer or string | index or name |

#### `set_drainage_boundaries`

Which model sides drain in consolidation phases (true: open, excess pore pressure 0); the ground surface and excavated faces always drain, the sides and bottom are closed by default.

| Parameter | Type | Meaning |
|---|---|---|
| `bottom` | boolean |  |
| `x_max` | boolean |  |
| `x_min` | boolean |  |
| `y_max` | boolean |  |
| `y_min` | boolean |  |

### Dynamics

#### `add_signal`

A time function for dynamic phases: kind 'harmonic' (amplitude, frequency [Hz], phase [deg]), 'ricker' (a wavelet of peak amplitude and central frequency, centred at t0 [s]) or 'table' (points [[t, value], ...], or a record 'file': PEER .AT2, two columns t value, or one value per line with 'dt'; 'scale' multiplies the values; drift_correction removes a linear baseline so the velocity and displacement end at zero). A base acceleration is the signal times the phase's base_scale (9.81 for a record in g).

| Parameter | Type | Meaning |
|---|---|---|
| `amplitude` | number |  |
| `drift_correction` | boolean |  |
| `dt` | number |  |
| `file` | string |  |
| `frequency` | number |  |
| `kind` | `harmonic`, `ricker`, `table` |  |
| `name` | string |  |
| `phase` | number |  |
| `points` | array of array |  |
| `scale` | number |  |
| `t0` | number |  |

#### `set_monitors`

Points whose displacement, velocity and acceleration dynamic phases record at every time step (the nearest nodes). Without them the surface and the base at the middle of the model are recorded.

| Parameter | Type | Meaning |
|---|---|---|
| `points` (required) | array of array |  |

#### `get_dynamic`

The time histories of a dynamic phase (default the last) at the monitored nodes: peak accelerations, velocities, the series (t, a_x, a_y, a_z, v_x, u_x; thinned to max_points) and with spectrum: true the response spectra of a_x and of the input (pseudo-acceleration, damping 0.05 or 'damping').

| Parameter | Type | Meaning |
|---|---|---|
| `damping` | number |  |
| `max_points` | integer |  |
| `phase` | integer or string | index or name |
| `series` | boolean |  |
| `spectrum` | boolean |  |

### Mesh and calculation

#### `set_mesh`

The target element size [m], or an element distribution as in PLAXIS (very_coarse 2, coarse 1.5, medium 1, fine 0.7, very_fine 0.5 times a twentieth of the model diagonal); a cluster's coarseness factor scales it there, loads and structures take half. Returns the element and node counts and mesh warnings (clusters with no elements, flat elements). Coarse first: a fine 3D mesh takes minutes.

| Parameter | Type | Meaning |
|---|---|---|
| `distribution` | `very_coarse`, `coarse`, `medium`, `fine`, `very_fine` |  |
| `element_size` | number |  |

#### `calculate`

Mesh and calculate all phases: per phase whether it converged, its steps, the largest displacement and settlement, and the factor of safety of safety phases. on 'local' calculates on this computer this time even when a compute server is set (the setting is kept); otherwise it runs where get_compute says.

| Parameter | Type | Meaning |
|---|---|---|
| `on` | `local`, `server` |  |

#### `get_compute`

Where calculate runs now, and whether that machine has a GPU.

No parameters.

#### `set_compute`

Where calculate runs: the URL (http://host:port) and token of a tellus3d-server, such as one started on a cloud GPU with cloud/vast_gpu.sh, or 'local' for this computer. Kept for the app and later sessions.

| Parameter | Type | Meaning |
|---|---|---|
| `token` | string |  |
| `url` (required) | string |  |

#### `cloud_status`

The cloud GPU: whether the engineer lets you rent one, the price cap, the box running now and where calculate runs.

No parameters.

#### `cloud_up`

Rents a cloud GPU (Vast.ai, or the engineer's own cloud script), builds and starts tellus3d-server on it and makes calculate run there; about 10 minutes. Only when the engineer allows it (cloud_status), at most at their price cap; say the price in your answer. Worth it for large meshes or many phases; a small model calculates faster on this computer (calculate on 'local'). The box is destroyed when your run ends if the engineer chose that; otherwise call cloud_down when done.

No parameters.

#### `cloud_down`

Destroys the cloud box (it costs money while it runs); calculations run on this computer again.

No parameters.

### Results and output

#### `get_results`

A result of the last calculation: max/min with location, or values at points (nearest node).

| Parameter | Type | Meaning |
|---|---|---|
| `phase` | integer or string | index or name |
| `points` | array of array |  |
| `quantity` | `deformed_mesh`, `utot`, `ux`, `uy`, `uz`, `phase_utot`, `sig_xx`, `sig_yy`, `sig_zz`, `p_mean`, `q`, `pore_pressure`, `excess_pore_pressure`, `groundwater_head`, `plastic_points`, `peak_acceleration`, `peak_velocity` |  |

#### `get_structure_forces`

Forces of the plates and piles in a phase: per plate the largest moment, membrane and shear forces per metre; per pile the axial force and moment along it from the head, the skin and base forces and the head settlement.

| Parameter | Type | Meaning |
|---|---|---|
| `phase` | integer or string | index or name |

#### `show_picture`

Show the engineer a picture of a result in the Tellus3D chat, under your reply (after calculate). Outside the chat, give 'file' to write it as a PNG instead.

| Parameter | Type | Meaning |
|---|---|---|
| `cut` | object | a section: the side beyond 'at' is hidden, so the cut face shows the inside |
| `file` | string | outside the Tellus3D chat: the PNG to write |
| `phase` | integer or string | index or name |
| `quantity` (required) | `deformed_mesh`, `utot`, `ux`, `uy`, `uz`, `phase_utot`, `sig_xx`, `sig_yy`, `sig_zz`, `p_mean`, `q`, `pore_pressure`, `excess_pore_pressure`, `groundwater_head`, `plastic_points`, `peak_acceleration`, `peak_velocity` |  |
| `scale` | number | deformed_mesh only: the displacement scale (default: the largest displacement drawn as 6 % of the model; 0: the mesh as built, coloured by material, e.g. to show a phase's geometry) |
| `view` | `iso`, `top`, `front`, `side` |  |
| `width` | integer | PNG width in pixels (1600) |

#### `write_animation`

An animation of a result over the phases (one frame per phase, the same colour scale throughout): PNG frames, and an MP4 when ffmpeg is installed. For a tunnel drive, uz with a cut through the axis shows the machine advancing.

| Parameter | Type | Meaning |
|---|---|---|
| `cut` | object |  |
| `file` | string | the .mp4 to write (outside the Tellus3D chat); the frames go in a folder beside it |
| `fps` | integer |  |
| `quantity` (required) | `deformed_mesh`, `utot`, `ux`, `uy`, `uz`, `phase_utot`, `sig_xx`, `sig_yy`, `sig_zz`, `p_mean`, `q`, `pore_pressure`, `excess_pore_pressure`, `groundwater_head`, `plastic_points`, `peak_acceleration`, `peak_velocity` |  |
| `range` | array of number | a fixed colour scale [low, high] (values beyond take the end colours); default the range over all frames |
| `view` | `iso`, `top`, `front`, `side` |  |
| `width` | integer |  |

#### `write_report`

Write a PDF calculation report: the model, soil materials, volumes and loads, the phases with their results, the pictures given and your notes. In English. Calculate first so it holds the results.

| Parameter | Type | Meaning |
|---|---|---|
| `file` | string | where to write it (outside the Tellus3D chat) |
| `notes` | string | one point per line: assumptions, results with numbers from the tools, checks against design requirements, conclusion |
| `pictures` | array of object |  |
| `title` | string |  |

