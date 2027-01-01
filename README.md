# Moved to NilanHub

This repository has moved.

**New repository:** https://github.com/master3395/nilanhub

NilanHub is the standalone Home Assistant repository for Nilan ventilation, Compact, and heat-pump systems. It is not a GitHub fork.

## What existing installs should do

If Home Assistant still uses this repository as a Marketplace / HACS custom repository:

1. Open **Marketplace** (HA 2026.11+) or **HACS** (older Core) → three-dot menu → **Custom repositories**
2. Remove `https://github.com/master3395/veista-nilan`
3. Add `https://github.com/master3395/nilanhub` with category **Integration**
4. Download or update **Nilan**, then restart Home Assistant
5. Keep existing `nilan` config entries unless you need a clean reinstall

Marketplace custom repository id for NilanHub: **1520903351** (`/marketplace/repository/1520903351`).

The previous custom repository id **1323343841** belonged to this repository and should no longer be used.

Install details: https://github.com/master3395/nilanhub/blob/master/docs/installation.md

Migration notes: https://github.com/master3395/nilanhub/blob/master/docs/repository-migration.md

## Credit

LICENSE stays Apache License 2.0. Original Nilan integration authors remain credited. Upstream project: https://github.com/veista/nilan
