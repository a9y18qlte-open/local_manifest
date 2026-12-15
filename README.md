# a9y18qlte local_manifest

Local manifest files for building Android ROMs on Samsung Galaxy A9 2018 (`a9y18qlte`).

## Available Manifests

| Manifest | Target | Kernel |
| --- | --- | --- |
| `lineage-23.2.xml` | LineageOS 23.2 | 4.19 (`lineage-23.2`) |
| `lineage-24.0.xml` | LineageOS 24.0 | 4.19 (`lineage-23.2`) |
| `lineage-24.0-mainline.xml` | LineageOS 24.0 Mainline (`lineage_a9y18qlte_mainline`) | 6.18 ACK (`android17-6.18`) |
| `pixelos-seventeen.xml` | PixelOS 17 | 4.19 (`lineage-23.2`) |
| `crdroid-17.0.xml` | crDroid 17.0 | 4.19 (`lineage-23.2`) |
| `axion-lineage-23.2.xml` | AxionOS (LineageOS 23.2) | 4.19 (`lineage-23.2`) |
| `crdroid-16.0.xml` | crDroid 16.0 | 4.19 (`lineage-23.2`) |
| `evolution-bka.xml` | Evolution X (bka) | 4.19 (`lineage-23.2`) |
| `lunaris-16.2.xml` | Lunaris AOSP 16.2 | 4.19 (`lineage-23.2`) |
| `pixelos-sixteen-qpr2.xml` | PixelOS 16 QPR2 | 4.19 (`lineage-23.2`) |
| `voltage-16.2.xml` | VoltageOS 16.2 | 4.19 (`lineage-23.2`) |

## Usage

Copy or download the manifest for your build into `.repo/local_manifests/` inside your ROM source tree, then sync:

```bash
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/a9y18qlte-open/local_manifest/main/lineage-24.0-mainline.xml \
  -o .repo/local_manifests/a9y18qlte.xml
repo sync -c --no-tags --no-clone-bundle -j$(nproc)
```
