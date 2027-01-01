<div align="center">

# 🎨 Pixel Art 16×16

### 1.1 million tiny sprites. 1,009 subjects. One dataset.

<img src="https://img.shields.io/badge/images-1.1M-8A2BE2?style=for-the-badge" alt="images: 1.1M">
<img src="https://img.shields.io/badge/subjects-1%2C009-ff6b35?style=for-the-badge" alt="subjects: 1,009">
<img src="https://img.shields.io/badge/size-16x16-00b894?style=for-the-badge" alt="size: 16x16">
<img src="https://img.shields.io/badge/format-PNG-0984e3?style=for-the-badge" alt="format: PNG">

[**Gallery**](#-gallery) &nbsp;•&nbsp; [**Quick Start**](#-quick-start) &nbsp;•&nbsp; [**Structure**](#-structure) &nbsp;•&nbsp; [**Catalog**](#-catalog)

</div>

---

## ✨ Overview

A large collection of **16×16 pixel art**, organized by subject with about **1,000 variations each**. Creatures, plants, weapons, furniture, vehicles, effects and more.

| | |
|---|---|
| 🗂️ **Organized** | One folder per subject |
| 🔍 **Browsable** | One overview sheet per subject |
| 🤖 **ML friendly** | Uniform 16×16 size, folder name as label |
| 🎮 **Game ready** | Small PNG sprites for prototypes and games |

## 🖼 Gallery

<div align="center">
<table>
<tr>
<td align="center"><a href="uebersicht/red%20dragon.png"><img src="uebersicht/red%20dragon.png" width="260" alt="Red Dragon"></a><br><b>Red Dragon</b></td>
<td align="center"><a href="uebersicht/axe.png"><img src="uebersicht/axe.png" width="260" alt="Axe"></a><br><b>Axe</b></td>
<td align="center"><a href="uebersicht/owl.png"><img src="uebersicht/owl.png" width="260" alt="Owl"></a><br><b>Owl</b></td>
</tr>
<tr>
<td align="center"><a href="uebersicht/wooden%20chest.png"><img src="uebersicht/wooden%20chest.png" width="260" alt="Wooden Chest"></a><br><b>Wooden Chest</b></td>
<td align="center"><a href="uebersicht/pumpkin%20pie.png"><img src="uebersicht/pumpkin%20pie.png" width="260" alt="Pumpkin Pie"></a><br><b>Pumpkin Pie</b></td>
<td align="center"><a href="uebersicht/sailing%20ship.png"><img src="uebersicht/sailing%20ship.png" width="260" alt="Sailing Ship"></a><br><b>Sailing Ship</b></td>
</tr>
</table>
<sub>Click any sheet to view it in full size.</sub>
</div>

## 🚀 Quick Start

```bash
git clone --depth 1 https://github.com/Luxuscrafter25/Pixel_Art_16x16.git
```

> [!NOTE]
> This is a very large repository. Cloning takes a while and needs plenty of disk space.

Load the images with Python (requires `pillow`):

```python
from pathlib import Path
from PIL import Image

root = Path("Pixel_Art_16x16")

for path in root.glob("*/*.png"):
    if path.parent.name == "uebersicht":
        continue  # skip overview sheets
    label = path.parent.name
    image = Image.open(path).convert("RGBA")
```

## 📁 Structure

```text
Pixel_Art_16x16/
├── <subject>/
│   ├── 0001.png
│   ├── ...
│   └── 1000.png
├── uebersicht/          # overview sheets
│   └── <subject>.png
└── README.md
```

## 📚 Catalog

Open a letter, then click a subject to see all its variations.

<details>
<summary><b>A</b> &nbsp;·&nbsp; 36 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/acid%20flask.png">Acid Flask</a></td><td width="220"><a href="uebersicht/agave%20plant.png">Agave Plant</a></td><td width="220"><a href="uebersicht/airship%20cabin.png">Airship Cabin</a></td><td width="220"><a href="uebersicht/airship%20propeller.png">Airship Propeller</a></td></tr>
<tr><td width="220"><a href="uebersicht/albatross.png">Albatross</a></td><td width="220"><a href="uebersicht/alchemy%20table.png">Alchemy Table</a></td><td width="220"><a href="uebersicht/alligator.png">Alligator</a></td><td width="220"><a href="uebersicht/aloe%20plant.png">Aloe Plant</a></td></tr>
<tr><td width="220"><a href="uebersicht/alpaca.png">Alpaca</a></td><td width="220"><a href="uebersicht/ambulance.png">Ambulance</a></td><td width="220"><a href="uebersicht/amethyst%20cluster.png">Amethyst Cluster</a></td><td width="220"><a href="uebersicht/amphora.png">Amphora</a></td></tr>
<tr><td width="220"><a href="uebersicht/ancient%20coin%20stack.png">Ancient Coin Stack</a></td><td width="220"><a href="uebersicht/ancient%20compass.png">Ancient Compass</a></td><td width="220"><a href="uebersicht/ancient%20grimoire.png">Ancient Grimoire</a></td><td width="220"><a href="uebersicht/ancient%20scepter.png">Ancient Scepter</a></td></tr>
<tr><td width="220"><a href="uebersicht/anglerfish.png">Anglerfish</a></td><td width="220"><a href="uebersicht/anole.png">Anole</a></td><td width="220"><a href="uebersicht/ant.png">Ant</a></td><td width="220"><a href="uebersicht/anteater.png">Anteater</a></td></tr>
<tr><td width="220"><a href="uebersicht/antidote%20vial.png">Antidote Vial</a></td><td width="220"><a href="uebersicht/antler%20trophy.png">Antler Trophy</a></td><td width="220"><a href="uebersicht/apothecary%20shop.png">Apothecary Shop</a></td><td width="220"><a href="uebersicht/apothecary%20sign.png">Apothecary Sign</a></td></tr>
<tr><td width="220"><a href="uebersicht/apple%20pie.png">Apple Pie</a></td><td width="220"><a href="uebersicht/apricot.png">Apricot</a></td><td width="220"><a href="uebersicht/apron.png">Apron</a></td><td width="220"><a href="uebersicht/archer%20hood.png">Archer Hood</a></td></tr>
<tr><td width="220"><a href="uebersicht/armadillo.png">Armadillo</a></td><td width="220"><a href="uebersicht/armor%20shop.png">Armor Shop</a></td><td width="220"><a href="uebersicht/ash%20pile.png">Ash Pile</a></td><td width="220"><a href="uebersicht/atlas%20book.png">Atlas Book</a></td></tr>
<tr><td width="220"><a href="uebersicht/autumn%20leaf%20pile.png">Autumn Leaf Pile</a></td><td width="220"><a href="uebersicht/avocado.png">Avocado</a></td><td width="220"><a href="uebersicht/axe.png">Axe</a></td><td width="220"><a href="uebersicht/axolotl.png">Axolotl</a></td></tr>
</table>
</details>

<details>
<summary><b>B</b> &nbsp;·&nbsp; 69 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/baby%20dragon.png">Baby Dragon</a></td><td width="220"><a href="uebersicht/baby%20griffin.png">Baby Griffin</a></td><td width="220"><a href="uebersicht/baby%20unicorn.png">Baby Unicorn</a></td><td width="220"><a href="uebersicht/bacon%20strip.png">Bacon Strip</a></td></tr>
<tr><td width="220"><a href="uebersicht/badger.png">Badger</a></td><td width="220"><a href="uebersicht/baguette.png">Baguette</a></td><td width="220"><a href="uebersicht/balcony%20railing.png">Balcony Railing</a></td><td width="220"><a href="uebersicht/barn%20owl.png">Barn Owl</a></td></tr>
<tr><td width="220"><a href="uebersicht/barometer.png">Barometer</a></td><td width="220"><a href="uebersicht/barrel.png">Barrel</a></td><td width="220"><a href="uebersicht/basalt%20column.png">Basalt Column</a></td><td width="220"><a href="uebersicht/bathtub.png">Bathtub</a></td></tr>
<tr><td width="220"><a href="uebersicht/battery%20pack.png">Battery Pack</a></td><td width="220"><a href="uebersicht/battle%20hammer.png">Battle Hammer</a></td><td width="220"><a href="uebersicht/battle%20robe.png">Battle Robe</a></td><td width="220"><a href="uebersicht/bean%20plant.png">Bean Plant</a></td></tr>
<tr><td width="220"><a href="uebersicht/beaver.png">Beaver</a></td><td width="220"><a href="uebersicht/bed%20frame.png">Bed Frame</a></td><td width="220"><a href="uebersicht/bedside%20lamp.png">Bedside Lamp</a></td><td width="220"><a href="uebersicht/bee.png">Bee</a></td></tr>
<tr><td width="220"><a href="uebersicht/beetle.png">Beetle</a></td><td width="220"><a href="uebersicht/bell%20pepper.png">Bell Pepper</a></td><td width="220"><a href="uebersicht/bell%20tower.png">Bell Tower</a></td><td width="220"><a href="uebersicht/bellows.png">Bellows</a></td></tr>
<tr><td width="220"><a href="uebersicht/beluga%20whale.png">Beluga Whale</a></td><td width="220"><a href="uebersicht/beret.png">Beret</a></td><td width="220"><a href="uebersicht/berry%20pie.png">Berry Pie</a></td><td width="220"><a href="uebersicht/bestiary%20book.png">Bestiary Book</a></td></tr>
<tr><td width="220"><a href="uebersicht/bicycle%20wheel.png">Bicycle Wheel</a></td><td width="220"><a href="uebersicht/bison.png">Bison</a></td><td width="220"><a href="uebersicht/black%20pearl.png">Black Pearl</a></td><td width="220"><a href="uebersicht/blackberry.png">Blackberry</a></td></tr>
<tr><td width="220"><a href="uebersicht/blacksmith%20forge.png">Blacksmith Forge</a></td><td width="220"><a href="uebersicht/blacksmith%20sign.png">Blacksmith Sign</a></td><td width="220"><a href="uebersicht/blacksmith%20workbench.png">Blacksmith Workbench</a></td><td width="220"><a href="uebersicht/blank%20parchment.png">Blank Parchment</a></td></tr>
<tr><td width="220"><a href="uebersicht/blowpipe.png">Blowpipe</a></td><td width="220"><a href="uebersicht/blue%20banner.png">Blue Banner</a></td><td width="220"><a href="uebersicht/blue%20bottle.png">Blue Bottle</a></td><td width="220"><a href="uebersicht/blue%20dragon.png">Blue Dragon</a></td></tr>
<tr><td width="220"><a href="uebersicht/blue%20dye%20pouch.png">Blue Dye Pouch</a></td><td width="220"><a href="uebersicht/blue%20flame%20effect.png">Blue Flame Effect</a></td><td width="220"><a href="uebersicht/blue%20jay.png">Blue Jay</a></td><td width="220"><a href="uebersicht/blue%20orchid.png">Blue Orchid</a></td></tr>
<tr><td width="220"><a href="uebersicht/blue%20poppy.png">Blue Poppy</a></td><td width="220"><a href="uebersicht/blue%20whale.png">Blue Whale</a></td><td width="220"><a href="uebersicht/blueberry.png">Blueberry</a></td><td width="220"><a href="uebersicht/boa%20constrictor.png">Boa Constrictor</a></td></tr>
<tr><td width="220"><a href="uebersicht/boar.png">Boar</a></td><td width="220"><a href="uebersicht/boiled%20egg.png">Boiled Egg</a></td><td width="220"><a href="uebersicht/bow.png">Bow</a></td><td width="220"><a href="uebersicht/bow%20saw.png">Bow Saw</a></td></tr>
<tr><td width="220"><a href="uebersicht/brace%20and%20bit.png">Brace And Bit</a></td><td width="220"><a href="uebersicht/brass%20gear.png">Brass Gear</a></td><td width="220"><a href="uebersicht/brass%20handle.png">Brass Handle</a></td><td width="220"><a href="uebersicht/bread%20loaf.png">Bread Loaf</a></td></tr>
<tr><td width="220"><a href="uebersicht/bread%20oven.png">Bread Oven</a></td><td width="220"><a href="uebersicht/brick%20stack.png">Brick Stack</a></td><td width="220"><a href="uebersicht/broccoli.png">Broccoli</a></td><td width="220"><a href="uebersicht/bronze%20chestplate.png">Bronze Chestplate</a></td></tr>
<tr><td width="220"><a href="uebersicht/bronze%20sword.png">Bronze Sword</a></td><td width="220"><a href="uebersicht/bubbles.png">Bubbles</a></td><td width="220"><a href="uebersicht/buckler.png">Buckler</a></td><td width="220"><a href="uebersicht/buffalo.png">Buffalo</a></td></tr>
<tr><td width="220"><a href="uebersicht/bulletin%20board.png">Bulletin Board</a></td><td width="220"><a href="uebersicht/bullfrog.png">Bullfrog</a></td><td width="220"><a href="uebersicht/bumblebee.png">Bumblebee</a></td><td width="220"><a href="uebersicht/butter%20dish.png">Butter Dish</a></td></tr>
<tr><td width="220"><a href="uebersicht/butterfly.png">Butterfly</a></td><td width="220"></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>C</b> &nbsp;·&nbsp; 88 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/cabbage.png">Cabbage</a></td><td width="220"><a href="uebersicht/cabbage%20plant.png">Cabbage Plant</a></td><td width="220"><a href="uebersicht/cable%20car.png">Cable Car</a></td><td width="220"><a href="uebersicht/camel.png">Camel</a></td></tr>
<tr><td width="220"><a href="uebersicht/camp%20marker.png">Camp Marker</a></td><td width="220"><a href="uebersicht/camping%20chair.png">Camping Chair</a></td><td width="220"><a href="uebersicht/canary.png">Canary</a></td><td width="220"><a href="uebersicht/canteen.png">Canteen</a></td></tr>
<tr><td width="220"><a href="uebersicht/cargo%20train.png">Cargo Train</a></td><td width="220"><a href="uebersicht/carnivorous%20plant.png">Carnivorous Plant</a></td><td width="220"><a href="uebersicht/carpenter%20shop.png">Carpenter Shop</a></td><td width="220"><a href="uebersicht/carving%20knife.png">Carving Knife</a></td></tr>
<tr><td width="220"><a href="uebersicht/castle%20keep.png">Castle Keep</a></td><td width="220"><a href="uebersicht/castle%20turret.png">Castle Turret</a></td><td width="220"><a href="uebersicht/castle%20wall%20section.png">Castle Wall Section</a></td><td width="220"><a href="uebersicht/caterpillar.png">Caterpillar</a></td></tr>
<tr><td width="220"><a href="uebersicht/cattail.png">Cattail</a></td><td width="220"><a href="uebersicht/cave%20crystal.png">Cave Crystal</a></td><td width="220"><a href="uebersicht/cave%20mushroom.png">Cave Mushroom</a></td><td width="220"><a href="uebersicht/cave%20stalactite.png">Cave Stalactite</a></td></tr>
<tr><td width="220"><a href="uebersicht/cave%20stalagmite.png">Cave Stalagmite</a></td><td width="220"><a href="uebersicht/ceiling%20chandelier.png">Ceiling Chandelier</a></td><td width="220"><a href="uebersicht/cement%20bag.png">Cement Bag</a></td><td width="220"><a href="uebersicht/ceramic%20jug.png">Ceramic Jug</a></td></tr>
<tr><td width="220"><a href="uebersicht/ceramic%20mask.png">Ceramic Mask</a></td><td width="220"><a href="uebersicht/ceramic%20pot.png">Ceramic Pot</a></td><td width="220"><a href="uebersicht/ceremonial%20sword.png">Ceremonial Sword</a></td><td width="220"><a href="uebersicht/chain%20pulley.png">Chain Pulley</a></td></tr>
<tr><td width="220"><a href="uebersicht/chain%20whip.png">Chain Whip</a></td><td width="220"><a href="uebersicht/chainmail%20shirt.png">Chainmail Shirt</a></td><td width="220"><a href="uebersicht/chainsaw.png">Chainsaw</a></td><td width="220"><a href="uebersicht/chaise%20lounge.png">Chaise Lounge</a></td></tr>
<tr><td width="220"><a href="uebersicht/chakram.png">Chakram</a></td><td width="220"><a href="uebersicht/chameleon.png">Chameleon</a></td><td width="220"><a href="uebersicht/charcoal%20pile.png">Charcoal Pile</a></td><td width="220"><a href="uebersicht/checkered%20flag.png">Checkered Flag</a></td></tr>
<tr><td width="220"><a href="uebersicht/cheetah.png">Cheetah</a></td><td width="220"><a href="uebersicht/chef%20apron.png">Chef Apron</a></td><td width="220"><a href="uebersicht/chipmunk.png">Chipmunk</a></td><td width="220"><a href="uebersicht/chrysanthemum.png">Chrysanthemum</a></td></tr>
<tr><td width="220"><a href="uebersicht/cicada.png">Cicada</a></td><td width="220"><a href="uebersicht/city%20wall%20section.png">City Wall Section</a></td><td width="220"><a href="uebersicht/clam.png">Clam</a></td><td width="220"><a href="uebersicht/clamp.png">Clamp</a></td></tr>
<tr><td width="220"><a href="uebersicht/clay%20deposit.png">Clay Deposit</a></td><td width="220"><a href="uebersicht/clay%20jar.png">Clay Jar</a></td><td width="220"><a href="uebersicht/clock%20tower.png">Clock Tower</a></td><td width="220"><a href="uebersicht/clockwork%20spring.png">Clockwork Spring</a></td></tr>
<tr><td width="220"><a href="uebersicht/cloth%20roll.png">Cloth Roll</a></td><td width="220"><a href="uebersicht/clover%20patch.png">Clover Patch</a></td><td width="220"><a href="uebersicht/clownfish.png">Clownfish</a></td><td width="220"><a href="uebersicht/cobra.png">Cobra</a></td></tr>
<tr><td width="220"><a href="uebersicht/cockatoo.png">Cockatoo</a></td><td width="220"><a href="uebersicht/cogwheel.png">Cogwheel</a></td><td width="220"><a href="uebersicht/coin%20pouch.png">Coin Pouch</a></td><td width="220"><a href="uebersicht/coin%20sparkle.png">Coin Sparkle</a></td></tr>
<tr><td width="220"><a href="uebersicht/compass%20dial.png">Compass Dial</a></td><td width="220"><a href="uebersicht/condor.png">Condor</a></td><td width="220"><a href="uebersicht/control%20panel.png">Control Panel</a></td><td width="220"><a href="uebersicht/cooking%20hearth.png">Cooking Hearth</a></td></tr>
<tr><td width="220"><a href="uebersicht/copper%20plate%20stack.png">Copper Plate Stack</a></td><td width="220"><a href="uebersicht/coral%20mound.png">Coral Mound</a></td><td width="220"><a href="uebersicht/corn%20plant.png">Corn Plant</a></td><td width="220"><a href="uebersicht/corner%20shelf.png">Corner Shelf</a></td></tr>
<tr><td width="220"><a href="uebersicht/corner%20sofa.png">Corner Sofa</a></td><td width="220"><a href="uebersicht/cotton%20shirt.png">Cotton Shirt</a></td><td width="220"><a href="uebersicht/cotton%20thread%20spool.png">Cotton Thread Spool</a></td><td width="220"><a href="uebersicht/cougar.png">Cougar</a></td></tr>
<tr><td width="220"><a href="uebersicht/covered%20wagon.png">Covered Wagon</a></td><td width="220"><a href="uebersicht/crab.png">Crab</a></td><td width="220"><a href="uebersicht/crafting%20knife.png">Crafting Knife</a></td><td width="220"><a href="uebersicht/crank%20handle.png">Crank Handle</a></td></tr>
<tr><td width="220"><a href="uebersicht/cream%20jug.png">Cream Jug</a></td><td width="220"><a href="uebersicht/cricket.png">Cricket</a></td><td width="220"><a href="uebersicht/crocodile.png">Crocodile</a></td><td width="220"><a href="uebersicht/crossed%20swords%20decor.png">Crossed Swords Decor</a></td></tr>
<tr><td width="220"><a href="uebersicht/crow.png">Crow</a></td><td width="220"><a href="uebersicht/crystal%20chestplate.png">Crystal Chestplate</a></td><td width="220"><a href="uebersicht/crystal%20crown.png">Crystal Crown</a></td><td width="220"><a href="uebersicht/crystal%20formation.png">Crystal Formation</a></td></tr>
<tr><td width="220"><a href="uebersicht/crystal%20golem.png">Crystal Golem</a></td><td width="220"><a href="uebersicht/crystal%20idol.png">Crystal Idol</a></td><td width="220"><a href="uebersicht/crystal%20pickaxe.png">Crystal Pickaxe</a></td><td width="220"><a href="uebersicht/crystal%20shield.png">Crystal Shield</a></td></tr>
<tr><td width="220"><a href="uebersicht/crystal%20sword.png">Crystal Sword</a></td><td width="220"><a href="uebersicht/curtain.png">Curtain</a></td><td width="220"><a href="uebersicht/curved%20sword.png">Curved Sword</a></td><td width="220"><a href="uebersicht/cuttlefish.png">Cuttlefish</a></td></tr>
</table>
</details>

<details>
<summary><b>D</b> &nbsp;·&nbsp; 39 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/dagger.png">Dagger</a></td><td width="220"><a href="uebersicht/damselfly.png">Damselfly</a></td><td width="220"><a href="uebersicht/danger%20sign.png">Danger Sign</a></td><td width="220"><a href="uebersicht/dark%20aura.png">Dark Aura</a></td></tr>
<tr><td width="220"><a href="uebersicht/dark%20elf.png">Dark Elf</a></td><td width="220"><a href="uebersicht/dark%20knight.png">Dark Knight</a></td><td width="220"><a href="uebersicht/dark%20rune.png">Dark Rune</a></td><td width="220"><a href="uebersicht/dead%20tree.png">Dead Tree</a></td></tr>
<tr><td width="220"><a href="uebersicht/decorative%20tile.png">Decorative Tile</a></td><td width="220"><a href="uebersicht/deep%20water.png">Deep Water</a></td><td width="220"><a href="uebersicht/delivery%20van.png">Delivery Van</a></td><td width="220"><a href="uebersicht/desert%20rock.png">Desert Rock</a></td></tr>
<tr><td width="220"><a href="uebersicht/desert%20tent.png">Desert Tent</a></td><td width="220"><a href="uebersicht/desk%20lamp.png">Desk Lamp</a></td><td width="220"><a href="uebersicht/diamond%20necklace.png">Diamond Necklace</a></td><td width="220"><a href="uebersicht/diamond%20pickaxe.png">Diamond Pickaxe</a></td></tr>
<tr><td width="220"><a href="uebersicht/diary.png">Diary</a></td><td width="220"><a href="uebersicht/dish%20cabinet.png">Dish Cabinet</a></td><td width="220"><a href="uebersicht/display%20shelf.png">Display Shelf</a></td><td width="220"><a href="uebersicht/dolphin.png">Dolphin</a></td></tr>
<tr><td width="220"><a href="uebersicht/donkey.png">Donkey</a></td><td width="220"><a href="uebersicht/door%20knocker.png">Door Knocker</a></td><td width="220"><a href="uebersicht/double%20bed.png">Double Bed</a></td><td width="220"><a href="uebersicht/dove.png">Dove</a></td></tr>
<tr><td width="220"><a href="uebersicht/dragon%20pearl.png">Dragon Pearl</a></td><td width="220"><a href="uebersicht/dragon%20scale%20armor.png">Dragon Scale Armor</a></td><td width="220"><a href="uebersicht/dragon%20shield.png">Dragon Shield</a></td><td width="220"><a href="uebersicht/dragonfly.png">Dragonfly</a></td></tr>
<tr><td width="220"><a href="uebersicht/drawing%20table.png">Drawing Table</a></td><td width="220"><a href="uebersicht/drawstring%20bag.png">Drawstring Bag</a></td><td width="220"><a href="uebersicht/dream%20catcher.png">Dream Catcher</a></td><td width="220"><a href="uebersicht/dress.png">Dress</a></td></tr>
<tr><td width="220"><a href="uebersicht/dressing%20table.png">Dressing Table</a></td><td width="220"><a href="uebersicht/dumpling.png">Dumpling</a></td><td width="220"><a href="uebersicht/dungeon%20marker.png">Dungeon Marker</a></td><td width="220"><a href="uebersicht/dust%20cloud.png">Dust Cloud</a></td></tr>
<tr><td width="220"><a href="uebersicht/dwarf%20miner.png">Dwarf Miner</a></td><td width="220"><a href="uebersicht/dwarf%20smith.png">Dwarf Smith</a></td><td width="220"><a href="uebersicht/dye%20bottle.png">Dye Bottle</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>E</b> &nbsp;·&nbsp; 17 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/eagle.png">Eagle</a></td><td width="220"><a href="uebersicht/earth%20rune.png">Earth Rune</a></td><td width="220"><a href="uebersicht/earth%20spirit.png">Earth Spirit</a></td><td width="220"><a href="uebersicht/eel.png">Eel</a></td></tr>
<tr><td width="220"><a href="uebersicht/eggplant.png">Eggplant</a></td><td width="220"><a href="uebersicht/electric%20arc.png">Electric Arc</a></td><td width="220"><a href="uebersicht/electric%20lamp.png">Electric Lamp</a></td><td width="220"><a href="uebersicht/electric%20switch.png">Electric Switch</a></td></tr>
<tr><td width="220"><a href="uebersicht/elk.png">Elk</a></td><td width="220"><a href="uebersicht/emerald%20necklace.png">Emerald Necklace</a></td><td width="220"><a href="uebersicht/emu.png">Emu</a></td><td width="220"><a href="uebersicht/enchanted%20feather.png">Enchanted Feather</a></td></tr>
<tr><td width="220"><a href="uebersicht/enchanted%20locket.png">Enchanted Locket</a></td><td width="220"><a href="uebersicht/enchanted%20quill.png">Enchanted Quill</a></td><td width="220"><a href="uebersicht/enchanting%20table.png">Enchanting Table</a></td><td width="220"><a href="uebersicht/energy%20blade.png">Energy Blade</a></td></tr>
<tr><td width="220"><a href="uebersicht/explosion%20cloud.png">Explosion Cloud</a></td><td width="220"></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>F</b> &nbsp;·&nbsp; 57 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/face%20visor.png">Face Visor</a></td><td width="220"><a href="uebersicht/falcon.png">Falcon</a></td><td width="220"><a href="uebersicht/fallen%20leaves.png">Fallen Leaves</a></td><td width="220"><a href="uebersicht/fallen%20log.png">Fallen Log</a></td></tr>
<tr><td width="220"><a href="uebersicht/falling%20leaves.png">Falling Leaves</a></td><td width="220"><a href="uebersicht/falling%20snow.png">Falling Snow</a></td><td width="220"><a href="uebersicht/ferret.png">Ferret</a></td><td width="220"><a href="uebersicht/festival%20lantern.png">Festival Lantern</a></td></tr>
<tr><td width="220"><a href="uebersicht/field%20guide.png">Field Guide</a></td><td width="220"><a href="uebersicht/fig.png">Fig</a></td><td width="220"><a href="uebersicht/fire%20bomb.png">Fire Bomb</a></td><td width="220"><a href="uebersicht/fire%20dragon.png">Fire Dragon</a></td></tr>
<tr><td width="220"><a href="uebersicht/fire%20resistance%20potion.png">Fire Resistance Potion</a></td><td width="220"><a href="uebersicht/fire%20rune.png">Fire Rune</a></td><td width="220"><a href="uebersicht/fire%20spirit.png">Fire Spirit</a></td><td width="220"><a href="uebersicht/fire%20truck.png">Fire Truck</a></td></tr>
<tr><td width="220"><a href="uebersicht/firefly.png">Firefly</a></td><td width="220"><a href="uebersicht/fireplace.png">Fireplace</a></td><td width="220"><a href="uebersicht/fish%20stew.png">Fish Stew</a></td><td width="220"><a href="uebersicht/fisherman%27s%20hut.png">Fisherman's Hut</a></td></tr>
<tr><td width="220"><a href="uebersicht/fishing%20basket.png">Fishing Basket</a></td><td width="220"><a href="uebersicht/fishing%20boat.png">Fishing Boat</a></td><td width="220"><a href="uebersicht/fishing%20spear.png">Fishing Spear</a></td><td width="220"><a href="uebersicht/flag%20pole.png">Flag Pole</a></td></tr>
<tr><td width="220"><a href="uebersicht/flame%20armor.png">Flame Armor</a></td><td width="220"><a href="uebersicht/flaming%20sword.png">Flaming Sword</a></td><td width="220"><a href="uebersicht/flamingo.png">Flamingo</a></td><td width="220"><a href="uebersicht/flea.png">Flea</a></td></tr>
<tr><td width="220"><a href="uebersicht/floating%20hearts.png">Floating Hearts</a></td><td width="220"><a href="uebersicht/floating%20shelf.png">Floating Shelf</a></td><td width="220"><a href="uebersicht/floating%20stars.png">Floating Stars</a></td><td width="220"><a href="uebersicht/floor%20rug.png">Floor Rug</a></td></tr>
<tr><td width="220"><a href="uebersicht/flour%20sack.png">Flour Sack</a></td><td width="220"><a href="uebersicht/flower%20patch.png">Flower Patch</a></td><td width="220"><a href="uebersicht/flower%20wreath.png">Flower Wreath</a></td><td width="220"><a href="uebersicht/folded%20blanket.png">Folded Blanket</a></td></tr>
<tr><td width="220"><a href="uebersicht/folded%20note.png">Folded Note</a></td><td width="220"><a href="uebersicht/folding%20chair.png">Folding Chair</a></td><td width="220"><a href="uebersicht/folding%20screen.png">Folding Screen</a></td><td width="220"><a href="uebersicht/folding%20table.png">Folding Table</a></td></tr>
<tr><td width="220"><a href="uebersicht/force%20field.png">Force Field</a></td><td width="220"><a href="uebersicht/forest%20elf.png">Forest Elf</a></td><td width="220"><a href="uebersicht/forest%20spirit.png">Forest Spirit</a></td><td width="220"><a href="uebersicht/forge%20blower.png">Forge Blower</a></td></tr>
<tr><td width="220"><a href="uebersicht/formal%20dress.png">Formal Dress</a></td><td width="220"><a href="uebersicht/four%20poster%20bed.png">Four Poster Bed</a></td><td width="220"><a href="uebersicht/fried%20egg.png">Fried Egg</a></td><td width="220"><a href="uebersicht/frilled%20lizard.png">Frilled Lizard</a></td></tr>
<tr><td width="220"><a href="uebersicht/frost%20bomb.png">Frost Bomb</a></td><td width="220"><a href="uebersicht/frost%20burst.png">Frost Burst</a></td><td width="220"><a href="uebersicht/frost%20sword.png">Frost Sword</a></td><td width="220"><a href="uebersicht/frozen%20pond.png">Frozen Pond</a></td></tr>
<tr><td width="220"><a href="uebersicht/funnel.png">Funnel</a></td><td width="220"><a href="uebersicht/fur%20coat.png">Fur Coat</a></td><td width="220"><a href="uebersicht/fur%20hood.png">Fur Hood</a></td><td width="220"><a href="uebersicht/furniture%20shop.png">Furniture Shop</a></td></tr>
<tr><td width="220"><a href="uebersicht/fuse%20box.png">Fuse Box</a></td><td width="220"></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>G</b> &nbsp;·&nbsp; 56 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/garden%20chair.png">Garden Chair</a></td><td width="220"><a href="uebersicht/garden%20fork.png">Garden Fork</a></td><td width="220"><a href="uebersicht/garden%20gnome.png">Garden Gnome</a></td><td width="220"><a href="uebersicht/garden%20pavilion.png">Garden Pavilion</a></td></tr>
<tr><td width="220"><a href="uebersicht/garden%20swing.png">Garden Swing</a></td><td width="220"><a href="uebersicht/gas%20hood.png">Gas Hood</a></td><td width="220"><a href="uebersicht/gear%20assembly.png">Gear Assembly</a></td><td width="220"><a href="uebersicht/gecko.png">Gecko</a></td></tr>
<tr><td width="220"><a href="uebersicht/general%20store.png">General Store</a></td><td width="220"><a href="uebersicht/generator%20coil.png">Generator Coil</a></td><td width="220"><a href="uebersicht/geyser%20pool.png">Geyser Pool</a></td><td width="220"><a href="uebersicht/ghost%20pirate.png">Ghost Pirate</a></td></tr>
<tr><td width="220"><a href="uebersicht/giant%20mushroom.png">Giant Mushroom</a></td><td width="220"><a href="uebersicht/gila%20monster.png">Gila Monster</a></td><td width="220"><a href="uebersicht/glaive.png">Glaive</a></td><td width="220"><a href="uebersicht/glass%20bottle.png">Glass Bottle</a></td></tr>
<tr><td width="220"><a href="uebersicht/glass%20pane%20stack.png">Glass Pane Stack</a></td><td width="220"><a href="uebersicht/glass%20shard%20pile.png">Glass Shard Pile</a></td><td width="220"><a href="uebersicht/glider.png">Glider</a></td><td width="220"><a href="uebersicht/glue%20pot.png">Glue Pot</a></td></tr>
<tr><td width="220"><a href="uebersicht/gnat.png">Gnat</a></td><td width="220"><a href="uebersicht/goblin%20archer.png">Goblin Archer</a></td><td width="220"><a href="uebersicht/goblin%20merchant.png">Goblin Merchant</a></td><td width="220"><a href="uebersicht/gold%20banner.png">Gold Banner</a></td></tr>
<tr><td width="220"><a href="uebersicht/gold%20bracelet.png">Gold Bracelet</a></td><td width="220"><a href="uebersicht/gold%20chestplate.png">Gold Chestplate</a></td><td width="220"><a href="uebersicht/gold%20coin%20stack.png">Gold Coin Stack</a></td><td width="220"><a href="uebersicht/gold%20pickaxe.png">Gold Pickaxe</a></td></tr>
<tr><td width="220"><a href="uebersicht/gold%20shovel.png">Gold Shovel</a></td><td width="220"><a href="uebersicht/gold%20sparkle.png">Gold Sparkle</a></td><td width="220"><a href="uebersicht/golden%20bust.png">Golden Bust</a></td><td width="220"><a href="uebersicht/golden%20crown.png">Golden Crown</a></td></tr>
<tr><td width="220"><a href="uebersicht/golden%20goblet.png">Golden Goblet</a></td><td width="220"><a href="uebersicht/golden%20idol.png">Golden Idol</a></td><td width="220"><a href="uebersicht/golden%20mask.png">Golden Mask</a></td><td width="220"><a href="uebersicht/golden%20music%20box.png">Golden Music Box</a></td></tr>
<tr><td width="220"><a href="uebersicht/golden%20sword.png">Golden Sword</a></td><td width="220"><a href="uebersicht/goldfinch.png">Goldfinch</a></td><td width="220"><a href="uebersicht/goldfish.png">Goldfish</a></td><td width="220"><a href="uebersicht/gondola%20lift.png">Gondola Lift</a></td></tr>
<tr><td width="220"><a href="uebersicht/grandfather%20clock.png">Grandfather Clock</a></td><td width="220"><a href="uebersicht/grass.png">Grass</a></td><td width="220"><a href="uebersicht/grass_1.png">Grass 1</a></td><td width="220"><a href="uebersicht/grasshopper.png">Grasshopper</a></td></tr>
<tr><td width="220"><a href="uebersicht/grave%20marker.png">Grave Marker</a></td><td width="220"><a href="uebersicht/gravel%20patch.png">Gravel Patch</a></td><td width="220"><a href="uebersicht/greater%20healing%20elixir.png">Greater Healing Elixir</a></td><td width="220"><a href="uebersicht/greatsword.png">Greatsword</a></td></tr>
<tr><td width="220"><a href="uebersicht/green%20banner.png">Green Banner</a></td><td width="220"><a href="uebersicht/green%20bottle.png">Green Bottle</a></td><td width="220"><a href="uebersicht/green%20dragon.png">Green Dragon</a></td><td width="220"><a href="uebersicht/green%20dye%20pouch.png">Green Dye Pouch</a></td></tr>
<tr><td width="220"><a href="uebersicht/green%20flame%20effect.png">Green Flame Effect</a></td><td width="220"><a href="uebersicht/grilled%20fish.png">Grilled Fish</a></td><td width="220"><a href="uebersicht/guard%20tower.png">Guard Tower</a></td><td width="220"><a href="uebersicht/guild%20flag.png">Guild Flag</a></td></tr>
</table>
</details>

<details>
<summary><b>H</b> &nbsp;·&nbsp; 39 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/halberd.png">Halberd</a></td><td width="220"><a href="uebersicht/halfling%20traveler.png">Halfling Traveler</a></td><td width="220"><a href="uebersicht/hammerhead%20shark.png">Hammerhead Shark</a></td><td width="220"><a href="uebersicht/hamster.png">Hamster</a></td></tr>
<tr><td width="220"><a href="uebersicht/hand%20cannon.png">Hand Cannon</a></td><td width="220"><a href="uebersicht/hand%20cart.png">Hand Cart</a></td><td width="220"><a href="uebersicht/hand%20drill.png">Hand Drill</a></td><td width="220"><a href="uebersicht/hand%20pump.png">Hand Pump</a></td></tr>
<tr><td width="220"><a href="uebersicht/hand%20trowel.png">Hand Trowel</a></td><td width="220"><a href="uebersicht/handsaw.png">Handsaw</a></td><td width="220"><a href="uebersicht/hang%20glider.png">Hang Glider</a></td><td width="220"><a href="uebersicht/hanging%20lantern.png">Hanging Lantern</a></td></tr>
<tr><td width="220"><a href="uebersicht/hatchet.png">Hatchet</a></td><td width="220"><a href="uebersicht/haunted%20armor.png">Haunted Armor</a></td><td width="220"><a href="uebersicht/hawk.png">Hawk</a></td><td width="220"><a href="uebersicht/headband.png">Headband</a></td></tr>
<tr><td width="220"><a href="uebersicht/healing%20elixir.png">Healing Elixir</a></td><td width="220"><a href="uebersicht/healing%20rune.png">Healing Rune</a></td><td width="220"><a href="uebersicht/healing%20sparkle.png">Healing Sparkle</a></td><td width="220"><a href="uebersicht/hedgehog.png">Hedgehog</a></td></tr>
<tr><td width="220"><a href="uebersicht/hemp%20fiber%20bundle.png">Hemp Fiber Bundle</a></td><td width="220"><a href="uebersicht/herbalist%20hut.png">Herbalist Hut</a></td><td width="220"><a href="uebersicht/hermit%20crab.png">Hermit Crab</a></td><td width="220"><a href="uebersicht/heron.png">Heron</a></td></tr>
<tr><td width="220"><a href="uebersicht/hibiscus.png">Hibiscus</a></td><td width="220"><a href="uebersicht/high%20chair.png">High Chair</a></td><td width="220"><a href="uebersicht/holy%20glow.png">Holy Glow</a></td><td width="220"><a href="uebersicht/honeycomb.png">Honeycomb</a></td></tr>
<tr><td width="220"><a href="uebersicht/hooded%20cape.png">Hooded Cape</a></td><td width="220"><a href="uebersicht/hooded%20robe.png">Hooded Robe</a></td><td width="220"><a href="uebersicht/horned%20helmet.png">Horned Helmet</a></td><td width="220"><a href="uebersicht/horned%20lizard.png">Horned Lizard</a></td></tr>
<tr><td width="220"><a href="uebersicht/hornet.png">Hornet</a></td><td width="220"><a href="uebersicht/horse%20cart.png">Horse Cart</a></td><td width="220"><a href="uebersicht/hot%20air%20balloon%20basket.png">Hot Air Balloon Basket</a></td><td width="220"><a href="uebersicht/hot%20spring.png">Hot Spring</a></td></tr>
<tr><td width="220"><a href="uebersicht/hummingbird.png">Hummingbird</a></td><td width="220"><a href="uebersicht/hunter%27s%20cabin.png">Hunter's Cabin</a></td><td width="220"><a href="uebersicht/hyena.png">Hyena</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>I</b> &nbsp;·&nbsp; 24 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/ice%20armor.png">Ice Armor</a></td><td width="220"><a href="uebersicht/ice%20crystals%20effect.png">Ice Crystals Effect</a></td><td width="220"><a href="uebersicht/ice%20dragon.png">Ice Dragon</a></td><td width="220"><a href="uebersicht/ice%20floe.png">Ice Floe</a></td></tr>
<tr><td width="220"><a href="uebersicht/ice%20resistance%20potion.png">Ice Resistance Potion</a></td><td width="220"><a href="uebersicht/ice%20rune.png">Ice Rune</a></td><td width="220"><a href="uebersicht/ice%20spirit.png">Ice Spirit</a></td><td width="220"><a href="uebersicht/iguana.png">Iguana</a></td></tr>
<tr><td width="220"><a href="uebersicht/impact%20burst.png">Impact Burst</a></td><td width="220"><a href="uebersicht/inn%20sign.png">Inn Sign</a></td><td width="220"><a href="uebersicht/invisibility%20potion.png">Invisibility Potion</a></td><td width="220"><a href="uebersicht/iris%20flower.png">Iris Flower</a></td></tr>
<tr><td width="220"><a href="uebersicht/iron%20axe.png">Iron Axe</a></td><td width="220"><a href="uebersicht/iron%20chest.png">Iron Chest</a></td><td width="220"><a href="uebersicht/iron%20chestplate.png">Iron Chestplate</a></td><td width="220"><a href="uebersicht/iron%20gear.png">Iron Gear</a></td></tr>
<tr><td width="220"><a href="uebersicht/iron%20golem.png">Iron Golem</a></td><td width="220"><a href="uebersicht/iron%20handle.png">Iron Handle</a></td><td width="220"><a href="uebersicht/iron%20hoe.png">Iron Hoe</a></td><td width="220"><a href="uebersicht/iron%20pickaxe.png">Iron Pickaxe</a></td></tr>
<tr><td width="220"><a href="uebersicht/iron%20plate%20stack.png">Iron Plate Stack</a></td><td width="220"><a href="uebersicht/iron%20shield.png">Iron Shield</a></td><td width="220"><a href="uebersicht/iron%20shovel.png">Iron Shovel</a></td><td width="220"><a href="uebersicht/iron%20strongbox.png">Iron Strongbox</a></td></tr>
</table>
</details>

<details>
<summary><b>J</b> &nbsp;·&nbsp; 10 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/jade%20idol.png">Jade Idol</a></td><td width="220"><a href="uebersicht/jam%20jar.png">Jam Jar</a></td><td width="220"><a href="uebersicht/javelin.png">Javelin</a></td><td width="220"><a href="uebersicht/jeweled%20brooch.png">Jeweled Brooch</a></td></tr>
<tr><td width="220"><a href="uebersicht/jeweled%20crown.png">Jeweled Crown</a></td><td width="220"><a href="uebersicht/jeweled%20dagger.png">Jeweled Dagger</a></td><td width="220"><a href="uebersicht/jeweled%20hourglass.png">Jeweled Hourglass</a></td><td width="220"><a href="uebersicht/jewelry%20box.png">Jewelry Box</a></td></tr>
<tr><td width="220"><a href="uebersicht/jewelry%20shop.png">Jewelry Shop</a></td><td width="220"><a href="uebersicht/journal.png">Journal</a></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>K</b> &nbsp;·&nbsp; 14 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/kangaroo.png">Kangaroo</a></td><td width="220"><a href="uebersicht/king%20snake.png">King Snake</a></td><td width="220"><a href="uebersicht/kingfisher.png">Kingfisher</a></td><td width="220"><a href="uebersicht/kitchen%20counter.png">Kitchen Counter</a></td></tr>
<tr><td width="220"><a href="uebersicht/kitchen%20cupboard.png">Kitchen Cupboard</a></td><td width="220"><a href="uebersicht/kitchen%20island.png">Kitchen Island</a></td><td width="220"><a href="uebersicht/kite%20shield.png">Kite Shield</a></td><td width="220"><a href="uebersicht/kiwi.png">Kiwi</a></td></tr>
<tr><td width="220"><a href="uebersicht/knight%20helmet.png">Knight Helmet</a></td><td width="220"><a href="uebersicht/koala.png">Koala</a></td><td width="220"><a href="uebersicht/koi%20fish.png">Koi Fish</a></td><td width="220"><a href="uebersicht/komodo%20dragon.png">Komodo Dragon</a></td></tr>
<tr><td width="220"><a href="uebersicht/krill.png">Krill</a></td><td width="220"><a href="uebersicht/kunai.png">Kunai</a></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>L</b> &nbsp;·&nbsp; 44 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/ladybug.png">Ladybug</a></td><td width="220"><a href="uebersicht/large%20fire%20effect.png">Large Fire Effect</a></td><td width="220"><a href="uebersicht/large%20keg.png">Large Keg</a></td><td width="220"><a href="uebersicht/large%20sack.png">Large Sack</a></td></tr>
<tr><td width="220"><a href="uebersicht/large%20sofa.png">Large Sofa</a></td><td width="220"><a href="uebersicht/laser%20pistol.png">Laser Pistol</a></td><td width="220"><a href="uebersicht/lava%20pool.png">Lava Pool</a></td><td width="220"><a href="uebersicht/lava%20splash.png">Lava Splash</a></td></tr>
<tr><td width="220"><a href="uebersicht/leaf%20insect.png">Leaf Insect</a></td><td width="220"><a href="uebersicht/leaf%20wreath.png">Leaf Wreath</a></td><td width="220"><a href="uebersicht/leather%20belt%20pouch.png">Leather Belt Pouch</a></td><td width="220"><a href="uebersicht/leather%20chestplate.png">Leather Chestplate</a></td></tr>
<tr><td width="220"><a href="uebersicht/leather%20helmet.png">Leather Helmet</a></td><td width="220"><a href="uebersicht/leather%20jacket.png">Leather Jacket</a></td><td width="220"><a href="uebersicht/leather%20pouch.png">Leather Pouch</a></td><td width="220"><a href="uebersicht/leather%20sandals.png">Leather Sandals</a></td></tr>
<tr><td width="220"><a href="uebersicht/leather%20strip%20bundle.png">Leather Strip Bundle</a></td><td width="220"><a href="uebersicht/leather%20trousers.png">Leather Trousers</a></td><td width="220"><a href="uebersicht/leopard.png">Leopard</a></td><td width="220"><a href="uebersicht/letter%20box.png">Letter Box</a></td></tr>
<tr><td width="220"><a href="uebersicht/level%20tool.png">Level Tool</a></td><td width="220"><a href="uebersicht/level%20up%20effect.png">Level Up Effect</a></td><td width="220"><a href="uebersicht/lever%20switch.png">Lever Switch</a></td><td width="220"><a href="uebersicht/levitation%20potion.png">Levitation Potion</a></td></tr>
<tr><td width="220"><a href="uebersicht/lichen%20patch.png">Lichen Patch</a></td><td width="220"><a href="uebersicht/light%20rune.png">Light Rune</a></td><td width="220"><a href="uebersicht/lightning%20spark.png">Lightning Spark</a></td><td width="220"><a href="uebersicht/lime.png">Lime</a></td></tr>
<tr><td width="220"><a href="uebersicht/linen%20cloth%20roll.png">Linen Cloth Roll</a></td><td width="220"><a href="uebersicht/linen%20shirt.png">Linen Shirt</a></td><td width="220"><a href="uebersicht/lion.png">Lion</a></td><td width="220"><a href="uebersicht/living%20scarecrow.png">Living Scarecrow</a></td></tr>
<tr><td width="220"><a href="uebersicht/llama.png">Llama</a></td><td width="220"><a href="uebersicht/lobster.png">Lobster</a></td><td width="220"><a href="uebersicht/locked%20box.png">Locked Box</a></td><td width="220"><a href="uebersicht/logging%20axe.png">Logging Axe</a></td></tr>
<tr><td width="220"><a href="uebersicht/long%20sword.png">Long Sword</a></td><td width="220"><a href="uebersicht/long%20tunic.png">Long Tunic</a></td><td width="220"><a href="uebersicht/longship.png">Longship</a></td><td width="220"><a href="uebersicht/lotus%20flower.png">Lotus Flower</a></td></tr>
<tr><td width="220"><a href="uebersicht/luck%20potion.png">Luck Potion</a></td><td width="220"><a href="uebersicht/lumber%20mill.png">Lumber Mill</a></td><td width="220"><a href="uebersicht/lunch%20box.png">Lunch Box</a></td><td width="220"><a href="uebersicht/lynx.png">Lynx</a></td></tr>
</table>
</details>

<details>
<summary><b>M</b> &nbsp;·&nbsp; 62 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/macaw.png">Macaw</a></td><td width="220"><a href="uebersicht/mace.png">Mace</a></td><td width="220"><a href="uebersicht/magic%20aura.png">Magic Aura</a></td><td width="220"><a href="uebersicht/magic%20dust%20pouch.png">Magic Dust Pouch</a></td></tr>
<tr><td width="220"><a href="uebersicht/magic%20ink%20bottle.png">Magic Ink Bottle</a></td><td width="220"><a href="uebersicht/magic%20medallion.png">Magic Medallion</a></td><td width="220"><a href="uebersicht/magic%20sparkle.png">Magic Sparkle</a></td><td width="220"><a href="uebersicht/magma%20vent.png">Magma Vent</a></td></tr>
<tr><td width="220"><a href="uebersicht/magpie.png">Magpie</a></td><td width="220"><a href="uebersicht/mailbox.png">Mailbox</a></td><td width="220"><a href="uebersicht/mallet.png">Mallet</a></td><td width="220"><a href="uebersicht/mana%20flask.png">Mana Flask</a></td></tr>
<tr><td width="220"><a href="uebersicht/mana%20rune.png">Mana Rune</a></td><td width="220"><a href="uebersicht/manatee.png">Manatee</a></td><td width="220"><a href="uebersicht/mango.png">Mango</a></td><td width="220"><a href="uebersicht/manta%20ray.png">Manta Ray</a></td></tr>
<tr><td width="220"><a href="uebersicht/mantis.png">Mantis</a></td><td width="220"><a href="uebersicht/map%20board.png">Map Board</a></td><td width="220"><a href="uebersicht/map%20table.png">Map Table</a></td><td width="220"><a href="uebersicht/marble%20bust.png">Marble Bust</a></td></tr>
<tr><td width="220"><a href="uebersicht/marigold.png">Marigold</a></td><td width="220"><a href="uebersicht/measuring%20tape.png">Measuring Tape</a></td><td width="220"><a href="uebersicht/meat%20pie.png">Meat Pie</a></td><td width="220"><a href="uebersicht/mechanical%20arm.png">Mechanical Arm</a></td></tr>
<tr><td width="220"><a href="uebersicht/meerkat.png">Meerkat</a></td><td width="220"><a href="uebersicht/melon%20slice.png">Melon Slice</a></td><td width="220"><a href="uebersicht/merchant%20ship.png">Merchant Ship</a></td><td width="220"><a href="uebersicht/message%20bottle.png">Message Bottle</a></td></tr>
<tr><td width="220"><a href="uebersicht/messenger%20bag.png">Messenger Bag</a></td><td width="220"><a href="uebersicht/metal%20canister.png">Metal Canister</a></td><td width="220"><a href="uebersicht/metal%20file.png">Metal File</a></td><td width="220"><a href="uebersicht/metal%20rivet%20bundle.png">Metal Rivet Bundle</a></td></tr>
<tr><td width="220"><a href="uebersicht/metal%20spring.png">Metal Spring</a></td><td width="220"><a href="uebersicht/mile%20marker.png">Mile Marker</a></td><td width="220"><a href="uebersicht/milk%20bottle.png">Milk Bottle</a></td><td width="220"><a href="uebersicht/mimic%20chest.png">Mimic Chest</a></td></tr>
<tr><td width="220"><a href="uebersicht/mine%20cart.png">Mine Cart</a></td><td width="220"><a href="uebersicht/mole.png">Mole</a></td><td width="220"><a href="uebersicht/monastery.png">Monastery</a></td><td width="220"><a href="uebersicht/monitor%20lizard.png">Monitor Lizard</a></td></tr>
<tr><td width="220"><a href="uebersicht/monk%20robe.png">Monk Robe</a></td><td width="220"><a href="uebersicht/moon%20medallion.png">Moon Medallion</a></td><td width="220"><a href="uebersicht/moose.png">Moose</a></td><td width="220"><a href="uebersicht/moray%20eel.png">Moray Eel</a></td></tr>
<tr><td width="220"><a href="uebersicht/morning%20star.png">Morning Star</a></td><td width="220"><a href="uebersicht/mosaic%20tile.png">Mosaic Tile</a></td><td width="220"><a href="uebersicht/mosquito.png">Mosquito</a></td><td width="220"><a href="uebersicht/moss%20golem.png">Moss Golem</a></td></tr>
<tr><td width="220"><a href="uebersicht/moss%20patch.png">Moss Patch</a></td><td width="220"><a href="uebersicht/mossy%20boulder.png">Mossy Boulder</a></td><td width="220"><a href="uebersicht/moth.png">Moth</a></td><td width="220"><a href="uebersicht/motor%20scooter.png">Motor Scooter</a></td></tr>
<tr><td width="220"><a href="uebersicht/mountain%20cabin.png">Mountain Cabin</a></td><td width="220"><a href="uebersicht/mounted%20butterfly.png">Mounted Butterfly</a></td><td width="220"><a href="uebersicht/mounted%20fish.png">Mounted Fish</a></td><td width="220"><a href="uebersicht/mouse.png">Mouse</a></td></tr>
<tr><td width="220"><a href="uebersicht/mud%20patch.png">Mud Patch</a></td><td width="220"><a href="uebersicht/mule.png">Mule</a></td><td width="220"><a href="uebersicht/mushroom%20ring.png">Mushroom Ring</a></td><td width="220"><a href="uebersicht/music%20box.png">Music Box</a></td></tr>
<tr><td width="220"><a href="uebersicht/musket.png">Musket</a></td><td width="220"><a href="uebersicht/mussel.png">Mussel</a></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>N</b> &nbsp;·&nbsp; 11 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/nail%20bundle.png">Nail Bundle</a></td><td width="220"><a href="uebersicht/narwhal.png">Narwhal</a></td><td width="220"><a href="uebersicht/nature.png">Nature</a></td><td width="220"><a href="uebersicht/nautilus.png">Nautilus</a></td></tr>
<tr><td width="220"><a href="uebersicht/neck%20scarf.png">Neck Scarf</a></td><td width="220"><a href="uebersicht/net%20needle.png">Net Needle</a></td><td width="220"><a href="uebersicht/newt.png">Newt</a></td><td width="220"><a href="uebersicht/night%20vision%20potion.png">Night Vision Potion</a></td></tr>
<tr><td width="220"><a href="uebersicht/nightingale.png">Nightingale</a></td><td width="220"><a href="uebersicht/nomad%20tent.png">Nomad Tent</a></td><td width="220"><a href="uebersicht/noodle%20bowl.png">Noodle Bowl</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>O</b> &nbsp;·&nbsp; 16 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/oatmeal%20bowl.png">Oatmeal Bowl</a></td><td width="220"><a href="uebersicht/obsidian%20sword.png">Obsidian Sword</a></td><td width="220"><a href="uebersicht/ocean%20trench.png">Ocean Trench</a></td><td width="220"><a href="uebersicht/octopus.png">Octopus</a></td></tr>
<tr><td width="220"><a href="uebersicht/oil%20lamp.png">Oil Lamp</a></td><td width="220"><a href="uebersicht/omelette.png">Omelette</a></td><td width="220"><a href="uebersicht/open%20letter.png">Open Letter</a></td><td width="220"><a href="uebersicht/orc%20shaman.png">Orc Shaman</a></td></tr>
<tr><td width="220"><a href="uebersicht/orca.png">Orca</a></td><td width="220"><a href="uebersicht/ornate%20chalice.png">Ornate Chalice</a></td><td width="220"><a href="uebersicht/ornate%20mirror.png">Ornate Mirror</a></td><td width="220"><a href="uebersicht/ornate%20shield.png">Ornate Shield</a></td></tr>
<tr><td width="220"><a href="uebersicht/ostrich.png">Ostrich</a></td><td width="220"><a href="uebersicht/otter.png">Otter</a></td><td width="220"><a href="uebersicht/owl.png">Owl</a></td><td width="220"><a href="uebersicht/ox%20cart.png">Ox Cart</a></td></tr>
</table>
</details>

<details>
<summary><b>P</b> &nbsp;·&nbsp; 56 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/padded%20dining%20chair.png">Padded Dining Chair</a></td><td width="220"><a href="uebersicht/padded%20stool.png">Padded Stool</a></td><td width="220"><a href="uebersicht/padded%20tunic.png">Padded Tunic</a></td><td width="220"><a href="uebersicht/pancake.png">Pancake</a></td></tr>
<tr><td width="220"><a href="uebersicht/pantry%20shelf.png">Pantry Shelf</a></td><td width="220"><a href="uebersicht/paper%20lantern.png">Paper Lantern</a></td><td width="220"><a href="uebersicht/paper%20stack.png">Paper Stack</a></td><td width="220"><a href="uebersicht/parachute.png">Parachute</a></td></tr>
<tr><td width="220"><a href="uebersicht/parcel%20box.png">Parcel Box</a></td><td width="220"><a href="uebersicht/parchment%20stack.png">Parchment Stack</a></td><td width="220"><a href="uebersicht/partridge.png">Partridge</a></td><td width="220"><a href="uebersicht/passenger%20train.png">Passenger Train</a></td></tr>
<tr><td width="220"><a href="uebersicht/pea%20plant.png">Pea Plant</a></td><td width="220"><a href="uebersicht/peacock.png">Peacock</a></td><td width="220"><a href="uebersicht/peasant%20dress.png">Peasant Dress</a></td><td width="220"><a href="uebersicht/pegasus.png">Pegasus</a></td></tr>
<tr><td width="220"><a href="uebersicht/pelican.png">Pelican</a></td><td width="220"><a href="uebersicht/peony.png">Peony</a></td><td width="220"><a href="uebersicht/pepper.png">Pepper</a></td><td width="220"><a href="uebersicht/pepper%20shaker.png">Pepper Shaker</a></td></tr>
<tr><td width="220"><a href="uebersicht/pheasant.png">Pheasant</a></td><td width="220"><a href="uebersicht/picnic%20basket.png">Picnic Basket</a></td><td width="220"><a href="uebersicht/pigeon.png">Pigeon</a></td><td width="220"><a href="uebersicht/pillow%20stack.png">Pillow Stack</a></td></tr>
<tr><td width="220"><a href="uebersicht/pine%20needle%20pile.png">Pine Needle Pile</a></td><td width="220"><a href="uebersicht/pipe%20elbow.png">Pipe Elbow</a></td><td width="220"><a href="uebersicht/pirate%20coat.png">Pirate Coat</a></td><td width="220"><a href="uebersicht/pirate%20flag.png">Pirate Flag</a></td></tr>
<tr><td width="220"><a href="uebersicht/pistol.png">Pistol</a></td><td width="220"><a href="uebersicht/pitcher%20plant.png">Pitcher Plant</a></td><td width="220"><a href="uebersicht/pitchfork.png">Pitchfork</a></td><td width="220"><a href="uebersicht/plankton.png">Plankton</a></td></tr>
<tr><td width="220"><a href="uebersicht/plate%20armor.png">Plate Armor</a></td><td width="220"><a href="uebersicht/platypus.png">Platypus</a></td><td width="220"><a href="uebersicht/plum.png">Plum</a></td><td width="220"><a href="uebersicht/poison%20cloud.png">Poison Cloud</a></td></tr>
<tr><td width="220"><a href="uebersicht/poison%20vial.png">Poison Vial</a></td><td width="220"><a href="uebersicht/police%20car.png">Police Car</a></td><td width="220"><a href="uebersicht/pomegranate.png">Pomegranate</a></td><td width="220"><a href="uebersicht/pond%20edge.png">Pond Edge</a></td></tr>
<tr><td width="220"><a href="uebersicht/porridge%20bowl.png">Porridge Bowl</a></td><td width="220"><a href="uebersicht/portal%20swirl.png">Portal Swirl</a></td><td width="220"><a href="uebersicht/pottery%20workshop.png">Pottery Workshop</a></td><td width="220"><a href="uebersicht/prawn.png">Prawn</a></td></tr>
<tr><td width="220"><a href="uebersicht/pressure%20gauge.png">Pressure Gauge</a></td><td width="220"><a href="uebersicht/pressure%20valve.png">Pressure Valve</a></td><td width="220"><a href="uebersicht/pretzel.png">Pretzel</a></td><td width="220"><a href="uebersicht/priest%20robe.png">Priest Robe</a></td></tr>
<tr><td width="220"><a href="uebersicht/pufferfish.png">Pufferfish</a></td><td width="220"><a href="uebersicht/pumpkin%20pie.png">Pumpkin Pie</a></td><td width="220"><a href="uebersicht/purple%20banner.png">Purple Banner</a></td><td width="220"><a href="uebersicht/purple%20dye%20pouch.png">Purple Dye Pouch</a></td></tr>
<tr><td width="220"><a href="uebersicht/purple%20flame%20effect.png">Purple Flame Effect</a></td><td width="220"><a href="uebersicht/purple%20tulip.png">Purple Tulip</a></td><td width="220"><a href="uebersicht/push%20button.png">Push Button</a></td><td width="220"><a href="uebersicht/python%20snake.png">Python Snake</a></td></tr>
</table>
</details>

<details>
<summary><b>Q</b> &nbsp;·&nbsp; 4 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/quail.png">Quail</a></td><td width="220"><a href="uebersicht/quartz%20cluster.png">Quartz Cluster</a></td><td width="220"><a href="uebersicht/quest%20notice.png">Quest Notice</a></td><td width="220"><a href="uebersicht/quiver%20case.png">Quiver Case</a></td></tr>
</table>
</details>

<details>
<summary><b>R</b> &nbsp;·&nbsp; 61 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/raccoon.png">Raccoon</a></td><td width="220"><a href="uebersicht/race%20car.png">Race Car</a></td><td width="220"><a href="uebersicht/railing.png">Railing</a></td><td width="220"><a href="uebersicht/railway%20crossing.png">Railway Crossing</a></td></tr>
<tr><td width="220"><a href="uebersicht/railway%20signal.png">Railway Signal</a></td><td width="220"><a href="uebersicht/rain%20drops.png">Rain Drops</a></td><td width="220"><a href="uebersicht/raincoat.png">Raincoat</a></td><td width="220"><a href="uebersicht/ranger%20hood.png">Ranger Hood</a></td></tr>
<tr><td width="220"><a href="uebersicht/rapier.png">Rapier</a></td><td width="220"><a href="uebersicht/raspberry.png">Raspberry</a></td><td width="220"><a href="uebersicht/rat.png">Rat</a></td><td width="220"><a href="uebersicht/rattlesnake.png">Rattlesnake</a></td></tr>
<tr><td width="220"><a href="uebersicht/raven.png">Raven</a></td><td width="220"><a href="uebersicht/reading%20chair.png">Reading Chair</a></td><td width="220"><a href="uebersicht/recipe%20book.png">Recipe Book</a></td><td width="220"><a href="uebersicht/red%20banner.png">Red Banner</a></td></tr>
<tr><td width="220"><a href="uebersicht/red%20desert%20rock.png">Red Desert Rock</a></td><td width="220"><a href="uebersicht/red%20dragon.png">Red Dragon</a></td><td width="220"><a href="uebersicht/red%20dye%20pouch.png">Red Dye Pouch</a></td><td width="220"><a href="uebersicht/red%20poppy.png">Red Poppy</a></td></tr>
<tr><td width="220"><a href="uebersicht/red%20rose%20bush.png">Red Rose Bush</a></td><td width="220"><a href="uebersicht/reeds.png">Reeds</a></td><td width="220"><a href="uebersicht/relic%20fragment.png">Relic Fragment</a></td><td width="220"><a href="uebersicht/repair%20kit.png">Repair Kit</a></td></tr>
<tr><td width="220"><a href="uebersicht/resin%20bottle.png">Resin Bottle</a></td><td width="220"><a href="uebersicht/rhinoceros%20beetle.png">Rhinoceros Beetle</a></td><td width="220"><a href="uebersicht/rice%20bowl.png">Rice Bowl</a></td><td width="220"><a href="uebersicht/rice%20bundle.png">Rice Bundle</a></td></tr>
<tr><td width="220"><a href="uebersicht/rifle.png">Rifle</a></td><td width="220"><a href="uebersicht/ripples.png">Ripples</a></td><td width="220"><a href="uebersicht/river%20bend.png">River Bend</a></td><td width="220"><a href="uebersicht/river%20ferry.png">River Ferry</a></td></tr>
<tr><td width="220"><a href="uebersicht/river%20spirit.png">River Spirit</a></td><td width="220"><a href="uebersicht/river%20stone.png">River Stone</a></td><td width="220"><a href="uebersicht/road%20lantern.png">Road Lantern</a></td><td width="220"><a href="uebersicht/road%20marker.png">Road Marker</a></td></tr>
<tr><td width="220"><a href="uebersicht/roasted%20chicken.png">Roasted Chicken</a></td><td width="220"><a href="uebersicht/robin.png">Robin</a></td><td width="220"><a href="uebersicht/rocket%20pod.png">Rocket Pod</a></td><td width="220"><a href="uebersicht/rocky%20ground.png">Rocky Ground</a></td></tr>
<tr><td width="220"><a href="uebersicht/roof%20gargoyle.png">Roof Gargoyle</a></td><td width="220"><a href="uebersicht/roof%20tile%20stack.png">Roof Tile Stack</a></td><td width="220"><a href="uebersicht/room%20divider.png">Room Divider</a></td><td width="220"><a href="uebersicht/rooster.png">Rooster</a></td></tr>
<tr><td width="220"><a href="uebersicht/rope%20coil.png">Rope Coil</a></td><td width="220"><a href="uebersicht/rope%20pulley.png">Rope Pulley</a></td><td width="220"><a href="uebersicht/round%20flask.png">Round Flask</a></td><td width="220"><a href="uebersicht/round%20shield.png">Round Shield</a></td></tr>
<tr><td width="220"><a href="uebersicht/royal%20armor.png">Royal Armor</a></td><td width="220"><a href="uebersicht/royal%20brooch.png">Royal Brooch</a></td><td width="220"><a href="uebersicht/royal%20carriage.png">Royal Carriage</a></td><td width="220"><a href="uebersicht/royal%20flag.png">Royal Flag</a></td></tr>
<tr><td width="220"><a href="uebersicht/royal%20knight.png">Royal Knight</a></td><td width="220"><a href="uebersicht/royal%20palace.png">Royal Palace</a></td><td width="220"><a href="uebersicht/royal%20robe.png">Royal Robe</a></td><td width="220"><a href="uebersicht/royal%20seal.png">Royal Seal</a></td></tr>
<tr><td width="220"><a href="uebersicht/rubber%20mallet.png">Rubber Mallet</a></td><td width="220"><a href="uebersicht/ruby%20necklace.png">Ruby Necklace</a></td><td width="220"><a href="uebersicht/ruler.png">Ruler</a></td><td width="220"><a href="uebersicht/rune%20stone.png">Rune Stone</a></td></tr>
<tr><td width="220"><a href="uebersicht/rusty%20sword.png">Rusty Sword</a></td><td width="220"></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>S</b> &nbsp;·&nbsp; 152 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/sabre.png">Sabre</a></td><td width="220"><a href="uebersicht/sailing%20ship.png">Sailing Ship</a></td><td width="220"><a href="uebersicht/sailor%20shirt.png">Sailor Shirt</a></td><td width="220"><a href="uebersicht/salamander.png">Salamander</a></td></tr>
<tr><td width="220"><a href="uebersicht/salmon.png">Salmon</a></td><td width="220"><a href="uebersicht/salt%20deposit.png">Salt Deposit</a></td><td width="220"><a href="uebersicht/salt%20shaker.png">Salt Shaker</a></td><td width="220"><a href="uebersicht/samurai%20helmet.png">Samurai Helmet</a></td></tr>
<tr><td width="220"><a href="uebersicht/sand%20patch.png">Sand Patch</a></td><td width="220"><a href="uebersicht/sandals.png">Sandals</a></td><td width="220"><a href="uebersicht/sandwich.png">Sandwich</a></td><td width="220"><a href="uebersicht/sapling.png">Sapling</a></td></tr>
<tr><td width="220"><a href="uebersicht/sapphire%20necklace.png">Sapphire Necklace</a></td><td width="220"><a href="uebersicht/satchel.png">Satchel</a></td><td width="220"><a href="uebersicht/sausage.png">Sausage</a></td><td width="220"><a href="uebersicht/sawdust%20pile.png">Sawdust Pile</a></td></tr>
<tr><td width="220"><a href="uebersicht/sawmill.png">Sawmill</a></td><td width="220"><a href="uebersicht/scale%20armor.png">Scale Armor</a></td><td width="220"><a href="uebersicht/scallop.png">Scallop</a></td><td width="220"><a href="uebersicht/scarab%20beetle.png">Scarab Beetle</a></td></tr>
<tr><td width="220"><a href="uebersicht/scimitar.png">Scimitar</a></td><td width="220"><a href="uebersicht/screw%20bundle.png">Screw Bundle</a></td><td width="220"><a href="uebersicht/scroll%20case.png">Scroll Case</a></td><td width="220"><a href="uebersicht/sea%20lion.png">Sea Lion</a></td></tr>
<tr><td width="220"><a href="uebersicht/sea%20otter.png">Sea Otter</a></td><td width="220"><a href="uebersicht/sea%20snake.png">Sea Snake</a></td><td width="220"><a href="uebersicht/sea%20turtle.png">Sea Turtle</a></td><td width="220"><a href="uebersicht/seagull.png">Seagull</a></td></tr>
<tr><td width="220"><a href="uebersicht/seahorse.png">Seahorse</a></td><td width="220"><a href="uebersicht/seal.png">Seal</a></td><td width="220"><a href="uebersicht/sealed%20envelope.png">Sealed Envelope</a></td><td width="220"><a href="uebersicht/shadow%20armor.png">Shadow Armor</a></td></tr>
<tr><td width="220"><a href="uebersicht/shadow%20creature.png">Shadow Creature</a></td><td width="220"><a href="uebersicht/shadow%20mist.png">Shadow Mist</a></td><td width="220"><a href="uebersicht/shallow%20water.png">Shallow Water</a></td><td width="220"><a href="uebersicht/shark.png">Shark</a></td></tr>
<tr><td width="220"><a href="uebersicht/shield.png">Shield</a></td><td width="220"><a href="uebersicht/shield%20bubble.png">Shield Bubble</a></td><td width="220"><a href="uebersicht/shop%20sign.png">Shop Sign</a></td><td width="220"><a href="uebersicht/short%20sword.png">Short Sword</a></td></tr>
<tr><td width="220"><a href="uebersicht/shorts.png">Shorts</a></td><td width="220"><a href="uebersicht/shrimp.png">Shrimp</a></td><td width="220"><a href="uebersicht/shuriken.png">Shuriken</a></td><td width="220"><a href="uebersicht/signal%20lamp.png">Signal Lamp</a></td></tr>
<tr><td width="220"><a href="uebersicht/silk%20cloth%20roll.png">Silk Cloth Roll</a></td><td width="220"><a href="uebersicht/silk%20scarf.png">Silk Scarf</a></td><td width="220"><a href="uebersicht/silkworm.png">Silkworm</a></td><td width="220"><a href="uebersicht/silver%20bracelet.png">Silver Bracelet</a></td></tr>
<tr><td width="220"><a href="uebersicht/silver%20coin%20stack.png">Silver Coin Stack</a></td><td width="220"><a href="uebersicht/silver%20crown.png">Silver Crown</a></td><td width="220"><a href="uebersicht/silver%20goblet.png">Silver Goblet</a></td><td width="220"><a href="uebersicht/silver%20sword.png">Silver Sword</a></td></tr>
<tr><td width="220"><a href="uebersicht/single%20bed.png">Single Bed</a></td><td width="220"><a href="uebersicht/skeleton%20archer.png">Skeleton Archer</a></td><td width="220"><a href="uebersicht/skeleton%20mage.png">Skeleton Mage</a></td><td width="220"><a href="uebersicht/skink.png">Skink</a></td></tr>
<tr><td width="220"><a href="uebersicht/skirt.png">Skirt</a></td><td width="220"><a href="uebersicht/sleep%20potion.png">Sleep Potion</a></td><td width="220"><a href="uebersicht/sleeveless%20tunic.png">Sleeveless Tunic</a></td><td width="220"><a href="uebersicht/sloth.png">Sloth</a></td></tr>
<tr><td width="220"><a href="uebersicht/small%20bookshelf.png">Small Bookshelf</a></td><td width="220"><a href="uebersicht/small%20fire%20effect.png">Small Fire Effect</a></td><td width="220"><a href="uebersicht/small%20keg.png">Small Keg</a></td><td width="220"><a href="uebersicht/small%20sack.png">Small Sack</a></td></tr>
<tr><td width="220"><a href="uebersicht/smith%20apron.png">Smith Apron</a></td><td width="220"><a href="uebersicht/smithing%20hammer.png">Smithing Hammer</a></td><td width="220"><a href="uebersicht/smithy%20chimney.png">Smithy Chimney</a></td><td width="220"><a href="uebersicht/smoke%20bomb.png">Smoke Bomb</a></td></tr>
<tr><td width="220"><a href="uebersicht/smoke%20puff.png">Smoke Puff</a></td><td width="220"><a href="uebersicht/snail.png">Snail</a></td><td width="220"><a href="uebersicht/snapping%20turtle.png">Snapping Turtle</a></td><td width="220"><a href="uebersicht/snow%20drift.png">Snow Drift</a></td></tr>
<tr><td width="220"><a href="uebersicht/snowy%20boulder.png">Snowy Boulder</a></td><td width="220"><a href="uebersicht/snowy%20owl.png">Snowy Owl</a></td><td width="220"><a href="uebersicht/soap%20bar.png">Soap Bar</a></td><td width="220"><a href="uebersicht/solar%20panel.png">Solar Panel</a></td></tr>
<tr><td width="220"><a href="uebersicht/soup%20bowl.png">Soup Bowl</a></td><td width="220"><a href="uebersicht/space%20rover.png">Space Rover</a></td><td width="220"><a href="uebersicht/spark%20effect.png">Spark Effect</a></td><td width="220"><a href="uebersicht/sparrow.png">Sparrow</a></td></tr>
<tr><td width="220"><a href="uebersicht/speed%20potion.png">Speed Potion</a></td><td width="220"><a href="uebersicht/spell%20parchment.png">Spell Parchment</a></td><td width="220"><a href="uebersicht/spell%20tome.png">Spell Tome</a></td><td width="220"><a href="uebersicht/spice%20rack.png">Spice Rack</a></td></tr>
<tr><td width="220"><a href="uebersicht/spiked%20club.png">Spiked Club</a></td><td width="220"><a href="uebersicht/spiked%20shield.png">Spiked Shield</a></td><td width="220"><a href="uebersicht/spiral%20staircase.png">Spiral Staircase</a></td><td width="220"><a href="uebersicht/sponge%20block.png">Sponge Block</a></td></tr>
<tr><td width="220"><a href="uebersicht/square%20flask.png">Square Flask</a></td><td width="220"><a href="uebersicht/squid.png">Squid</a></td><td width="220"><a href="uebersicht/squirrel.png">Squirrel</a></td><td width="220"><a href="uebersicht/staff.png">Staff</a></td></tr>
<tr><td width="220"><a href="uebersicht/stag%20beetle.png">Stag Beetle</a></td><td width="220"><a href="uebersicht/stagecoach.png">Stagecoach</a></td><td width="220"><a href="uebersicht/stamina%20potion.png">Stamina Potion</a></td><td width="220"><a href="uebersicht/standing%20mirror.png">Standing Mirror</a></td></tr>
<tr><td width="220"><a href="uebersicht/star%20burst.png">Star Burst</a></td><td width="220"><a href="uebersicht/star%20medallion.png">Star Medallion</a></td><td width="220"><a href="uebersicht/steak%20dinner.png">Steak Dinner</a></td><td width="220"><a href="uebersicht/steam%20boat.png">Steam Boat</a></td></tr>
<tr><td width="220"><a href="uebersicht/steam%20pipe.png">Steam Pipe</a></td><td width="220"><a href="uebersicht/steam%20puff.png">Steam Puff</a></td><td width="220"><a href="uebersicht/steam%20train%20car.png">Steam Train Car</a></td><td width="220"><a href="uebersicht/steam%20vent.png">Steam Vent</a></td></tr>
<tr><td width="220"><a href="uebersicht/steel%20chestplate.png">Steel Chestplate</a></td><td width="220"><a href="uebersicht/steel%20helmet.png">Steel Helmet</a></td><td width="220"><a href="uebersicht/steel%20plate%20stack.png">Steel Plate Stack</a></td><td width="220"><a href="uebersicht/steel%20shield.png">Steel Shield</a></td></tr>
<tr><td width="220"><a href="uebersicht/steel%20sword.png">Steel Sword</a></td><td width="220"><a href="uebersicht/step%20ladder.png">Step Ladder</a></td><td width="220"><a href="uebersicht/stew%20pot.png">Stew Pot</a></td><td width="220"><a href="uebersicht/stick%20insect.png">Stick Insect</a></td></tr>
<tr><td width="220"><a href="uebersicht/stingray.png">Stingray</a></td><td width="220"><a href="uebersicht/stone%20axe.png">Stone Axe</a></td><td width="220"><a href="uebersicht/stone%20bust.png">Stone Bust</a></td><td width="220"><a href="uebersicht/stone%20cottage.png">Stone Cottage</a></td></tr>
<tr><td width="220"><a href="uebersicht/stone%20direction%20sign.png">Stone Direction Sign</a></td><td width="220"><a href="uebersicht/stone%20fireplace.png">Stone Fireplace</a></td><td width="220"><a href="uebersicht/stone%20gargoyle.png">Stone Gargoyle</a></td><td width="220"><a href="uebersicht/stone%20gatehouse.png">Stone Gatehouse</a></td></tr>
<tr><td width="220"><a href="uebersicht/stone%20golem.png">Stone Golem</a></td><td width="220"><a href="uebersicht/stone%20hoe.png">Stone Hoe</a></td><td width="220"><a href="uebersicht/stone%20pickaxe.png">Stone Pickaxe</a></td><td width="220"><a href="uebersicht/stone%20plaque.png">Stone Plaque</a></td></tr>
<tr><td width="220"><a href="uebersicht/stone%20shard%20pile.png">Stone Shard Pile</a></td><td width="220"><a href="uebersicht/stone%20slab%20stack.png">Stone Slab Stack</a></td><td width="220"><a href="uebersicht/stone%20stairs.png">Stone Stairs</a></td><td width="220"><a href="uebersicht/stone%20watch%20post.png">Stone Watch Post</a></td></tr>
<tr><td width="220"><a href="uebersicht/storage%20bench.png">Storage Bench</a></td><td width="220"><a href="uebersicht/storage%20crate.png">Storage Crate</a></td><td width="220"><a href="uebersicht/storage%20shelf.png">Storage Shelf</a></td><td width="220"><a href="uebersicht/stork.png">Stork</a></td></tr>
<tr><td width="220"><a href="uebersicht/storm%20rune.png">Storm Rune</a></td><td width="220"><a href="uebersicht/straw%20hat.png">Straw Hat</a></td><td width="220"><a href="uebersicht/straw%20mattress.png">Straw Mattress</a></td><td width="220"><a href="uebersicht/strawberry.png">Strawberry</a></td></tr>
<tr><td width="220"><a href="uebersicht/street%20lamp.png">Street Lamp</a></td><td width="220"><a href="uebersicht/strength%20potion.png">Strength Potion</a></td><td width="220"><a href="uebersicht/string%20lights.png">String Lights</a></td><td width="220"><a href="uebersicht/striped%20flag.png">Striped Flag</a></td></tr>
<tr><td width="220"><a href="uebersicht/submarine%20hatch.png">Submarine Hatch</a></td><td width="220"><a href="uebersicht/sugar%20bowl.png">Sugar Bowl</a></td><td width="220"><a href="uebersicht/summoning%20flash.png">Summoning Flash</a></td><td width="220"><a href="uebersicht/summoning%20rune.png">Summoning Rune</a></td></tr>
<tr><td width="220"><a href="uebersicht/sun%20medallion.png">Sun Medallion</a></td><td width="220"><a href="uebersicht/sunflower%20sprout.png">Sunflower Sprout</a></td><td width="220"><a href="uebersicht/supply%20wagon.png">Supply Wagon</a></td><td width="220"><a href="uebersicht/sushi%20roll.png">Sushi Roll</a></td></tr>
<tr><td width="220"><a href="uebersicht/swan.png">Swan</a></td><td width="220"><a href="uebersicht/swift.png">Swift</a></td><td width="220"><a href="uebersicht/sword.png">Sword</a></td><td width="220"><a href="uebersicht/swordfish.png">Swordfish</a></td></tr>
</table>
</details>

<details>
<summary><b>T</b> &nbsp;·&nbsp; 43 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/tadpole.png">Tadpole</a></td><td width="220"><a href="uebersicht/tailor%20table.png">Tailor Table</a></td><td width="220"><a href="uebersicht/tall%20bookshelf.png">Tall Bookshelf</a></td><td width="220"><a href="uebersicht/tar%20bucket.png">Tar Bucket</a></td></tr>
<tr><td width="220"><a href="uebersicht/teleport%20flash.png">Teleport Flash</a></td><td width="220"><a href="uebersicht/teleport%20rune.png">Teleport Rune</a></td><td width="220"><a href="uebersicht/termite.png">Termite</a></td><td width="220"><a href="uebersicht/thatched%20hut.png">Thatched Hut</a></td></tr>
<tr><td width="220"><a href="uebersicht/thermometer.png">Thermometer</a></td><td width="220"><a href="uebersicht/thermos.png">Thermos</a></td><td width="220"><a href="uebersicht/thorn%20bush.png">Thorn Bush</a></td><td width="220"><a href="uebersicht/throwing%20knife.png">Throwing Knife</a></td></tr>
<tr><td width="220"><a href="uebersicht/thunder%20bomb.png">Thunder Bomb</a></td><td width="220"><a href="uebersicht/tick.png">Tick</a></td><td width="220"><a href="uebersicht/tiger.png">Tiger</a></td><td width="220"><a href="uebersicht/toad.png">Toad</a></td></tr>
<tr><td width="220"><a href="uebersicht/toggle%20switch.png">Toggle Switch</a></td><td width="220"><a href="uebersicht/tomato%20vine.png">Tomato Vine</a></td><td width="220"><a href="uebersicht/tombstone%20cross.png">Tombstone Cross</a></td><td width="220"><a href="uebersicht/tool%20belt.png">Tool Belt</a></td></tr>
<tr><td width="220"><a href="uebersicht/tool%20chest.png">Tool Chest</a></td><td width="220"><a href="uebersicht/toolbox.png">Toolbox</a></td><td width="220"><a href="uebersicht/tortoise.png">Tortoise</a></td><td width="220"><a href="uebersicht/tower%20shield.png">Tower Shield</a></td></tr>
<tr><td width="220"><a href="uebersicht/town%20gate.png">Town Gate</a></td><td width="220"><a href="uebersicht/town%20hall.png">Town Hall</a></td><td width="220"><a href="uebersicht/town%20notice.png">Town Notice</a></td><td width="220"><a href="uebersicht/tractor%20trailer.png">Tractor Trailer</a></td></tr>
<tr><td width="220"><a href="uebersicht/trail%20marker.png">Trail Marker</a></td><td width="220"><a href="uebersicht/travel%20bag.png">Travel Bag</a></td><td width="220"><a href="uebersicht/traveler%20coat.png">Traveler Coat</a></td><td width="220"><a href="uebersicht/traveler%20trousers.png">Traveler Trousers</a></td></tr>
<tr><td width="220"><a href="uebersicht/treasure%20marker.png">Treasure Marker</a></td><td width="220"><a href="uebersicht/treasure%20pearl.png">Treasure Pearl</a></td><td width="220"><a href="uebersicht/tree.png">Tree</a></td><td width="220"><a href="uebersicht/tree%20frog.png">Tree Frog</a></td></tr>
<tr><td width="220"><a href="uebersicht/tree%20roots.png">Tree Roots</a></td><td width="220"><a href="uebersicht/tree%20spirit.png">Tree Spirit</a></td><td width="220"><a href="uebersicht/tree%20stump.png">Tree Stump</a></td><td width="220"><a href="uebersicht/tuna.png">Tuna</a></td></tr>
<tr><td width="220"><a href="uebersicht/tunic.png">Tunic</a></td><td width="220"><a href="uebersicht/turkey.png">Turkey</a></td><td width="220"><a href="uebersicht/turtle%20hatchling.png">Turtle Hatchling</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>U</b> &nbsp;·&nbsp; 1 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/urn.png">Urn</a></td><td width="220"></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>V</b> &nbsp;·&nbsp; 10 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/vanity%20table.png">Vanity Table</a></td><td width="220"><a href="uebersicht/vase.png">Vase</a></td><td width="220"><a href="uebersicht/vegetable%20stew.png">Vegetable Stew</a></td><td width="220"><a href="uebersicht/venus%20flytrap.png">Venus Flytrap</a></td></tr>
<tr><td width="220"><a href="uebersicht/vest.png">Vest</a></td><td width="220"><a href="uebersicht/viking%20helmet.png">Viking Helmet</a></td><td width="220"><a href="uebersicht/viper.png">Viper</a></td><td width="220"><a href="uebersicht/vise.png">Vise</a></td></tr>
<tr><td width="220"><a href="uebersicht/volcanic%20rock.png">Volcanic Rock</a></td><td width="220"><a href="uebersicht/vulture.png">Vulture</a></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>W</b> &nbsp;·&nbsp; 95 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/waffle.png">Waffle</a></td><td width="220"><a href="uebersicht/waistcoat.png">Waistcoat</a></td><td width="220"><a href="uebersicht/wall%20banner.png">Wall Banner</a></td><td width="220"><a href="uebersicht/wall%20clock.png">Wall Clock</a></td></tr>
<tr><td width="220"><a href="uebersicht/wall%20sconce.png">Wall Sconce</a></td><td width="220"><a href="uebersicht/wall%20shelf.png">Wall Shelf</a></td><td width="220"><a href="uebersicht/wall%20shield%20decor.png">Wall Shield Decor</a></td><td width="220"><a href="uebersicht/wall%20tapestry.png">Wall Tapestry</a></td></tr>
<tr><td width="220"><a href="uebersicht/walrus.png">Walrus</a></td><td width="220"><a href="uebersicht/wanted%20notice.png">Wanted Notice</a></td><td width="220"><a href="uebersicht/war%20galley.png">War Galley</a></td><td width="220"><a href="uebersicht/warding%20rune.png">Warding Rune</a></td></tr>
<tr><td width="220"><a href="uebersicht/wardrobe%20drawer.png">Wardrobe Drawer</a></td><td width="220"><a href="uebersicht/warhammer.png">Warhammer</a></td><td width="220"><a href="uebersicht/warning%20beacon.png">Warning Beacon</a></td><td width="220"><a href="uebersicht/warning%20sign.png">Warning Sign</a></td></tr>
<tr><td width="220"><a href="uebersicht/wash%20basin.png">Wash Basin</a></td><td width="220"><a href="uebersicht/wasp.png">Wasp</a></td><td width="220"><a href="uebersicht/water%20barrel.png">Water Barrel</a></td><td width="220"><a href="uebersicht/water%20breathing%20potion.png">Water Breathing Potion</a></td></tr>
<tr><td width="220"><a href="uebersicht/water%20hyacinth.png">Water Hyacinth</a></td><td width="220"><a href="uebersicht/water%20jug.png">Water Jug</a></td><td width="220"><a href="uebersicht/water%20mill.png">Water Mill</a></td><td width="220"><a href="uebersicht/water%20pipe.png">Water Pipe</a></td></tr>
<tr><td width="220"><a href="uebersicht/water%20pump.png">Water Pump</a></td><td width="220"><a href="uebersicht/water%20splash.png">Water Splash</a></td><td width="220"><a href="uebersicht/water%20stream.png">Water Stream</a></td><td width="220"><a href="uebersicht/water%20tower.png">Water Tower</a></td></tr>
<tr><td width="220"><a href="uebersicht/water%20wheel.png">Water Wheel</a></td><td width="220"><a href="uebersicht/wax%20block.png">Wax Block</a></td><td width="220"><a href="uebersicht/wax%20seal%20stamp.png">Wax Seal Stamp</a></td><td width="220"><a href="uebersicht/weapon%20shop.png">Weapon Shop</a></td></tr>
<tr><td width="220"><a href="uebersicht/weaver%20workshop.png">Weaver Workshop</a></td><td width="220"><a href="uebersicht/weevil.png">Weevil</a></td><td width="220"><a href="uebersicht/well%20crank.png">Well Crank</a></td><td width="220"><a href="uebersicht/whale.png">Whale</a></td></tr>
<tr><td width="220"><a href="uebersicht/wheat%20bundle.png">Wheat Bundle</a></td><td width="220"><a href="uebersicht/whip.png">Whip</a></td><td width="220"><a href="uebersicht/white%20orchid.png">White Orchid</a></td><td width="220"><a href="uebersicht/white%20rose%20bush.png">White Rose Bush</a></td></tr>
<tr><td width="220"><a href="uebersicht/wicker%20hamper.png">Wicker Hamper</a></td><td width="220"><a href="uebersicht/wide%20brim%20hat.png">Wide Brim Hat</a></td><td width="220"><a href="uebersicht/wild%20grass.png">Wild Grass</a></td><td width="220"><a href="uebersicht/wild%20pig.png">Wild Pig</a></td></tr>
<tr><td width="220"><a href="uebersicht/winch.png">Winch</a></td><td width="220"><a href="uebersicht/wind%20chime.png">Wind Chime</a></td><td width="220"><a href="uebersicht/wind%20spirit.png">Wind Spirit</a></td><td width="220"><a href="uebersicht/wind%20swirl.png">Wind Swirl</a></td></tr>
<tr><td width="220"><a href="uebersicht/wind%20turbine.png">Wind Turbine</a></td><td width="220"><a href="uebersicht/windmill%20house.png">Windmill House</a></td><td width="220"><a href="uebersicht/window%20shutter.png">Window Shutter</a></td><td width="220"><a href="uebersicht/wine%20cask.png">Wine Cask</a></td></tr>
<tr><td width="220"><a href="uebersicht/winter%20coat.png">Winter Coat</a></td><td width="220"><a href="uebersicht/wizard%20robe.png">Wizard Robe</a></td><td width="220"><a href="uebersicht/wombat.png">Wombat</a></td><td width="220"><a href="uebersicht/wood%20chisel.png">Wood Chisel</a></td></tr>
<tr><td width="220"><a href="uebersicht/wood%20duck.png">Wood Duck</a></td><td width="220"><a href="uebersicht/wood%20saw.png">Wood Saw</a></td><td width="220"><a href="uebersicht/wood%20stove.png">Wood Stove</a></td><td width="220"><a href="uebersicht/wooden%20arrow%20sign.png">Wooden Arrow Sign</a></td></tr>
<tr><td width="220"><a href="uebersicht/wooden%20barrel.png">Wooden Barrel</a></td><td width="220"><a href="uebersicht/wooden%20bookshelf.png">Wooden Bookshelf</a></td><td width="220"><a href="uebersicht/wooden%20box.png">Wooden Box</a></td><td width="220"><a href="uebersicht/wooden%20bucket.png">Wooden Bucket</a></td></tr>
<tr><td width="220"><a href="uebersicht/wooden%20bunk%20bed.png">Wooden Bunk Bed</a></td><td width="220"><a href="uebersicht/wooden%20chest.png">Wooden Chest</a></td><td width="220"><a href="uebersicht/wooden%20club.png">Wooden Club</a></td><td width="220"><a href="uebersicht/wooden%20cottage.png">Wooden Cottage</a></td></tr>
<tr><td width="220"><a href="uebersicht/wooden%20dining%20chair.png">Wooden Dining Chair</a></td><td width="220"><a href="uebersicht/wooden%20dowel%20bundle.png">Wooden Dowel Bundle</a></td><td width="220"><a href="uebersicht/wooden%20footstool.png">Wooden Footstool</a></td><td width="220"><a href="uebersicht/wooden%20gatehouse.png">Wooden Gatehouse</a></td></tr>
<tr><td width="220"><a href="uebersicht/wooden%20gear.png">Wooden Gear</a></td><td width="220"><a href="uebersicht/wooden%20ladder.png">Wooden Ladder</a></td><td width="220"><a href="uebersicht/wooden%20loveseat.png">Wooden Loveseat</a></td><td width="220"><a href="uebersicht/wooden%20mask.png">Wooden Mask</a></td></tr>
<tr><td width="220"><a href="uebersicht/wooden%20plank%20stack.png">Wooden Plank Stack</a></td><td width="220"><a href="uebersicht/wooden%20plaque.png">Wooden Plaque</a></td><td width="220"><a href="uebersicht/wooden%20rowboat.png">Wooden Rowboat</a></td><td width="220"><a href="uebersicht/wooden%20shield.png">Wooden Shield</a></td></tr>
<tr><td width="220"><a href="uebersicht/wooden%20shovel.png">Wooden Shovel</a></td><td width="220"><a href="uebersicht/wooden%20stairs.png">Wooden Stairs</a></td><td width="220"><a href="uebersicht/wooden%20sword.png">Wooden Sword</a></td><td width="220"><a href="uebersicht/wooden%20watch%20post.png">Wooden Watch Post</a></td></tr>
<tr><td width="220"><a href="uebersicht/woodpecker.png">Woodpecker</a></td><td width="220"><a href="uebersicht/wool%20scarf.png">Wool Scarf</a></td><td width="220"><a href="uebersicht/wool%20shirt.png">Wool Shirt</a></td><td width="220"><a href="uebersicht/wool%20socks.png">Wool Socks</a></td></tr>
<tr><td width="220"><a href="uebersicht/wool%20trousers.png">Wool Trousers</a></td><td width="220"><a href="uebersicht/wool%20yarn%20ball.png">Wool Yarn Ball</a></td><td width="220"><a href="uebersicht/work%20desk.png">Work Desk</a></td><td width="220"><a href="uebersicht/woven%20basket.png">Woven Basket</a></td></tr>
<tr><td width="220"><a href="uebersicht/woven%20carpet.png">Woven Carpet</a></td><td width="220"><a href="uebersicht/writing%20desk.png">Writing Desk</a></td><td width="220"><a href="uebersicht/writing%20table.png">Writing Table</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>Y</b> &nbsp;·&nbsp; 3 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/yak.png">Yak</a></td><td width="220"><a href="uebersicht/yellow%20dye%20pouch.png">Yellow Dye Pouch</a></td><td width="220"><a href="uebersicht/yellow%20tulip.png">Yellow Tulip</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>Z</b> &nbsp;·&nbsp; 2 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="uebersicht/zombie%20farmer.png">Zombie Farmer</a></td><td width="220"><a href="uebersicht/zombie%20knight.png">Zombie Knight</a></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

---

<div align="center">

**[⬆ Back to top](#-pixel-art-1616)**

</div>
