# VisuLab

Web-based demo scenario designer: build infrastructure topologies graphically (Veeam components, hypervisors, zones, links) before preparing and provisioning the actual machines.

## Usage

Open `visulab.html` in Chrome or Edge (single file, no installation, no dependencies).

- **Library**: drag and drop Veeam components (VBR, Proxy, Repository…), hypervisors (ESXi, Hyper-V, Proxmox VE), infrastructure (VM, Kubernetes, Container, Database, immutable S3…), zones (Zone, Datacenter, Room) and shapes.
- **Links**: drag from an object's green handle to another object.
- **Smart links**: right-angle connectors that go around icons and captions, avoid crossing and overlapping other links, and spread links that share a side of an object. Always on in the Veeam layout; in Classic, toggle with the **⤷ Smart links** button (bottom right, saved in the scenario as `routing`). Links re-route live while you drag.
- **Properties**: name, IP, role, OS, description, colors — the right panel opens when you click an object or link and closes when you click empty space (or ✕).
- **Library width**: drag the library's right edge to resize it (more icons per row); double-click the edge to reset.
- **Multi-select**: marquee drag or Shift+click, then align/distribute.
- **Scenarios**: 📁 button to pick a working folder; direct JSON save (`Ctrl+S`), history in the left column, import/export.
- **Privacy mode** (👁): hides the scenario list while screen sharing.
- **Export**: PNG image of the diagram.

## Layouts & dark mode

- **Classic | Veeam** switch (header): same scenario, two renderings. *Veeam* follows the Technical Diagrams guideline (Veeam Technical Icons, right-angle 1 pt connectors, areas with 3 styles, numbered steps, captions under icons).
- Scenario JSON files are interchangeable between both views: `type` is always a Classic type, the optional `vIcon` holds the exact Veeam icon, and `view` remembers the last layout.
- 🌙/☀️ button: dark mode for the whole application (exports are always rendered in light).

## Veeam icons — ownership notice

The Veeam Technical Icons embedded in `visulab.html` are © Veeam Software, all rights reserved. They are the property of Veeam and are **not** covered by this project's MIT license; they are used under the terms of Veeam's publicly available icon pack. A build without the icon data block still works (Classic layout only; the Veeam layout is disabled).

## Structure

- `visulab.html` — the complete application (HTML/CSS/JS, dependency-free)

Scenarios are saved as JSON files in the working folder chosen via the 📁 button — they stay local and are not versioned in this repository.

## Credits

- Chourouk Lahiani — author
- Claude (Anthropic) — AI pair programmer (Veeam layout, dark mode, docs)
