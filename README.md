<!-- pattone:header -->
<p align="center"><img src="images/main.png" alt="Magic Bundle Resource Pack" width="60%"/></p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.5.0-7b3fb5?style=flat-square" alt="version 1.5.0"/>
  <img src="https://img.shields.io/badge/Minecraft-26.2-2b2b2b?style=flat-square" alt="Minecraft 26.2"/>
  <img src="https://img.shields.io/badge/for-MagicGUI_%2B_SpellsPlugin-2b2b2b?style=flat-square" alt="for MagicGUI and SpellsPlugin"/>
</p>
<!-- /pattone:header -->

# 📖 Magic Bundle Resource Pack

The resource pack of the Magic Bundle, a magic server for Paper 26.2: the grimoire, every menu and the spell wheel of **MagicGUI**, and the spell effects of **SpellsPlugin**. One pack for the whole bundle.

<!-- pattone:gallery -->
## 📸 Screenshots

<p align="center"><img src="images/spell-wheel.png" width="60%" alt="Spell wheel"/><br/><sub>Spell wheel: the selected spell in the middle, cooldown drawn on the card, mana below</sub></p>

<p align="center"><img src="images/library.png" width="60%" alt="Arcane Library"/><br/><sub>Arcane Library: square MOBA-style spell icons, each in its own socket</sub></p>

<p align="center"><img src="images/slots.png" width="60%" alt="Spell slots"/><br/><sub>Spell slots</sub></p>

<p align="center"><img src="images/mana-bar.png" width="60%" alt="Mana bar"/><br/><sub>Mana bar: empty, half, full</sub></p>
<!-- /pattone:gallery -->

## 🗂️ Contents

- **16 menu backgrounds** drawn as font glyphs: an open book for the main menu, parchment pages with coloured bookmarks for the sections
- **11 spell icons**, 64×64 textures shown as 14 px squares
- **Menu icons and the grimoire**, pixel art made with SpriteCook
- **Spell wheel**: cards for every spell with a smooth cooldown clock drawn by the text shader, key badges, grimoire slot and mana panel (fonts `magicgui:ruota/*`)
- **Mana bar** in 21 states (font `magicgui:hud`)
- **311 spell effect models** (`magicgui:fx_*`)
- **NPCs**: the seven masters, Brask, Orsolya, Fizz, Mirelle, Nobody, Mog and Wick, with their dialogue portraits (skins, 3D pieces and the props of their animations, `magichub:*`)
- **HollowLand barrier**: animated violet glass lozenges with golden runes (`magichub:barriera_*`)

## 📥 Install

The server sends it to players on join. In `server.properties`:

```properties
resource-pack=https://github.com/Pattonee/magic-bundle-resource-pack/releases/download/Pack/MagicGUI-ResourcePack-1.5.0.zip
resource-pack-sha1=<the hash in the release notes>
```

To try it in single player, put the zip in `.minecraft/resourcepacks`.

## 🧰 Tech

Item models · font-based GUI backgrounds · 64×64 icons · pack format 88+

<!-- pattone:footer -->
---

<p align="center">
  <a href="https://pattideveloping.web.app"><img src="https://img.shields.io/badge/Commissions-open-f26b1d?style=for-the-badge" alt="Commissions open"/></a>
  <a href="https://www.fiverr.com/pattonee"><img src="https://img.shields.io/badge/Fiverr-pattonee-1dbf73?style=for-the-badge&logo=fiverr&logoColor=white" alt="Fiverr"/></a>
  <a href="https://github.com/Pattonee"><img src="https://img.shields.io/badge/More_projects-Pattonee-2b2b2b?style=for-the-badge&logo=github&logoColor=white" alt="More projects"/></a>
  <br/><sub>Made by <b>Pattone</b></sub>
</p>
