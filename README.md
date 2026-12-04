# Codex Pet Cat

Two custom animated pets for Codex: **Difei** and **Mochi Ragdoll Pixel**.

## Pet gallery

<table>
  <tr>
    <td align="center">
      <img src="./face-foot-pet/preview.png" alt="Difei pet preview" width="192">
    </td>
    <td align="center">
      <img src="./mochi-ragdoll-pixel/preview.png" alt="Mochi Ragdoll Pixel pet preview" width="192">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Difei</strong></td>
    <td align="center"><strong>Mochi Ragdoll Pixel</strong></td>
  </tr>
  <tr>
    <td align="center">A playful, exaggerated character with a worried smile and an oversized bare sole.</td>
    <td align="center">A fluffy pixel-art ragdoll cat with blue eyes, a teal scarf, and a natural fluffy tail.</td>
  </tr>
</table>

## Installation

### Install both pets

Clone this repository:

```powershell
git clone https://github.com/Ruaishen/codex-pet-cat.git
Set-Location codex-pet-cat
```

Copy both pet folders into your Codex pets directory:

```powershell
$petsPath = Join-Path $env:USERPROFILE ".codex\pets"
New-Item -ItemType Directory -Path $petsPath -Force | Out-Null

Copy-Item -LiteralPath ".\face-foot-pet" `
  -Destination (Join-Path $petsPath "face-foot-pet") -Recurse -Force

Copy-Item -LiteralPath ".\mochi-ragdoll-pixel" `
  -Destination (Join-Path $petsPath "mochi-ragdoll-pixel") -Recurse -Force
```

Restart Codex after copying the folders, then select the pet you want to use from the pet settings.

### Install one pet only

To install Difei:

```powershell
$petsPath = Join-Path $env:USERPROFILE ".codex\pets"
New-Item -ItemType Directory -Path $petsPath -Force | Out-Null
Copy-Item -LiteralPath ".\face-foot-pet" `
  -Destination (Join-Path $petsPath "face-foot-pet") -Recurse -Force
```

To install Mochi Ragdoll Pixel:

```powershell
$petsPath = Join-Path $env:USERPROFILE ".codex\pets"
New-Item -ItemType Directory -Path $petsPath -Force | Out-Null
Copy-Item -LiteralPath ".\mochi-ragdoll-pixel" `
  -Destination (Join-Path $petsPath "mochi-ragdoll-pixel") -Recurse -Force
```

## KuroCat edition (macOS)

A native `.kurocat` adaptation of **Mochi Ragdoll Pixel** is also available for [KuroCat](https://github.com/chanke17/KuroCat) (`>= 1.4.6`).

<p align="center">
  <img src="./kurocat/mochi-ragdoll-preview.png" alt="Mochi Ragdoll KuroCat preview" width="280">
</p>

To install in KuroCat:

1. Download [`kurocat/mochi-ragdoll.kurocat`](./kurocat/mochi-ragdoll.kurocat).
2. Double-click the `.kurocat` file or drag and drop it onto your KuroCat desktop pet window.

## Repository structure

```text
codex-pet-cat/
├── face-foot-pet/
│   ├── pet.json
│   ├── preview.png
│   └── spritesheet.webp
├── mochi-ragdoll-pixel/
│   ├── pet.json
│   ├── preview.png
│   └── spritesheet.webp
├── kurocat/
│   ├── mochi-ragdoll.kurocat
│   └── mochi-ragdoll-preview.png
└── README.md
```

Each pet package contains:

- `pet.json`: pet metadata and spritesheet configuration.
- `preview.png`: lightweight pet preview used by this README.
- `spritesheet.webp`: transparent animated sprite atlas.

## Notes

- These pets use the standard 8-column × 9-row Codex pet spritesheet format.
- Do not rename a pet directory unless you also update the `id` in its `pet.json` file.
- Existing folders with the same names will be overwritten by the PowerShell installation commands above.
