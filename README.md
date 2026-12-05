<div align="center">
  <a href="https://youtu.be/Qq4_sqlvCBc">
    <img src="https://img.youtube.com/vi/Qq4_sqlvCBc/0.jpg" alt="Forma GitHub: 1.7MB AI Beats Blender Locally on CPU! (77x Faster 3D Modeling)">
  </a>
  <h3>📺 <a href="https://youtu.be/Qq4_sqlvCBc">Watch the full tutorial on YouTube</a></h3>
</div>

# Forma — Pure-Rust 3D CAD Engine for AI Agents

[![License](https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg)](https://github.com/wrong-nebula/forma/blob/main/LICENSE)
[![Binary Size](https://img.shields.io/badge/Native_Binary-1.7_MB-ff7849.svg)](https://github.com/wrong-nebula/forma)
[![WASM Size](https://img.shields.io/badge/WASM_npm-0.8_MB-7ae08c.svg)](https://www.npmjs.com/package/forma-3d)
[![Cold Start](https://img.shields.io/badge/Cold_Start-16.9_ms-ffd400.svg)](https://github.com/wrong-nebula/forma)

> **Forma** replaces heavy 953 MB headless Blender installs and brittle `bpy` scripts with a 1.7 MB native Rust / 0.8 MB WebAssembly 3D engine driven by declarative `Forma-Pipe` syntax, semantic edge/face selectors, and a 4-tool stdio MCP server.

---

## 📊 Production Test Workflows

| Workflow | Capability Tested | Input Artifact | Expected Deliverable |
|---|---|---|---|
| Mesh Surgeon & Remixer | Decimates polygons, cuts holes, and adds threads | Rough high-polygon test bracket 3D mesh | Watertight 3D web model with triangle metrics |
| Multi-Part Assembly & Collision Check | Aligns four parts and verifies zero collisions | Millimeter gearbox housing, shaft, gear, and cover | Interactive 3D assembly viewer with contact table |
| 5-Variant Drone Frame Configurator | Batch-builds five drone chassis in milliseconds | Five drone frame specs in tabular CSV | Five-variant 3D drone configurator with blueprints |

---

## 🤖 Antigravity Agent Prompts

### 1. Setup & Build Inputs Prompt (Run First)

```text
Set up the Forma 3D engine in this Windows workspace and generate all test input files yourself:
1. Run npx -y forma-3d --version and npx -y forma-3d spec to check Node.js and download the engine.
2. Add the MCP server (npx -y -p forma-3d forma-3d-mcp) to the Google Antigravity MCP config.
3. Download https://githubusercontent.com and save it to .agent/skills/forma/SKILL.md.
4. Create inputs and outputs folders.
```

### Test 1 Prompt (Mesh Surgeon & Remixer)

```text
Load the test bracket from inputs, inspect it in Forma, reduce polygons by 65%, cut a center hole with four radial bolt holes, and add helical threads. Verify it is watertight, then save the final 3D web model, a four-view render, and a 2D blueprint in outputs. Build a Google model-viewer webpage in outputs displaying the rotatable 3D model, render, blueprint, before-and-after triangle counts, and execution time in milliseconds.
```

### Test 2 Prompt (Multi-Part Assembly & Collision Check)

```text
Model a four-part millimeter gearbox assembly in Forma (hollowed base housing with standoffs, input shaft, spur gear, and vented top cover) using distinct metal and plastic materials, align all parts, and run a lint check to confirm zero collisions. Save the combined 3D web model, a four-view studio render, and a 2D blueprint in outputs. Build a Google model-viewer webpage in outputs showing the rotatable assembly, studio render, blueprint, and a zero-collision contact table.
```

### Test 3 Prompt (5-Variant Drone Chassis Configurator)

```text
Batch-process all five drone frame sizes from the inputs CSV in Forma with dual carbon decks, anodized standoffs, swept arms, motor bells, propellers, and prop ducts while timing the run in milliseconds, confirming every part is watertight. Save all five 3D web models and 2D blueprints in outputs, and build a Google model-viewer configurator webpage in outputs with buttons to switch between each live 3D drone chassis, blueprint, volume stats, and the batch timer.
```

---

## 🎯 Practical Use Cases

- 🔧 **Automated Mesh Repair & Remeshing**: Decimate heavy scanned or legacy `.obj` meshes, cut parametric bores, and verify watertightness in milliseconds.
- ⚙️ **Multi-Part Mechanical Assemblies**: Align housings, gears, shafts, and covers with automated `clearance()` and lint collision checks.
- 📐 **Batch Parametric Configurators**: Generate dozens of NEMA brackets, flanges, or enclosures from CSV specs with instant 2D SVG blueprints.
- 🤖 **Zero-Retry Local LLM CAD**: Pair `grammar/forma_pipe.gbnf` with local models to enforce syntactically valid 3D modeling pipelines on the first try.
- ☁️ **Edge & Browser 3D Microservices**: Embed the 0.8 MB `forma.wasm` runtime inside Cloudflare Workers, Node.js, or browser apps with ~61 MB peak RAM.

---

## 🗺️ Future Feature Roadmap

- 🖨️ **DFM & Multi-Color 3MF (`forma-print`)**: Automated overhang, wall-thickness, and multi-material slicing checks prior to export.
- 🎮 **Unreal Engine & OpenUSD Bridge (`forma-ue`)**: Direct `.usd`/`.usda` scene graph exports with LOD chains and collision hulls.
- 🧱 **Topology Retopology & Quad Remeshing (`retopo`)**: Clean quad-dominant surface remeshing for downstream subdivision workflows.
- 🎨 **Expanded Studio Shading**: Additional procedural surface finishes and multi-light studio presets for zero-GPU PNG previews.

---

## ⚙️ Optional: Manual Setup (Windows PowerShell & MCP)

If you prefer manual verification instead of running the Setup & Build Inputs Prompt above:

```powershell
npx -y forma-3d --version
npx -y forma-3d spec
```

Register Forma's 4-tool MCP server (`forma-3d-mcp`) in your Google Antigravity MCP configuration:

```json
{
  "mcpServers": {
    "forma": {
      "command": "npx",
      "args": ["-y", "-p", "forma-3d", "forma-3d-mcp"]
    }
  }
}
```

---

**Keywords:** forma blender, ai 3d modeling, forma 3d, forma vs blender, forma rust, forma ai, meshy ai alternative, claude code 3d modeling, ai agent 3d modeling, forma github, forma mcp, forma cli, rust 3d engine, blender bpy alternative
