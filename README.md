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
<td align="center"><a href="red%20dragon/uebersicht.png"><img src="red%20dragon/uebersicht.png" width="260" alt="Red Dragon"></a><br><b>Red Dragon</b></td>
<td align="center"><a href="axe/uebersicht.png"><img src="axe/uebersicht.png" width="260" alt="Axe"></a><br><b>Axe</b></td>
<td align="center"><a href="owl/uebersicht.png"><img src="owl/uebersicht.png" width="260" alt="Owl"></a><br><b>Owl</b></td>
</tr>
<tr>
<td align="center"><a href="wooden%20chest/uebersicht.png"><img src="wooden%20chest/uebersicht.png" width="260" alt="Wooden Chest"></a><br><b>Wooden Chest</b></td>
<td align="center"><a href="pumpkin%20pie/uebersicht.png"><img src="pumpkin%20pie/uebersicht.png" width="260" alt="Pumpkin Pie"></a><br><b>Pumpkin Pie</b></td>
<td align="center"><a href="sailing%20ship/uebersicht.png"><img src="sailing%20ship/uebersicht.png" width="260" alt="Sailing Ship"></a><br><b>Sailing Ship</b></td>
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
    if path.name == "uebersicht.png":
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
│   ├── 1000.png
│   └── uebersicht.png   # overview sheet
└── README.md
```

## 📚 Catalog

Open a letter, then click a subject to see all its variations.

<details>
<summary><b>A</b> &nbsp;·&nbsp; 36 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="acid%20flask/uebersicht.png">Acid Flask</a></td><td width="220"><a href="agave%20plant/uebersicht.png">Agave Plant</a></td><td width="220"><a href="airship%20cabin/uebersicht.png">Airship Cabin</a></td><td width="220"><a href="airship%20propeller/uebersicht.png">Airship Propeller</a></td></tr>
<tr><td width="220"><a href="albatross/uebersicht.png">Albatross</a></td><td width="220"><a href="alchemy%20table/uebersicht.png">Alchemy Table</a></td><td width="220"><a href="alligator/uebersicht.png">Alligator</a></td><td width="220"><a href="aloe%20plant/uebersicht.png">Aloe Plant</a></td></tr>
<tr><td width="220"><a href="alpaca/uebersicht.png">Alpaca</a></td><td width="220"><a href="ambulance/uebersicht.png">Ambulance</a></td><td width="220"><a href="amethyst%20cluster/uebersicht.png">Amethyst Cluster</a></td><td width="220"><a href="amphora/uebersicht.png">Amphora</a></td></tr>
<tr><td width="220"><a href="ancient%20coin%20stack/uebersicht.png">Ancient Coin Stack</a></td><td width="220"><a href="ancient%20compass/uebersicht.png">Ancient Compass</a></td><td width="220"><a href="ancient%20grimoire/uebersicht.png">Ancient Grimoire</a></td><td width="220"><a href="ancient%20scepter/uebersicht.png">Ancient Scepter</a></td></tr>
<tr><td width="220"><a href="anglerfish/uebersicht.png">Anglerfish</a></td><td width="220"><a href="anole/uebersicht.png">Anole</a></td><td width="220"><a href="ant/uebersicht.png">Ant</a></td><td width="220"><a href="anteater/uebersicht.png">Anteater</a></td></tr>
<tr><td width="220"><a href="antidote%20vial/uebersicht.png">Antidote Vial</a></td><td width="220"><a href="antler%20trophy/uebersicht.png">Antler Trophy</a></td><td width="220"><a href="apothecary%20shop/uebersicht.png">Apothecary Shop</a></td><td width="220"><a href="apothecary%20sign/uebersicht.png">Apothecary Sign</a></td></tr>
<tr><td width="220"><a href="apple%20pie/uebersicht.png">Apple Pie</a></td><td width="220"><a href="apricot/uebersicht.png">Apricot</a></td><td width="220"><a href="apron/uebersicht.png">Apron</a></td><td width="220"><a href="archer%20hood/uebersicht.png">Archer Hood</a></td></tr>
<tr><td width="220"><a href="armadillo/uebersicht.png">Armadillo</a></td><td width="220"><a href="armor%20shop/uebersicht.png">Armor Shop</a></td><td width="220"><a href="ash%20pile/uebersicht.png">Ash Pile</a></td><td width="220"><a href="atlas%20book/uebersicht.png">Atlas Book</a></td></tr>
<tr><td width="220"><a href="autumn%20leaf%20pile/uebersicht.png">Autumn Leaf Pile</a></td><td width="220"><a href="avocado/uebersicht.png">Avocado</a></td><td width="220"><a href="axe/uebersicht.png">Axe</a></td><td width="220"><a href="axolotl/uebersicht.png">Axolotl</a></td></tr>
</table>
</details>

<details>
<summary><b>B</b> &nbsp;·&nbsp; 69 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="baby%20dragon/uebersicht.png">Baby Dragon</a></td><td width="220"><a href="baby%20griffin/uebersicht.png">Baby Griffin</a></td><td width="220"><a href="baby%20unicorn/uebersicht.png">Baby Unicorn</a></td><td width="220"><a href="bacon%20strip/uebersicht.png">Bacon Strip</a></td></tr>
<tr><td width="220"><a href="badger/uebersicht.png">Badger</a></td><td width="220"><a href="baguette/uebersicht.png">Baguette</a></td><td width="220"><a href="balcony%20railing/uebersicht.png">Balcony Railing</a></td><td width="220"><a href="barn%20owl/uebersicht.png">Barn Owl</a></td></tr>
<tr><td width="220"><a href="barometer/uebersicht.png">Barometer</a></td><td width="220"><a href="barrel/uebersicht.png">Barrel</a></td><td width="220"><a href="basalt%20column/uebersicht.png">Basalt Column</a></td><td width="220"><a href="bathtub/uebersicht.png">Bathtub</a></td></tr>
<tr><td width="220"><a href="battery%20pack/uebersicht.png">Battery Pack</a></td><td width="220"><a href="battle%20hammer/uebersicht.png">Battle Hammer</a></td><td width="220"><a href="battle%20robe/uebersicht.png">Battle Robe</a></td><td width="220"><a href="bean%20plant/uebersicht.png">Bean Plant</a></td></tr>
<tr><td width="220"><a href="beaver/uebersicht.png">Beaver</a></td><td width="220"><a href="bed%20frame/uebersicht.png">Bed Frame</a></td><td width="220"><a href="bedside%20lamp/uebersicht.png">Bedside Lamp</a></td><td width="220"><a href="bee/uebersicht.png">Bee</a></td></tr>
<tr><td width="220"><a href="beetle/uebersicht.png">Beetle</a></td><td width="220"><a href="bell%20pepper/uebersicht.png">Bell Pepper</a></td><td width="220"><a href="bell%20tower/uebersicht.png">Bell Tower</a></td><td width="220"><a href="bellows/uebersicht.png">Bellows</a></td></tr>
<tr><td width="220"><a href="beluga%20whale/uebersicht.png">Beluga Whale</a></td><td width="220"><a href="beret/uebersicht.png">Beret</a></td><td width="220"><a href="berry%20pie/uebersicht.png">Berry Pie</a></td><td width="220"><a href="bestiary%20book/uebersicht.png">Bestiary Book</a></td></tr>
<tr><td width="220"><a href="bicycle%20wheel/uebersicht.png">Bicycle Wheel</a></td><td width="220"><a href="bison/uebersicht.png">Bison</a></td><td width="220"><a href="black%20pearl/uebersicht.png">Black Pearl</a></td><td width="220"><a href="blackberry/uebersicht.png">Blackberry</a></td></tr>
<tr><td width="220"><a href="blacksmith%20forge/uebersicht.png">Blacksmith Forge</a></td><td width="220"><a href="blacksmith%20sign/uebersicht.png">Blacksmith Sign</a></td><td width="220"><a href="blacksmith%20workbench/uebersicht.png">Blacksmith Workbench</a></td><td width="220"><a href="blank%20parchment/uebersicht.png">Blank Parchment</a></td></tr>
<tr><td width="220"><a href="blowpipe/uebersicht.png">Blowpipe</a></td><td width="220"><a href="blue%20banner/uebersicht.png">Blue Banner</a></td><td width="220"><a href="blue%20bottle/uebersicht.png">Blue Bottle</a></td><td width="220"><a href="blue%20dragon/uebersicht.png">Blue Dragon</a></td></tr>
<tr><td width="220"><a href="blue%20dye%20pouch/uebersicht.png">Blue Dye Pouch</a></td><td width="220"><a href="blue%20flame%20effect/uebersicht.png">Blue Flame Effect</a></td><td width="220"><a href="blue%20jay/uebersicht.png">Blue Jay</a></td><td width="220"><a href="blue%20orchid/uebersicht.png">Blue Orchid</a></td></tr>
<tr><td width="220"><a href="blue%20poppy/uebersicht.png">Blue Poppy</a></td><td width="220"><a href="blue%20whale/uebersicht.png">Blue Whale</a></td><td width="220"><a href="blueberry/uebersicht.png">Blueberry</a></td><td width="220"><a href="boa%20constrictor/uebersicht.png">Boa Constrictor</a></td></tr>
<tr><td width="220"><a href="boar/uebersicht.png">Boar</a></td><td width="220"><a href="boiled%20egg/uebersicht.png">Boiled Egg</a></td><td width="220"><a href="bow/uebersicht.png">Bow</a></td><td width="220"><a href="bow%20saw/uebersicht.png">Bow Saw</a></td></tr>
<tr><td width="220"><a href="brace%20and%20bit/uebersicht.png">Brace And Bit</a></td><td width="220"><a href="brass%20gear/uebersicht.png">Brass Gear</a></td><td width="220"><a href="brass%20handle/uebersicht.png">Brass Handle</a></td><td width="220"><a href="bread%20loaf/uebersicht.png">Bread Loaf</a></td></tr>
<tr><td width="220"><a href="bread%20oven/uebersicht.png">Bread Oven</a></td><td width="220"><a href="brick%20stack/uebersicht.png">Brick Stack</a></td><td width="220"><a href="broccoli/uebersicht.png">Broccoli</a></td><td width="220"><a href="bronze%20chestplate/uebersicht.png">Bronze Chestplate</a></td></tr>
<tr><td width="220"><a href="bronze%20sword/uebersicht.png">Bronze Sword</a></td><td width="220"><a href="bubbles/uebersicht.png">Bubbles</a></td><td width="220"><a href="buckler/uebersicht.png">Buckler</a></td><td width="220"><a href="buffalo/uebersicht.png">Buffalo</a></td></tr>
<tr><td width="220"><a href="bulletin%20board/uebersicht.png">Bulletin Board</a></td><td width="220"><a href="bullfrog/uebersicht.png">Bullfrog</a></td><td width="220"><a href="bumblebee/uebersicht.png">Bumblebee</a></td><td width="220"><a href="butter%20dish/uebersicht.png">Butter Dish</a></td></tr>
<tr><td width="220"><a href="butterfly/uebersicht.png">Butterfly</a></td><td width="220"></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>C</b> &nbsp;·&nbsp; 88 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="cabbage/uebersicht.png">Cabbage</a></td><td width="220"><a href="cabbage%20plant/uebersicht.png">Cabbage Plant</a></td><td width="220"><a href="cable%20car/uebersicht.png">Cable Car</a></td><td width="220"><a href="camel/uebersicht.png">Camel</a></td></tr>
<tr><td width="220"><a href="camp%20marker/uebersicht.png">Camp Marker</a></td><td width="220"><a href="camping%20chair/uebersicht.png">Camping Chair</a></td><td width="220"><a href="canary/uebersicht.png">Canary</a></td><td width="220"><a href="canteen/uebersicht.png">Canteen</a></td></tr>
<tr><td width="220"><a href="cargo%20train/uebersicht.png">Cargo Train</a></td><td width="220"><a href="carnivorous%20plant/uebersicht.png">Carnivorous Plant</a></td><td width="220"><a href="carpenter%20shop/uebersicht.png">Carpenter Shop</a></td><td width="220"><a href="carving%20knife/uebersicht.png">Carving Knife</a></td></tr>
<tr><td width="220"><a href="castle%20keep/uebersicht.png">Castle Keep</a></td><td width="220"><a href="castle%20turret/uebersicht.png">Castle Turret</a></td><td width="220"><a href="castle%20wall%20section/uebersicht.png">Castle Wall Section</a></td><td width="220"><a href="caterpillar/uebersicht.png">Caterpillar</a></td></tr>
<tr><td width="220"><a href="cattail/uebersicht.png">Cattail</a></td><td width="220"><a href="cave%20crystal/uebersicht.png">Cave Crystal</a></td><td width="220"><a href="cave%20mushroom/uebersicht.png">Cave Mushroom</a></td><td width="220"><a href="cave%20stalactite/uebersicht.png">Cave Stalactite</a></td></tr>
<tr><td width="220"><a href="cave%20stalagmite/uebersicht.png">Cave Stalagmite</a></td><td width="220"><a href="ceiling%20chandelier/uebersicht.png">Ceiling Chandelier</a></td><td width="220"><a href="cement%20bag/uebersicht.png">Cement Bag</a></td><td width="220"><a href="ceramic%20jug/uebersicht.png">Ceramic Jug</a></td></tr>
<tr><td width="220"><a href="ceramic%20mask/uebersicht.png">Ceramic Mask</a></td><td width="220"><a href="ceramic%20pot/uebersicht.png">Ceramic Pot</a></td><td width="220"><a href="ceremonial%20sword/uebersicht.png">Ceremonial Sword</a></td><td width="220"><a href="chain%20pulley/uebersicht.png">Chain Pulley</a></td></tr>
<tr><td width="220"><a href="chain%20whip/uebersicht.png">Chain Whip</a></td><td width="220"><a href="chainmail%20shirt/uebersicht.png">Chainmail Shirt</a></td><td width="220"><a href="chainsaw/uebersicht.png">Chainsaw</a></td><td width="220"><a href="chaise%20lounge/uebersicht.png">Chaise Lounge</a></td></tr>
<tr><td width="220"><a href="chakram/uebersicht.png">Chakram</a></td><td width="220"><a href="chameleon/uebersicht.png">Chameleon</a></td><td width="220"><a href="charcoal%20pile/uebersicht.png">Charcoal Pile</a></td><td width="220"><a href="checkered%20flag/uebersicht.png">Checkered Flag</a></td></tr>
<tr><td width="220"><a href="cheetah/uebersicht.png">Cheetah</a></td><td width="220"><a href="chef%20apron/uebersicht.png">Chef Apron</a></td><td width="220"><a href="chipmunk/uebersicht.png">Chipmunk</a></td><td width="220"><a href="chrysanthemum/uebersicht.png">Chrysanthemum</a></td></tr>
<tr><td width="220"><a href="cicada/uebersicht.png">Cicada</a></td><td width="220"><a href="city%20wall%20section/uebersicht.png">City Wall Section</a></td><td width="220"><a href="clam/uebersicht.png">Clam</a></td><td width="220"><a href="clamp/uebersicht.png">Clamp</a></td></tr>
<tr><td width="220"><a href="clay%20deposit/uebersicht.png">Clay Deposit</a></td><td width="220"><a href="clay%20jar/uebersicht.png">Clay Jar</a></td><td width="220"><a href="clock%20tower/uebersicht.png">Clock Tower</a></td><td width="220"><a href="clockwork%20spring/uebersicht.png">Clockwork Spring</a></td></tr>
<tr><td width="220"><a href="cloth%20roll/uebersicht.png">Cloth Roll</a></td><td width="220"><a href="clover%20patch/uebersicht.png">Clover Patch</a></td><td width="220"><a href="clownfish/uebersicht.png">Clownfish</a></td><td width="220"><a href="cobra/uebersicht.png">Cobra</a></td></tr>
<tr><td width="220"><a href="cockatoo/uebersicht.png">Cockatoo</a></td><td width="220"><a href="cogwheel/uebersicht.png">Cogwheel</a></td><td width="220"><a href="coin%20pouch/uebersicht.png">Coin Pouch</a></td><td width="220"><a href="coin%20sparkle/uebersicht.png">Coin Sparkle</a></td></tr>
<tr><td width="220"><a href="compass%20dial/uebersicht.png">Compass Dial</a></td><td width="220"><a href="condor/uebersicht.png">Condor</a></td><td width="220"><a href="control%20panel/uebersicht.png">Control Panel</a></td><td width="220"><a href="cooking%20hearth/uebersicht.png">Cooking Hearth</a></td></tr>
<tr><td width="220"><a href="copper%20plate%20stack/uebersicht.png">Copper Plate Stack</a></td><td width="220"><a href="coral%20mound/uebersicht.png">Coral Mound</a></td><td width="220"><a href="corn%20plant/uebersicht.png">Corn Plant</a></td><td width="220"><a href="corner%20shelf/uebersicht.png">Corner Shelf</a></td></tr>
<tr><td width="220"><a href="corner%20sofa/uebersicht.png">Corner Sofa</a></td><td width="220"><a href="cotton%20shirt/uebersicht.png">Cotton Shirt</a></td><td width="220"><a href="cotton%20thread%20spool/uebersicht.png">Cotton Thread Spool</a></td><td width="220"><a href="cougar/uebersicht.png">Cougar</a></td></tr>
<tr><td width="220"><a href="covered%20wagon/uebersicht.png">Covered Wagon</a></td><td width="220"><a href="crab/uebersicht.png">Crab</a></td><td width="220"><a href="crafting%20knife/uebersicht.png">Crafting Knife</a></td><td width="220"><a href="crank%20handle/uebersicht.png">Crank Handle</a></td></tr>
<tr><td width="220"><a href="cream%20jug/uebersicht.png">Cream Jug</a></td><td width="220"><a href="cricket/uebersicht.png">Cricket</a></td><td width="220"><a href="crocodile/uebersicht.png">Crocodile</a></td><td width="220"><a href="crossed%20swords%20decor/uebersicht.png">Crossed Swords Decor</a></td></tr>
<tr><td width="220"><a href="crow/uebersicht.png">Crow</a></td><td width="220"><a href="crystal%20chestplate/uebersicht.png">Crystal Chestplate</a></td><td width="220"><a href="crystal%20crown/uebersicht.png">Crystal Crown</a></td><td width="220"><a href="crystal%20formation/uebersicht.png">Crystal Formation</a></td></tr>
<tr><td width="220"><a href="crystal%20golem/uebersicht.png">Crystal Golem</a></td><td width="220"><a href="crystal%20idol/uebersicht.png">Crystal Idol</a></td><td width="220"><a href="crystal%20pickaxe/uebersicht.png">Crystal Pickaxe</a></td><td width="220"><a href="crystal%20shield/uebersicht.png">Crystal Shield</a></td></tr>
<tr><td width="220"><a href="crystal%20sword/uebersicht.png">Crystal Sword</a></td><td width="220"><a href="curtain/uebersicht.png">Curtain</a></td><td width="220"><a href="curved%20sword/uebersicht.png">Curved Sword</a></td><td width="220"><a href="cuttlefish/uebersicht.png">Cuttlefish</a></td></tr>
</table>
</details>

<details>
<summary><b>D</b> &nbsp;·&nbsp; 39 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="dagger/uebersicht.png">Dagger</a></td><td width="220"><a href="damselfly/uebersicht.png">Damselfly</a></td><td width="220"><a href="danger%20sign/uebersicht.png">Danger Sign</a></td><td width="220"><a href="dark%20aura/uebersicht.png">Dark Aura</a></td></tr>
<tr><td width="220"><a href="dark%20elf/uebersicht.png">Dark Elf</a></td><td width="220"><a href="dark%20knight/uebersicht.png">Dark Knight</a></td><td width="220"><a href="dark%20rune/uebersicht.png">Dark Rune</a></td><td width="220"><a href="dead%20tree/uebersicht.png">Dead Tree</a></td></tr>
<tr><td width="220"><a href="decorative%20tile/uebersicht.png">Decorative Tile</a></td><td width="220"><a href="deep%20water/uebersicht.png">Deep Water</a></td><td width="220"><a href="delivery%20van/uebersicht.png">Delivery Van</a></td><td width="220"><a href="desert%20rock/uebersicht.png">Desert Rock</a></td></tr>
<tr><td width="220"><a href="desert%20tent/uebersicht.png">Desert Tent</a></td><td width="220"><a href="desk%20lamp/uebersicht.png">Desk Lamp</a></td><td width="220"><a href="diamond%20necklace/uebersicht.png">Diamond Necklace</a></td><td width="220"><a href="diamond%20pickaxe/uebersicht.png">Diamond Pickaxe</a></td></tr>
<tr><td width="220"><a href="diary/uebersicht.png">Diary</a></td><td width="220"><a href="dish%20cabinet/uebersicht.png">Dish Cabinet</a></td><td width="220"><a href="display%20shelf/uebersicht.png">Display Shelf</a></td><td width="220"><a href="dolphin/uebersicht.png">Dolphin</a></td></tr>
<tr><td width="220"><a href="donkey/uebersicht.png">Donkey</a></td><td width="220"><a href="door%20knocker/uebersicht.png">Door Knocker</a></td><td width="220"><a href="double%20bed/uebersicht.png">Double Bed</a></td><td width="220"><a href="dove/uebersicht.png">Dove</a></td></tr>
<tr><td width="220"><a href="dragon%20pearl/uebersicht.png">Dragon Pearl</a></td><td width="220"><a href="dragon%20scale%20armor/uebersicht.png">Dragon Scale Armor</a></td><td width="220"><a href="dragon%20shield/uebersicht.png">Dragon Shield</a></td><td width="220"><a href="dragonfly/uebersicht.png">Dragonfly</a></td></tr>
<tr><td width="220"><a href="drawing%20table/uebersicht.png">Drawing Table</a></td><td width="220"><a href="drawstring%20bag/uebersicht.png">Drawstring Bag</a></td><td width="220"><a href="dream%20catcher/uebersicht.png">Dream Catcher</a></td><td width="220"><a href="dress/uebersicht.png">Dress</a></td></tr>
<tr><td width="220"><a href="dressing%20table/uebersicht.png">Dressing Table</a></td><td width="220"><a href="dumpling/uebersicht.png">Dumpling</a></td><td width="220"><a href="dungeon%20marker/uebersicht.png">Dungeon Marker</a></td><td width="220"><a href="dust%20cloud/uebersicht.png">Dust Cloud</a></td></tr>
<tr><td width="220"><a href="dwarf%20miner/uebersicht.png">Dwarf Miner</a></td><td width="220"><a href="dwarf%20smith/uebersicht.png">Dwarf Smith</a></td><td width="220"><a href="dye%20bottle/uebersicht.png">Dye Bottle</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>E</b> &nbsp;·&nbsp; 17 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="eagle/uebersicht.png">Eagle</a></td><td width="220"><a href="earth%20rune/uebersicht.png">Earth Rune</a></td><td width="220"><a href="earth%20spirit/uebersicht.png">Earth Spirit</a></td><td width="220"><a href="eel/uebersicht.png">Eel</a></td></tr>
<tr><td width="220"><a href="eggplant/uebersicht.png">Eggplant</a></td><td width="220"><a href="electric%20arc/uebersicht.png">Electric Arc</a></td><td width="220"><a href="electric%20lamp/uebersicht.png">Electric Lamp</a></td><td width="220"><a href="electric%20switch/uebersicht.png">Electric Switch</a></td></tr>
<tr><td width="220"><a href="elk/uebersicht.png">Elk</a></td><td width="220"><a href="emerald%20necklace/uebersicht.png">Emerald Necklace</a></td><td width="220"><a href="emu/uebersicht.png">Emu</a></td><td width="220"><a href="enchanted%20feather/uebersicht.png">Enchanted Feather</a></td></tr>
<tr><td width="220"><a href="enchanted%20locket/uebersicht.png">Enchanted Locket</a></td><td width="220"><a href="enchanted%20quill/uebersicht.png">Enchanted Quill</a></td><td width="220"><a href="enchanting%20table/uebersicht.png">Enchanting Table</a></td><td width="220"><a href="energy%20blade/uebersicht.png">Energy Blade</a></td></tr>
<tr><td width="220"><a href="explosion%20cloud/uebersicht.png">Explosion Cloud</a></td><td width="220"></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>F</b> &nbsp;·&nbsp; 57 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="face%20visor/uebersicht.png">Face Visor</a></td><td width="220"><a href="falcon/uebersicht.png">Falcon</a></td><td width="220"><a href="fallen%20leaves/uebersicht.png">Fallen Leaves</a></td><td width="220"><a href="fallen%20log/uebersicht.png">Fallen Log</a></td></tr>
<tr><td width="220"><a href="falling%20leaves/uebersicht.png">Falling Leaves</a></td><td width="220"><a href="falling%20snow/uebersicht.png">Falling Snow</a></td><td width="220"><a href="ferret/uebersicht.png">Ferret</a></td><td width="220"><a href="festival%20lantern/uebersicht.png">Festival Lantern</a></td></tr>
<tr><td width="220"><a href="field%20guide/uebersicht.png">Field Guide</a></td><td width="220"><a href="fig/uebersicht.png">Fig</a></td><td width="220"><a href="fire%20bomb/uebersicht.png">Fire Bomb</a></td><td width="220"><a href="fire%20dragon/uebersicht.png">Fire Dragon</a></td></tr>
<tr><td width="220"><a href="fire%20resistance%20potion/uebersicht.png">Fire Resistance Potion</a></td><td width="220"><a href="fire%20rune/uebersicht.png">Fire Rune</a></td><td width="220"><a href="fire%20spirit/uebersicht.png">Fire Spirit</a></td><td width="220"><a href="fire%20truck/uebersicht.png">Fire Truck</a></td></tr>
<tr><td width="220"><a href="firefly/uebersicht.png">Firefly</a></td><td width="220"><a href="fireplace/uebersicht.png">Fireplace</a></td><td width="220"><a href="fish%20stew/uebersicht.png">Fish Stew</a></td><td width="220"><a href="fisherman%27s%20hut/uebersicht.png">Fisherman's Hut</a></td></tr>
<tr><td width="220"><a href="fishing%20basket/uebersicht.png">Fishing Basket</a></td><td width="220"><a href="fishing%20boat/uebersicht.png">Fishing Boat</a></td><td width="220"><a href="fishing%20spear/uebersicht.png">Fishing Spear</a></td><td width="220"><a href="flag%20pole/uebersicht.png">Flag Pole</a></td></tr>
<tr><td width="220"><a href="flame%20armor/uebersicht.png">Flame Armor</a></td><td width="220"><a href="flaming%20sword/uebersicht.png">Flaming Sword</a></td><td width="220"><a href="flamingo/uebersicht.png">Flamingo</a></td><td width="220"><a href="flea/uebersicht.png">Flea</a></td></tr>
<tr><td width="220"><a href="floating%20hearts/uebersicht.png">Floating Hearts</a></td><td width="220"><a href="floating%20shelf/uebersicht.png">Floating Shelf</a></td><td width="220"><a href="floating%20stars/uebersicht.png">Floating Stars</a></td><td width="220"><a href="floor%20rug/uebersicht.png">Floor Rug</a></td></tr>
<tr><td width="220"><a href="flour%20sack/uebersicht.png">Flour Sack</a></td><td width="220"><a href="flower%20patch/uebersicht.png">Flower Patch</a></td><td width="220"><a href="flower%20wreath/uebersicht.png">Flower Wreath</a></td><td width="220"><a href="folded%20blanket/uebersicht.png">Folded Blanket</a></td></tr>
<tr><td width="220"><a href="folded%20note/uebersicht.png">Folded Note</a></td><td width="220"><a href="folding%20chair/uebersicht.png">Folding Chair</a></td><td width="220"><a href="folding%20screen/uebersicht.png">Folding Screen</a></td><td width="220"><a href="folding%20table/uebersicht.png">Folding Table</a></td></tr>
<tr><td width="220"><a href="force%20field/uebersicht.png">Force Field</a></td><td width="220"><a href="forest%20elf/uebersicht.png">Forest Elf</a></td><td width="220"><a href="forest%20spirit/uebersicht.png">Forest Spirit</a></td><td width="220"><a href="forge%20blower/uebersicht.png">Forge Blower</a></td></tr>
<tr><td width="220"><a href="formal%20dress/uebersicht.png">Formal Dress</a></td><td width="220"><a href="four%20poster%20bed/uebersicht.png">Four Poster Bed</a></td><td width="220"><a href="fried%20egg/uebersicht.png">Fried Egg</a></td><td width="220"><a href="frilled%20lizard/uebersicht.png">Frilled Lizard</a></td></tr>
<tr><td width="220"><a href="frost%20bomb/uebersicht.png">Frost Bomb</a></td><td width="220"><a href="frost%20burst/uebersicht.png">Frost Burst</a></td><td width="220"><a href="frost%20sword/uebersicht.png">Frost Sword</a></td><td width="220"><a href="frozen%20pond/uebersicht.png">Frozen Pond</a></td></tr>
<tr><td width="220"><a href="funnel/uebersicht.png">Funnel</a></td><td width="220"><a href="fur%20coat/uebersicht.png">Fur Coat</a></td><td width="220"><a href="fur%20hood/uebersicht.png">Fur Hood</a></td><td width="220"><a href="furniture%20shop/uebersicht.png">Furniture Shop</a></td></tr>
<tr><td width="220"><a href="fuse%20box/uebersicht.png">Fuse Box</a></td><td width="220"></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>G</b> &nbsp;·&nbsp; 56 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="garden%20chair/uebersicht.png">Garden Chair</a></td><td width="220"><a href="garden%20fork/uebersicht.png">Garden Fork</a></td><td width="220"><a href="garden%20gnome/uebersicht.png">Garden Gnome</a></td><td width="220"><a href="garden%20pavilion/uebersicht.png">Garden Pavilion</a></td></tr>
<tr><td width="220"><a href="garden%20swing/uebersicht.png">Garden Swing</a></td><td width="220"><a href="gas%20hood/uebersicht.png">Gas Hood</a></td><td width="220"><a href="gear%20assembly/uebersicht.png">Gear Assembly</a></td><td width="220"><a href="gecko/uebersicht.png">Gecko</a></td></tr>
<tr><td width="220"><a href="general%20store/uebersicht.png">General Store</a></td><td width="220"><a href="generator%20coil/uebersicht.png">Generator Coil</a></td><td width="220"><a href="geyser%20pool/uebersicht.png">Geyser Pool</a></td><td width="220"><a href="ghost%20pirate/uebersicht.png">Ghost Pirate</a></td></tr>
<tr><td width="220"><a href="giant%20mushroom/uebersicht.png">Giant Mushroom</a></td><td width="220"><a href="gila%20monster/uebersicht.png">Gila Monster</a></td><td width="220"><a href="glaive/uebersicht.png">Glaive</a></td><td width="220"><a href="glass%20bottle/uebersicht.png">Glass Bottle</a></td></tr>
<tr><td width="220"><a href="glass%20pane%20stack/uebersicht.png">Glass Pane Stack</a></td><td width="220"><a href="glass%20shard%20pile/uebersicht.png">Glass Shard Pile</a></td><td width="220"><a href="glider/uebersicht.png">Glider</a></td><td width="220"><a href="glue%20pot/uebersicht.png">Glue Pot</a></td></tr>
<tr><td width="220"><a href="gnat/uebersicht.png">Gnat</a></td><td width="220"><a href="goblin%20archer/uebersicht.png">Goblin Archer</a></td><td width="220"><a href="goblin%20merchant/uebersicht.png">Goblin Merchant</a></td><td width="220"><a href="gold%20banner/uebersicht.png">Gold Banner</a></td></tr>
<tr><td width="220"><a href="gold%20bracelet/uebersicht.png">Gold Bracelet</a></td><td width="220"><a href="gold%20chestplate/uebersicht.png">Gold Chestplate</a></td><td width="220"><a href="gold%20coin%20stack/uebersicht.png">Gold Coin Stack</a></td><td width="220"><a href="gold%20pickaxe/uebersicht.png">Gold Pickaxe</a></td></tr>
<tr><td width="220"><a href="gold%20shovel/uebersicht.png">Gold Shovel</a></td><td width="220"><a href="gold%20sparkle/uebersicht.png">Gold Sparkle</a></td><td width="220"><a href="golden%20bust/uebersicht.png">Golden Bust</a></td><td width="220"><a href="golden%20crown/uebersicht.png">Golden Crown</a></td></tr>
<tr><td width="220"><a href="golden%20goblet/uebersicht.png">Golden Goblet</a></td><td width="220"><a href="golden%20idol/uebersicht.png">Golden Idol</a></td><td width="220"><a href="golden%20mask/uebersicht.png">Golden Mask</a></td><td width="220"><a href="golden%20music%20box/uebersicht.png">Golden Music Box</a></td></tr>
<tr><td width="220"><a href="golden%20sword/uebersicht.png">Golden Sword</a></td><td width="220"><a href="goldfinch/uebersicht.png">Goldfinch</a></td><td width="220"><a href="goldfish/uebersicht.png">Goldfish</a></td><td width="220"><a href="gondola%20lift/uebersicht.png">Gondola Lift</a></td></tr>
<tr><td width="220"><a href="grandfather%20clock/uebersicht.png">Grandfather Clock</a></td><td width="220"><a href="grass/uebersicht.png">Grass</a></td><td width="220"><a href="grass_1/uebersicht.png">Grass 1</a></td><td width="220"><a href="grasshopper/uebersicht.png">Grasshopper</a></td></tr>
<tr><td width="220"><a href="grave%20marker/uebersicht.png">Grave Marker</a></td><td width="220"><a href="gravel%20patch/uebersicht.png">Gravel Patch</a></td><td width="220"><a href="greater%20healing%20elixir/uebersicht.png">Greater Healing Elixir</a></td><td width="220"><a href="greatsword/uebersicht.png">Greatsword</a></td></tr>
<tr><td width="220"><a href="green%20banner/uebersicht.png">Green Banner</a></td><td width="220"><a href="green%20bottle/uebersicht.png">Green Bottle</a></td><td width="220"><a href="green%20dragon/uebersicht.png">Green Dragon</a></td><td width="220"><a href="green%20dye%20pouch/uebersicht.png">Green Dye Pouch</a></td></tr>
<tr><td width="220"><a href="green%20flame%20effect/uebersicht.png">Green Flame Effect</a></td><td width="220"><a href="grilled%20fish/uebersicht.png">Grilled Fish</a></td><td width="220"><a href="guard%20tower/uebersicht.png">Guard Tower</a></td><td width="220"><a href="guild%20flag/uebersicht.png">Guild Flag</a></td></tr>
</table>
</details>

<details>
<summary><b>H</b> &nbsp;·&nbsp; 39 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="halberd/uebersicht.png">Halberd</a></td><td width="220"><a href="halfling%20traveler/uebersicht.png">Halfling Traveler</a></td><td width="220"><a href="hammerhead%20shark/uebersicht.png">Hammerhead Shark</a></td><td width="220"><a href="hamster/uebersicht.png">Hamster</a></td></tr>
<tr><td width="220"><a href="hand%20cannon/uebersicht.png">Hand Cannon</a></td><td width="220"><a href="hand%20cart/uebersicht.png">Hand Cart</a></td><td width="220"><a href="hand%20drill/uebersicht.png">Hand Drill</a></td><td width="220"><a href="hand%20pump/uebersicht.png">Hand Pump</a></td></tr>
<tr><td width="220"><a href="hand%20trowel/uebersicht.png">Hand Trowel</a></td><td width="220"><a href="handsaw/uebersicht.png">Handsaw</a></td><td width="220"><a href="hang%20glider/uebersicht.png">Hang Glider</a></td><td width="220"><a href="hanging%20lantern/uebersicht.png">Hanging Lantern</a></td></tr>
<tr><td width="220"><a href="hatchet/uebersicht.png">Hatchet</a></td><td width="220"><a href="haunted%20armor/uebersicht.png">Haunted Armor</a></td><td width="220"><a href="hawk/uebersicht.png">Hawk</a></td><td width="220"><a href="headband/uebersicht.png">Headband</a></td></tr>
<tr><td width="220"><a href="healing%20elixir/uebersicht.png">Healing Elixir</a></td><td width="220"><a href="healing%20rune/uebersicht.png">Healing Rune</a></td><td width="220"><a href="healing%20sparkle/uebersicht.png">Healing Sparkle</a></td><td width="220"><a href="hedgehog/uebersicht.png">Hedgehog</a></td></tr>
<tr><td width="220"><a href="hemp%20fiber%20bundle/uebersicht.png">Hemp Fiber Bundle</a></td><td width="220"><a href="herbalist%20hut/uebersicht.png">Herbalist Hut</a></td><td width="220"><a href="hermit%20crab/uebersicht.png">Hermit Crab</a></td><td width="220"><a href="heron/uebersicht.png">Heron</a></td></tr>
<tr><td width="220"><a href="hibiscus/uebersicht.png">Hibiscus</a></td><td width="220"><a href="high%20chair/uebersicht.png">High Chair</a></td><td width="220"><a href="holy%20glow/uebersicht.png">Holy Glow</a></td><td width="220"><a href="honeycomb/uebersicht.png">Honeycomb</a></td></tr>
<tr><td width="220"><a href="hooded%20cape/uebersicht.png">Hooded Cape</a></td><td width="220"><a href="hooded%20robe/uebersicht.png">Hooded Robe</a></td><td width="220"><a href="horned%20helmet/uebersicht.png">Horned Helmet</a></td><td width="220"><a href="horned%20lizard/uebersicht.png">Horned Lizard</a></td></tr>
<tr><td width="220"><a href="hornet/uebersicht.png">Hornet</a></td><td width="220"><a href="horse%20cart/uebersicht.png">Horse Cart</a></td><td width="220"><a href="hot%20air%20balloon%20basket/uebersicht.png">Hot Air Balloon Basket</a></td><td width="220"><a href="hot%20spring/uebersicht.png">Hot Spring</a></td></tr>
<tr><td width="220"><a href="hummingbird/uebersicht.png">Hummingbird</a></td><td width="220"><a href="hunter%27s%20cabin/uebersicht.png">Hunter's Cabin</a></td><td width="220"><a href="hyena/uebersicht.png">Hyena</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>I</b> &nbsp;·&nbsp; 24 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="ice%20armor/uebersicht.png">Ice Armor</a></td><td width="220"><a href="ice%20crystals%20effect/uebersicht.png">Ice Crystals Effect</a></td><td width="220"><a href="ice%20dragon/uebersicht.png">Ice Dragon</a></td><td width="220"><a href="ice%20floe/uebersicht.png">Ice Floe</a></td></tr>
<tr><td width="220"><a href="ice%20resistance%20potion/uebersicht.png">Ice Resistance Potion</a></td><td width="220"><a href="ice%20rune/uebersicht.png">Ice Rune</a></td><td width="220"><a href="ice%20spirit/uebersicht.png">Ice Spirit</a></td><td width="220"><a href="iguana/uebersicht.png">Iguana</a></td></tr>
<tr><td width="220"><a href="impact%20burst/uebersicht.png">Impact Burst</a></td><td width="220"><a href="inn%20sign/uebersicht.png">Inn Sign</a></td><td width="220"><a href="invisibility%20potion/uebersicht.png">Invisibility Potion</a></td><td width="220"><a href="iris%20flower/uebersicht.png">Iris Flower</a></td></tr>
<tr><td width="220"><a href="iron%20axe/uebersicht.png">Iron Axe</a></td><td width="220"><a href="iron%20chest/uebersicht.png">Iron Chest</a></td><td width="220"><a href="iron%20chestplate/uebersicht.png">Iron Chestplate</a></td><td width="220"><a href="iron%20gear/uebersicht.png">Iron Gear</a></td></tr>
<tr><td width="220"><a href="iron%20golem/uebersicht.png">Iron Golem</a></td><td width="220"><a href="iron%20handle/uebersicht.png">Iron Handle</a></td><td width="220"><a href="iron%20hoe/uebersicht.png">Iron Hoe</a></td><td width="220"><a href="iron%20pickaxe/uebersicht.png">Iron Pickaxe</a></td></tr>
<tr><td width="220"><a href="iron%20plate%20stack/uebersicht.png">Iron Plate Stack</a></td><td width="220"><a href="iron%20shield/uebersicht.png">Iron Shield</a></td><td width="220"><a href="iron%20shovel/uebersicht.png">Iron Shovel</a></td><td width="220"><a href="iron%20strongbox/uebersicht.png">Iron Strongbox</a></td></tr>
</table>
</details>

<details>
<summary><b>J</b> &nbsp;·&nbsp; 10 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="jade%20idol/uebersicht.png">Jade Idol</a></td><td width="220"><a href="jam%20jar/uebersicht.png">Jam Jar</a></td><td width="220"><a href="javelin/uebersicht.png">Javelin</a></td><td width="220"><a href="jeweled%20brooch/uebersicht.png">Jeweled Brooch</a></td></tr>
<tr><td width="220"><a href="jeweled%20crown/uebersicht.png">Jeweled Crown</a></td><td width="220"><a href="jeweled%20dagger/uebersicht.png">Jeweled Dagger</a></td><td width="220"><a href="jeweled%20hourglass/uebersicht.png">Jeweled Hourglass</a></td><td width="220"><a href="jewelry%20box/uebersicht.png">Jewelry Box</a></td></tr>
<tr><td width="220"><a href="jewelry%20shop/uebersicht.png">Jewelry Shop</a></td><td width="220"><a href="journal/uebersicht.png">Journal</a></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>K</b> &nbsp;·&nbsp; 14 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="kangaroo/uebersicht.png">Kangaroo</a></td><td width="220"><a href="king%20snake/uebersicht.png">King Snake</a></td><td width="220"><a href="kingfisher/uebersicht.png">Kingfisher</a></td><td width="220"><a href="kitchen%20counter/uebersicht.png">Kitchen Counter</a></td></tr>
<tr><td width="220"><a href="kitchen%20cupboard/uebersicht.png">Kitchen Cupboard</a></td><td width="220"><a href="kitchen%20island/uebersicht.png">Kitchen Island</a></td><td width="220"><a href="kite%20shield/uebersicht.png">Kite Shield</a></td><td width="220"><a href="kiwi/uebersicht.png">Kiwi</a></td></tr>
<tr><td width="220"><a href="knight%20helmet/uebersicht.png">Knight Helmet</a></td><td width="220"><a href="koala/uebersicht.png">Koala</a></td><td width="220"><a href="koi%20fish/uebersicht.png">Koi Fish</a></td><td width="220"><a href="komodo%20dragon/uebersicht.png">Komodo Dragon</a></td></tr>
<tr><td width="220"><a href="krill/uebersicht.png">Krill</a></td><td width="220"><a href="kunai/uebersicht.png">Kunai</a></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>L</b> &nbsp;·&nbsp; 44 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="ladybug/uebersicht.png">Ladybug</a></td><td width="220"><a href="large%20fire%20effect/uebersicht.png">Large Fire Effect</a></td><td width="220"><a href="large%20keg/uebersicht.png">Large Keg</a></td><td width="220"><a href="large%20sack/uebersicht.png">Large Sack</a></td></tr>
<tr><td width="220"><a href="large%20sofa/uebersicht.png">Large Sofa</a></td><td width="220"><a href="laser%20pistol/uebersicht.png">Laser Pistol</a></td><td width="220"><a href="lava%20pool/uebersicht.png">Lava Pool</a></td><td width="220"><a href="lava%20splash/uebersicht.png">Lava Splash</a></td></tr>
<tr><td width="220"><a href="leaf%20insect/uebersicht.png">Leaf Insect</a></td><td width="220"><a href="leaf%20wreath/uebersicht.png">Leaf Wreath</a></td><td width="220"><a href="leather%20belt%20pouch/uebersicht.png">Leather Belt Pouch</a></td><td width="220"><a href="leather%20chestplate/uebersicht.png">Leather Chestplate</a></td></tr>
<tr><td width="220"><a href="leather%20helmet/uebersicht.png">Leather Helmet</a></td><td width="220"><a href="leather%20jacket/uebersicht.png">Leather Jacket</a></td><td width="220"><a href="leather%20pouch/uebersicht.png">Leather Pouch</a></td><td width="220"><a href="leather%20sandals/uebersicht.png">Leather Sandals</a></td></tr>
<tr><td width="220"><a href="leather%20strip%20bundle/uebersicht.png">Leather Strip Bundle</a></td><td width="220"><a href="leather%20trousers/uebersicht.png">Leather Trousers</a></td><td width="220"><a href="leopard/uebersicht.png">Leopard</a></td><td width="220"><a href="letter%20box/uebersicht.png">Letter Box</a></td></tr>
<tr><td width="220"><a href="level%20tool/uebersicht.png">Level Tool</a></td><td width="220"><a href="level%20up%20effect/uebersicht.png">Level Up Effect</a></td><td width="220"><a href="lever%20switch/uebersicht.png">Lever Switch</a></td><td width="220"><a href="levitation%20potion/uebersicht.png">Levitation Potion</a></td></tr>
<tr><td width="220"><a href="lichen%20patch/uebersicht.png">Lichen Patch</a></td><td width="220"><a href="light%20rune/uebersicht.png">Light Rune</a></td><td width="220"><a href="lightning%20spark/uebersicht.png">Lightning Spark</a></td><td width="220"><a href="lime/uebersicht.png">Lime</a></td></tr>
<tr><td width="220"><a href="linen%20cloth%20roll/uebersicht.png">Linen Cloth Roll</a></td><td width="220"><a href="linen%20shirt/uebersicht.png">Linen Shirt</a></td><td width="220"><a href="lion/uebersicht.png">Lion</a></td><td width="220"><a href="living%20scarecrow/uebersicht.png">Living Scarecrow</a></td></tr>
<tr><td width="220"><a href="llama/uebersicht.png">Llama</a></td><td width="220"><a href="lobster/uebersicht.png">Lobster</a></td><td width="220"><a href="locked%20box/uebersicht.png">Locked Box</a></td><td width="220"><a href="logging%20axe/uebersicht.png">Logging Axe</a></td></tr>
<tr><td width="220"><a href="long%20sword/uebersicht.png">Long Sword</a></td><td width="220"><a href="long%20tunic/uebersicht.png">Long Tunic</a></td><td width="220"><a href="longship/uebersicht.png">Longship</a></td><td width="220"><a href="lotus%20flower/uebersicht.png">Lotus Flower</a></td></tr>
<tr><td width="220"><a href="luck%20potion/uebersicht.png">Luck Potion</a></td><td width="220"><a href="lumber%20mill/uebersicht.png">Lumber Mill</a></td><td width="220"><a href="lunch%20box/uebersicht.png">Lunch Box</a></td><td width="220"><a href="lynx/uebersicht.png">Lynx</a></td></tr>
</table>
</details>

<details>
<summary><b>M</b> &nbsp;·&nbsp; 62 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="macaw/uebersicht.png">Macaw</a></td><td width="220"><a href="mace/uebersicht.png">Mace</a></td><td width="220"><a href="magic%20aura/uebersicht.png">Magic Aura</a></td><td width="220"><a href="magic%20dust%20pouch/uebersicht.png">Magic Dust Pouch</a></td></tr>
<tr><td width="220"><a href="magic%20ink%20bottle/uebersicht.png">Magic Ink Bottle</a></td><td width="220"><a href="magic%20medallion/uebersicht.png">Magic Medallion</a></td><td width="220"><a href="magic%20sparkle/uebersicht.png">Magic Sparkle</a></td><td width="220"><a href="magma%20vent/uebersicht.png">Magma Vent</a></td></tr>
<tr><td width="220"><a href="magpie/uebersicht.png">Magpie</a></td><td width="220"><a href="mailbox/uebersicht.png">Mailbox</a></td><td width="220"><a href="mallet/uebersicht.png">Mallet</a></td><td width="220"><a href="mana%20flask/uebersicht.png">Mana Flask</a></td></tr>
<tr><td width="220"><a href="mana%20rune/uebersicht.png">Mana Rune</a></td><td width="220"><a href="manatee/uebersicht.png">Manatee</a></td><td width="220"><a href="mango/uebersicht.png">Mango</a></td><td width="220"><a href="manta%20ray/uebersicht.png">Manta Ray</a></td></tr>
<tr><td width="220"><a href="mantis/uebersicht.png">Mantis</a></td><td width="220"><a href="map%20board/uebersicht.png">Map Board</a></td><td width="220"><a href="map%20table/uebersicht.png">Map Table</a></td><td width="220"><a href="marble%20bust/uebersicht.png">Marble Bust</a></td></tr>
<tr><td width="220"><a href="marigold/uebersicht.png">Marigold</a></td><td width="220"><a href="measuring%20tape/uebersicht.png">Measuring Tape</a></td><td width="220"><a href="meat%20pie/uebersicht.png">Meat Pie</a></td><td width="220"><a href="mechanical%20arm/uebersicht.png">Mechanical Arm</a></td></tr>
<tr><td width="220"><a href="meerkat/uebersicht.png">Meerkat</a></td><td width="220"><a href="melon%20slice/uebersicht.png">Melon Slice</a></td><td width="220"><a href="merchant%20ship/uebersicht.png">Merchant Ship</a></td><td width="220"><a href="message%20bottle/uebersicht.png">Message Bottle</a></td></tr>
<tr><td width="220"><a href="messenger%20bag/uebersicht.png">Messenger Bag</a></td><td width="220"><a href="metal%20canister/uebersicht.png">Metal Canister</a></td><td width="220"><a href="metal%20file/uebersicht.png">Metal File</a></td><td width="220"><a href="metal%20rivet%20bundle/uebersicht.png">Metal Rivet Bundle</a></td></tr>
<tr><td width="220"><a href="metal%20spring/uebersicht.png">Metal Spring</a></td><td width="220"><a href="mile%20marker/uebersicht.png">Mile Marker</a></td><td width="220"><a href="milk%20bottle/uebersicht.png">Milk Bottle</a></td><td width="220"><a href="mimic%20chest/uebersicht.png">Mimic Chest</a></td></tr>
<tr><td width="220"><a href="mine%20cart/uebersicht.png">Mine Cart</a></td><td width="220"><a href="mole/uebersicht.png">Mole</a></td><td width="220"><a href="monastery/uebersicht.png">Monastery</a></td><td width="220"><a href="monitor%20lizard/uebersicht.png">Monitor Lizard</a></td></tr>
<tr><td width="220"><a href="monk%20robe/uebersicht.png">Monk Robe</a></td><td width="220"><a href="moon%20medallion/uebersicht.png">Moon Medallion</a></td><td width="220"><a href="moose/uebersicht.png">Moose</a></td><td width="220"><a href="moray%20eel/uebersicht.png">Moray Eel</a></td></tr>
<tr><td width="220"><a href="morning%20star/uebersicht.png">Morning Star</a></td><td width="220"><a href="mosaic%20tile/uebersicht.png">Mosaic Tile</a></td><td width="220"><a href="mosquito/uebersicht.png">Mosquito</a></td><td width="220"><a href="moss%20golem/uebersicht.png">Moss Golem</a></td></tr>
<tr><td width="220"><a href="moss%20patch/uebersicht.png">Moss Patch</a></td><td width="220"><a href="mossy%20boulder/uebersicht.png">Mossy Boulder</a></td><td width="220"><a href="moth/uebersicht.png">Moth</a></td><td width="220"><a href="motor%20scooter/uebersicht.png">Motor Scooter</a></td></tr>
<tr><td width="220"><a href="mountain%20cabin/uebersicht.png">Mountain Cabin</a></td><td width="220"><a href="mounted%20butterfly/uebersicht.png">Mounted Butterfly</a></td><td width="220"><a href="mounted%20fish/uebersicht.png">Mounted Fish</a></td><td width="220"><a href="mouse/uebersicht.png">Mouse</a></td></tr>
<tr><td width="220"><a href="mud%20patch/uebersicht.png">Mud Patch</a></td><td width="220"><a href="mule/uebersicht.png">Mule</a></td><td width="220"><a href="mushroom%20ring/uebersicht.png">Mushroom Ring</a></td><td width="220"><a href="music%20box/uebersicht.png">Music Box</a></td></tr>
<tr><td width="220"><a href="musket/uebersicht.png">Musket</a></td><td width="220"><a href="mussel/uebersicht.png">Mussel</a></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>N</b> &nbsp;·&nbsp; 11 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="nail%20bundle/uebersicht.png">Nail Bundle</a></td><td width="220"><a href="narwhal/uebersicht.png">Narwhal</a></td><td width="220"><a href="nature/uebersicht.png">Nature</a></td><td width="220"><a href="nautilus/uebersicht.png">Nautilus</a></td></tr>
<tr><td width="220"><a href="neck%20scarf/uebersicht.png">Neck Scarf</a></td><td width="220"><a href="net%20needle/uebersicht.png">Net Needle</a></td><td width="220"><a href="newt/uebersicht.png">Newt</a></td><td width="220"><a href="night%20vision%20potion/uebersicht.png">Night Vision Potion</a></td></tr>
<tr><td width="220"><a href="nightingale/uebersicht.png">Nightingale</a></td><td width="220"><a href="nomad%20tent/uebersicht.png">Nomad Tent</a></td><td width="220"><a href="noodle%20bowl/uebersicht.png">Noodle Bowl</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>O</b> &nbsp;·&nbsp; 16 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="oatmeal%20bowl/uebersicht.png">Oatmeal Bowl</a></td><td width="220"><a href="obsidian%20sword/uebersicht.png">Obsidian Sword</a></td><td width="220"><a href="ocean%20trench/uebersicht.png">Ocean Trench</a></td><td width="220"><a href="octopus/uebersicht.png">Octopus</a></td></tr>
<tr><td width="220"><a href="oil%20lamp/uebersicht.png">Oil Lamp</a></td><td width="220"><a href="omelette/uebersicht.png">Omelette</a></td><td width="220"><a href="open%20letter/uebersicht.png">Open Letter</a></td><td width="220"><a href="orc%20shaman/uebersicht.png">Orc Shaman</a></td></tr>
<tr><td width="220"><a href="orca/uebersicht.png">Orca</a></td><td width="220"><a href="ornate%20chalice/uebersicht.png">Ornate Chalice</a></td><td width="220"><a href="ornate%20mirror/uebersicht.png">Ornate Mirror</a></td><td width="220"><a href="ornate%20shield/uebersicht.png">Ornate Shield</a></td></tr>
<tr><td width="220"><a href="ostrich/uebersicht.png">Ostrich</a></td><td width="220"><a href="otter/uebersicht.png">Otter</a></td><td width="220"><a href="owl/uebersicht.png">Owl</a></td><td width="220"><a href="ox%20cart/uebersicht.png">Ox Cart</a></td></tr>
</table>
</details>

<details>
<summary><b>P</b> &nbsp;·&nbsp; 56 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="padded%20dining%20chair/uebersicht.png">Padded Dining Chair</a></td><td width="220"><a href="padded%20stool/uebersicht.png">Padded Stool</a></td><td width="220"><a href="padded%20tunic/uebersicht.png">Padded Tunic</a></td><td width="220"><a href="pancake/uebersicht.png">Pancake</a></td></tr>
<tr><td width="220"><a href="pantry%20shelf/uebersicht.png">Pantry Shelf</a></td><td width="220"><a href="paper%20lantern/uebersicht.png">Paper Lantern</a></td><td width="220"><a href="paper%20stack/uebersicht.png">Paper Stack</a></td><td width="220"><a href="parachute/uebersicht.png">Parachute</a></td></tr>
<tr><td width="220"><a href="parcel%20box/uebersicht.png">Parcel Box</a></td><td width="220"><a href="parchment%20stack/uebersicht.png">Parchment Stack</a></td><td width="220"><a href="partridge/uebersicht.png">Partridge</a></td><td width="220"><a href="passenger%20train/uebersicht.png">Passenger Train</a></td></tr>
<tr><td width="220"><a href="pea%20plant/uebersicht.png">Pea Plant</a></td><td width="220"><a href="peacock/uebersicht.png">Peacock</a></td><td width="220"><a href="peasant%20dress/uebersicht.png">Peasant Dress</a></td><td width="220"><a href="pegasus/uebersicht.png">Pegasus</a></td></tr>
<tr><td width="220"><a href="pelican/uebersicht.png">Pelican</a></td><td width="220"><a href="peony/uebersicht.png">Peony</a></td><td width="220"><a href="pepper/uebersicht.png">Pepper</a></td><td width="220"><a href="pepper%20shaker/uebersicht.png">Pepper Shaker</a></td></tr>
<tr><td width="220"><a href="pheasant/uebersicht.png">Pheasant</a></td><td width="220"><a href="picnic%20basket/uebersicht.png">Picnic Basket</a></td><td width="220"><a href="pigeon/uebersicht.png">Pigeon</a></td><td width="220"><a href="pillow%20stack/uebersicht.png">Pillow Stack</a></td></tr>
<tr><td width="220"><a href="pine%20needle%20pile/uebersicht.png">Pine Needle Pile</a></td><td width="220"><a href="pipe%20elbow/uebersicht.png">Pipe Elbow</a></td><td width="220"><a href="pirate%20coat/uebersicht.png">Pirate Coat</a></td><td width="220"><a href="pirate%20flag/uebersicht.png">Pirate Flag</a></td></tr>
<tr><td width="220"><a href="pistol/uebersicht.png">Pistol</a></td><td width="220"><a href="pitcher%20plant/uebersicht.png">Pitcher Plant</a></td><td width="220"><a href="pitchfork/uebersicht.png">Pitchfork</a></td><td width="220"><a href="plankton/uebersicht.png">Plankton</a></td></tr>
<tr><td width="220"><a href="plate%20armor/uebersicht.png">Plate Armor</a></td><td width="220"><a href="platypus/uebersicht.png">Platypus</a></td><td width="220"><a href="plum/uebersicht.png">Plum</a></td><td width="220"><a href="poison%20cloud/uebersicht.png">Poison Cloud</a></td></tr>
<tr><td width="220"><a href="poison%20vial/uebersicht.png">Poison Vial</a></td><td width="220"><a href="police%20car/uebersicht.png">Police Car</a></td><td width="220"><a href="pomegranate/uebersicht.png">Pomegranate</a></td><td width="220"><a href="pond%20edge/uebersicht.png">Pond Edge</a></td></tr>
<tr><td width="220"><a href="porridge%20bowl/uebersicht.png">Porridge Bowl</a></td><td width="220"><a href="portal%20swirl/uebersicht.png">Portal Swirl</a></td><td width="220"><a href="pottery%20workshop/uebersicht.png">Pottery Workshop</a></td><td width="220"><a href="prawn/uebersicht.png">Prawn</a></td></tr>
<tr><td width="220"><a href="pressure%20gauge/uebersicht.png">Pressure Gauge</a></td><td width="220"><a href="pressure%20valve/uebersicht.png">Pressure Valve</a></td><td width="220"><a href="pretzel/uebersicht.png">Pretzel</a></td><td width="220"><a href="priest%20robe/uebersicht.png">Priest Robe</a></td></tr>
<tr><td width="220"><a href="pufferfish/uebersicht.png">Pufferfish</a></td><td width="220"><a href="pumpkin%20pie/uebersicht.png">Pumpkin Pie</a></td><td width="220"><a href="purple%20banner/uebersicht.png">Purple Banner</a></td><td width="220"><a href="purple%20dye%20pouch/uebersicht.png">Purple Dye Pouch</a></td></tr>
<tr><td width="220"><a href="purple%20flame%20effect/uebersicht.png">Purple Flame Effect</a></td><td width="220"><a href="purple%20tulip/uebersicht.png">Purple Tulip</a></td><td width="220"><a href="push%20button/uebersicht.png">Push Button</a></td><td width="220"><a href="python%20snake/uebersicht.png">Python Snake</a></td></tr>
</table>
</details>

<details>
<summary><b>Q</b> &nbsp;·&nbsp; 4 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="quail/uebersicht.png">Quail</a></td><td width="220"><a href="quartz%20cluster/uebersicht.png">Quartz Cluster</a></td><td width="220"><a href="quest%20notice/uebersicht.png">Quest Notice</a></td><td width="220"><a href="quiver%20case/uebersicht.png">Quiver Case</a></td></tr>
</table>
</details>

<details>
<summary><b>R</b> &nbsp;·&nbsp; 61 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="raccoon/uebersicht.png">Raccoon</a></td><td width="220"><a href="race%20car/uebersicht.png">Race Car</a></td><td width="220"><a href="railing/uebersicht.png">Railing</a></td><td width="220"><a href="railway%20crossing/uebersicht.png">Railway Crossing</a></td></tr>
<tr><td width="220"><a href="railway%20signal/uebersicht.png">Railway Signal</a></td><td width="220"><a href="rain%20drops/uebersicht.png">Rain Drops</a></td><td width="220"><a href="raincoat/uebersicht.png">Raincoat</a></td><td width="220"><a href="ranger%20hood/uebersicht.png">Ranger Hood</a></td></tr>
<tr><td width="220"><a href="rapier/uebersicht.png">Rapier</a></td><td width="220"><a href="raspberry/uebersicht.png">Raspberry</a></td><td width="220"><a href="rat/uebersicht.png">Rat</a></td><td width="220"><a href="rattlesnake/uebersicht.png">Rattlesnake</a></td></tr>
<tr><td width="220"><a href="raven/uebersicht.png">Raven</a></td><td width="220"><a href="reading%20chair/uebersicht.png">Reading Chair</a></td><td width="220"><a href="recipe%20book/uebersicht.png">Recipe Book</a></td><td width="220"><a href="red%20banner/uebersicht.png">Red Banner</a></td></tr>
<tr><td width="220"><a href="red%20desert%20rock/uebersicht.png">Red Desert Rock</a></td><td width="220"><a href="red%20dragon/uebersicht.png">Red Dragon</a></td><td width="220"><a href="red%20dye%20pouch/uebersicht.png">Red Dye Pouch</a></td><td width="220"><a href="red%20poppy/uebersicht.png">Red Poppy</a></td></tr>
<tr><td width="220"><a href="red%20rose%20bush/uebersicht.png">Red Rose Bush</a></td><td width="220"><a href="reeds/uebersicht.png">Reeds</a></td><td width="220"><a href="relic%20fragment/uebersicht.png">Relic Fragment</a></td><td width="220"><a href="repair%20kit/uebersicht.png">Repair Kit</a></td></tr>
<tr><td width="220"><a href="resin%20bottle/uebersicht.png">Resin Bottle</a></td><td width="220"><a href="rhinoceros%20beetle/uebersicht.png">Rhinoceros Beetle</a></td><td width="220"><a href="rice%20bowl/uebersicht.png">Rice Bowl</a></td><td width="220"><a href="rice%20bundle/uebersicht.png">Rice Bundle</a></td></tr>
<tr><td width="220"><a href="rifle/uebersicht.png">Rifle</a></td><td width="220"><a href="ripples/uebersicht.png">Ripples</a></td><td width="220"><a href="river%20bend/uebersicht.png">River Bend</a></td><td width="220"><a href="river%20ferry/uebersicht.png">River Ferry</a></td></tr>
<tr><td width="220"><a href="river%20spirit/uebersicht.png">River Spirit</a></td><td width="220"><a href="river%20stone/uebersicht.png">River Stone</a></td><td width="220"><a href="road%20lantern/uebersicht.png">Road Lantern</a></td><td width="220"><a href="road%20marker/uebersicht.png">Road Marker</a></td></tr>
<tr><td width="220"><a href="roasted%20chicken/uebersicht.png">Roasted Chicken</a></td><td width="220"><a href="robin/uebersicht.png">Robin</a></td><td width="220"><a href="rocket%20pod/uebersicht.png">Rocket Pod</a></td><td width="220"><a href="rocky%20ground/uebersicht.png">Rocky Ground</a></td></tr>
<tr><td width="220"><a href="roof%20gargoyle/uebersicht.png">Roof Gargoyle</a></td><td width="220"><a href="roof%20tile%20stack/uebersicht.png">Roof Tile Stack</a></td><td width="220"><a href="room%20divider/uebersicht.png">Room Divider</a></td><td width="220"><a href="rooster/uebersicht.png">Rooster</a></td></tr>
<tr><td width="220"><a href="rope%20coil/uebersicht.png">Rope Coil</a></td><td width="220"><a href="rope%20pulley/uebersicht.png">Rope Pulley</a></td><td width="220"><a href="round%20flask/uebersicht.png">Round Flask</a></td><td width="220"><a href="round%20shield/uebersicht.png">Round Shield</a></td></tr>
<tr><td width="220"><a href="royal%20armor/uebersicht.png">Royal Armor</a></td><td width="220"><a href="royal%20brooch/uebersicht.png">Royal Brooch</a></td><td width="220"><a href="royal%20carriage/uebersicht.png">Royal Carriage</a></td><td width="220"><a href="royal%20flag/uebersicht.png">Royal Flag</a></td></tr>
<tr><td width="220"><a href="royal%20knight/uebersicht.png">Royal Knight</a></td><td width="220"><a href="royal%20palace/uebersicht.png">Royal Palace</a></td><td width="220"><a href="royal%20robe/uebersicht.png">Royal Robe</a></td><td width="220"><a href="royal%20seal/uebersicht.png">Royal Seal</a></td></tr>
<tr><td width="220"><a href="rubber%20mallet/uebersicht.png">Rubber Mallet</a></td><td width="220"><a href="ruby%20necklace/uebersicht.png">Ruby Necklace</a></td><td width="220"><a href="ruler/uebersicht.png">Ruler</a></td><td width="220"><a href="rune%20stone/uebersicht.png">Rune Stone</a></td></tr>
<tr><td width="220"><a href="rusty%20sword/uebersicht.png">Rusty Sword</a></td><td width="220"></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>S</b> &nbsp;·&nbsp; 152 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="sabre/uebersicht.png">Sabre</a></td><td width="220"><a href="sailing%20ship/uebersicht.png">Sailing Ship</a></td><td width="220"><a href="sailor%20shirt/uebersicht.png">Sailor Shirt</a></td><td width="220"><a href="salamander/uebersicht.png">Salamander</a></td></tr>
<tr><td width="220"><a href="salmon/uebersicht.png">Salmon</a></td><td width="220"><a href="salt%20deposit/uebersicht.png">Salt Deposit</a></td><td width="220"><a href="salt%20shaker/uebersicht.png">Salt Shaker</a></td><td width="220"><a href="samurai%20helmet/uebersicht.png">Samurai Helmet</a></td></tr>
<tr><td width="220"><a href="sand%20patch/uebersicht.png">Sand Patch</a></td><td width="220"><a href="sandals/uebersicht.png">Sandals</a></td><td width="220"><a href="sandwich/uebersicht.png">Sandwich</a></td><td width="220"><a href="sapling/uebersicht.png">Sapling</a></td></tr>
<tr><td width="220"><a href="sapphire%20necklace/uebersicht.png">Sapphire Necklace</a></td><td width="220"><a href="satchel/uebersicht.png">Satchel</a></td><td width="220"><a href="sausage/uebersicht.png">Sausage</a></td><td width="220"><a href="sawdust%20pile/uebersicht.png">Sawdust Pile</a></td></tr>
<tr><td width="220"><a href="sawmill/uebersicht.png">Sawmill</a></td><td width="220"><a href="scale%20armor/uebersicht.png">Scale Armor</a></td><td width="220"><a href="scallop/uebersicht.png">Scallop</a></td><td width="220"><a href="scarab%20beetle/uebersicht.png">Scarab Beetle</a></td></tr>
<tr><td width="220"><a href="scimitar/uebersicht.png">Scimitar</a></td><td width="220"><a href="screw%20bundle/uebersicht.png">Screw Bundle</a></td><td width="220"><a href="scroll%20case/uebersicht.png">Scroll Case</a></td><td width="220"><a href="sea%20lion/uebersicht.png">Sea Lion</a></td></tr>
<tr><td width="220"><a href="sea%20otter/uebersicht.png">Sea Otter</a></td><td width="220"><a href="sea%20snake/uebersicht.png">Sea Snake</a></td><td width="220"><a href="sea%20turtle/uebersicht.png">Sea Turtle</a></td><td width="220"><a href="seagull/uebersicht.png">Seagull</a></td></tr>
<tr><td width="220"><a href="seahorse/uebersicht.png">Seahorse</a></td><td width="220"><a href="seal/uebersicht.png">Seal</a></td><td width="220"><a href="sealed%20envelope/uebersicht.png">Sealed Envelope</a></td><td width="220"><a href="shadow%20armor/uebersicht.png">Shadow Armor</a></td></tr>
<tr><td width="220"><a href="shadow%20creature/uebersicht.png">Shadow Creature</a></td><td width="220"><a href="shadow%20mist/uebersicht.png">Shadow Mist</a></td><td width="220"><a href="shallow%20water/uebersicht.png">Shallow Water</a></td><td width="220"><a href="shark/uebersicht.png">Shark</a></td></tr>
<tr><td width="220"><a href="shield/uebersicht.png">Shield</a></td><td width="220"><a href="shield%20bubble/uebersicht.png">Shield Bubble</a></td><td width="220"><a href="shop%20sign/uebersicht.png">Shop Sign</a></td><td width="220"><a href="short%20sword/uebersicht.png">Short Sword</a></td></tr>
<tr><td width="220"><a href="shorts/uebersicht.png">Shorts</a></td><td width="220"><a href="shrimp/uebersicht.png">Shrimp</a></td><td width="220"><a href="shuriken/uebersicht.png">Shuriken</a></td><td width="220"><a href="signal%20lamp/uebersicht.png">Signal Lamp</a></td></tr>
<tr><td width="220"><a href="silk%20cloth%20roll/uebersicht.png">Silk Cloth Roll</a></td><td width="220"><a href="silk%20scarf/uebersicht.png">Silk Scarf</a></td><td width="220"><a href="silkworm/uebersicht.png">Silkworm</a></td><td width="220"><a href="silver%20bracelet/uebersicht.png">Silver Bracelet</a></td></tr>
<tr><td width="220"><a href="silver%20coin%20stack/uebersicht.png">Silver Coin Stack</a></td><td width="220"><a href="silver%20crown/uebersicht.png">Silver Crown</a></td><td width="220"><a href="silver%20goblet/uebersicht.png">Silver Goblet</a></td><td width="220"><a href="silver%20sword/uebersicht.png">Silver Sword</a></td></tr>
<tr><td width="220"><a href="single%20bed/uebersicht.png">Single Bed</a></td><td width="220"><a href="skeleton%20archer/uebersicht.png">Skeleton Archer</a></td><td width="220"><a href="skeleton%20mage/uebersicht.png">Skeleton Mage</a></td><td width="220"><a href="skink/uebersicht.png">Skink</a></td></tr>
<tr><td width="220"><a href="skirt/uebersicht.png">Skirt</a></td><td width="220"><a href="sleep%20potion/uebersicht.png">Sleep Potion</a></td><td width="220"><a href="sleeveless%20tunic/uebersicht.png">Sleeveless Tunic</a></td><td width="220"><a href="sloth/uebersicht.png">Sloth</a></td></tr>
<tr><td width="220"><a href="small%20bookshelf/uebersicht.png">Small Bookshelf</a></td><td width="220"><a href="small%20fire%20effect/uebersicht.png">Small Fire Effect</a></td><td width="220"><a href="small%20keg/uebersicht.png">Small Keg</a></td><td width="220"><a href="small%20sack/uebersicht.png">Small Sack</a></td></tr>
<tr><td width="220"><a href="smith%20apron/uebersicht.png">Smith Apron</a></td><td width="220"><a href="smithing%20hammer/uebersicht.png">Smithing Hammer</a></td><td width="220"><a href="smithy%20chimney/uebersicht.png">Smithy Chimney</a></td><td width="220"><a href="smoke%20bomb/uebersicht.png">Smoke Bomb</a></td></tr>
<tr><td width="220"><a href="smoke%20puff/uebersicht.png">Smoke Puff</a></td><td width="220"><a href="snail/uebersicht.png">Snail</a></td><td width="220"><a href="snapping%20turtle/uebersicht.png">Snapping Turtle</a></td><td width="220"><a href="snow%20drift/uebersicht.png">Snow Drift</a></td></tr>
<tr><td width="220"><a href="snowy%20boulder/uebersicht.png">Snowy Boulder</a></td><td width="220"><a href="snowy%20owl/uebersicht.png">Snowy Owl</a></td><td width="220"><a href="soap%20bar/uebersicht.png">Soap Bar</a></td><td width="220"><a href="solar%20panel/uebersicht.png">Solar Panel</a></td></tr>
<tr><td width="220"><a href="soup%20bowl/uebersicht.png">Soup Bowl</a></td><td width="220"><a href="space%20rover/uebersicht.png">Space Rover</a></td><td width="220"><a href="spark%20effect/uebersicht.png">Spark Effect</a></td><td width="220"><a href="sparrow/uebersicht.png">Sparrow</a></td></tr>
<tr><td width="220"><a href="speed%20potion/uebersicht.png">Speed Potion</a></td><td width="220"><a href="spell%20parchment/uebersicht.png">Spell Parchment</a></td><td width="220"><a href="spell%20tome/uebersicht.png">Spell Tome</a></td><td width="220"><a href="spice%20rack/uebersicht.png">Spice Rack</a></td></tr>
<tr><td width="220"><a href="spiked%20club/uebersicht.png">Spiked Club</a></td><td width="220"><a href="spiked%20shield/uebersicht.png">Spiked Shield</a></td><td width="220"><a href="spiral%20staircase/uebersicht.png">Spiral Staircase</a></td><td width="220"><a href="sponge%20block/uebersicht.png">Sponge Block</a></td></tr>
<tr><td width="220"><a href="square%20flask/uebersicht.png">Square Flask</a></td><td width="220"><a href="squid/uebersicht.png">Squid</a></td><td width="220"><a href="squirrel/uebersicht.png">Squirrel</a></td><td width="220"><a href="staff/uebersicht.png">Staff</a></td></tr>
<tr><td width="220"><a href="stag%20beetle/uebersicht.png">Stag Beetle</a></td><td width="220"><a href="stagecoach/uebersicht.png">Stagecoach</a></td><td width="220"><a href="stamina%20potion/uebersicht.png">Stamina Potion</a></td><td width="220"><a href="standing%20mirror/uebersicht.png">Standing Mirror</a></td></tr>
<tr><td width="220"><a href="star%20burst/uebersicht.png">Star Burst</a></td><td width="220"><a href="star%20medallion/uebersicht.png">Star Medallion</a></td><td width="220"><a href="steak%20dinner/uebersicht.png">Steak Dinner</a></td><td width="220"><a href="steam%20boat/uebersicht.png">Steam Boat</a></td></tr>
<tr><td width="220"><a href="steam%20pipe/uebersicht.png">Steam Pipe</a></td><td width="220"><a href="steam%20puff/uebersicht.png">Steam Puff</a></td><td width="220"><a href="steam%20train%20car/uebersicht.png">Steam Train Car</a></td><td width="220"><a href="steam%20vent/uebersicht.png">Steam Vent</a></td></tr>
<tr><td width="220"><a href="steel%20chestplate/uebersicht.png">Steel Chestplate</a></td><td width="220"><a href="steel%20helmet/uebersicht.png">Steel Helmet</a></td><td width="220"><a href="steel%20plate%20stack/uebersicht.png">Steel Plate Stack</a></td><td width="220"><a href="steel%20shield/uebersicht.png">Steel Shield</a></td></tr>
<tr><td width="220"><a href="steel%20sword/uebersicht.png">Steel Sword</a></td><td width="220"><a href="step%20ladder/uebersicht.png">Step Ladder</a></td><td width="220"><a href="stew%20pot/uebersicht.png">Stew Pot</a></td><td width="220"><a href="stick%20insect/uebersicht.png">Stick Insect</a></td></tr>
<tr><td width="220"><a href="stingray/uebersicht.png">Stingray</a></td><td width="220"><a href="stone%20axe/uebersicht.png">Stone Axe</a></td><td width="220"><a href="stone%20bust/uebersicht.png">Stone Bust</a></td><td width="220"><a href="stone%20cottage/uebersicht.png">Stone Cottage</a></td></tr>
<tr><td width="220"><a href="stone%20direction%20sign/uebersicht.png">Stone Direction Sign</a></td><td width="220"><a href="stone%20fireplace/uebersicht.png">Stone Fireplace</a></td><td width="220"><a href="stone%20gargoyle/uebersicht.png">Stone Gargoyle</a></td><td width="220"><a href="stone%20gatehouse/uebersicht.png">Stone Gatehouse</a></td></tr>
<tr><td width="220"><a href="stone%20golem/uebersicht.png">Stone Golem</a></td><td width="220"><a href="stone%20hoe/uebersicht.png">Stone Hoe</a></td><td width="220"><a href="stone%20pickaxe/uebersicht.png">Stone Pickaxe</a></td><td width="220"><a href="stone%20plaque/uebersicht.png">Stone Plaque</a></td></tr>
<tr><td width="220"><a href="stone%20shard%20pile/uebersicht.png">Stone Shard Pile</a></td><td width="220"><a href="stone%20slab%20stack/uebersicht.png">Stone Slab Stack</a></td><td width="220"><a href="stone%20stairs/uebersicht.png">Stone Stairs</a></td><td width="220"><a href="stone%20watch%20post/uebersicht.png">Stone Watch Post</a></td></tr>
<tr><td width="220"><a href="storage%20bench/uebersicht.png">Storage Bench</a></td><td width="220"><a href="storage%20crate/uebersicht.png">Storage Crate</a></td><td width="220"><a href="storage%20shelf/uebersicht.png">Storage Shelf</a></td><td width="220"><a href="stork/uebersicht.png">Stork</a></td></tr>
<tr><td width="220"><a href="storm%20rune/uebersicht.png">Storm Rune</a></td><td width="220"><a href="straw%20hat/uebersicht.png">Straw Hat</a></td><td width="220"><a href="straw%20mattress/uebersicht.png">Straw Mattress</a></td><td width="220"><a href="strawberry/uebersicht.png">Strawberry</a></td></tr>
<tr><td width="220"><a href="street%20lamp/uebersicht.png">Street Lamp</a></td><td width="220"><a href="strength%20potion/uebersicht.png">Strength Potion</a></td><td width="220"><a href="string%20lights/uebersicht.png">String Lights</a></td><td width="220"><a href="striped%20flag/uebersicht.png">Striped Flag</a></td></tr>
<tr><td width="220"><a href="submarine%20hatch/uebersicht.png">Submarine Hatch</a></td><td width="220"><a href="sugar%20bowl/uebersicht.png">Sugar Bowl</a></td><td width="220"><a href="summoning%20flash/uebersicht.png">Summoning Flash</a></td><td width="220"><a href="summoning%20rune/uebersicht.png">Summoning Rune</a></td></tr>
<tr><td width="220"><a href="sun%20medallion/uebersicht.png">Sun Medallion</a></td><td width="220"><a href="sunflower%20sprout/uebersicht.png">Sunflower Sprout</a></td><td width="220"><a href="supply%20wagon/uebersicht.png">Supply Wagon</a></td><td width="220"><a href="sushi%20roll/uebersicht.png">Sushi Roll</a></td></tr>
<tr><td width="220"><a href="swan/uebersicht.png">Swan</a></td><td width="220"><a href="swift/uebersicht.png">Swift</a></td><td width="220"><a href="sword/uebersicht.png">Sword</a></td><td width="220"><a href="swordfish/uebersicht.png">Swordfish</a></td></tr>
</table>
</details>

<details>
<summary><b>T</b> &nbsp;·&nbsp; 43 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="tadpole/uebersicht.png">Tadpole</a></td><td width="220"><a href="tailor%20table/uebersicht.png">Tailor Table</a></td><td width="220"><a href="tall%20bookshelf/uebersicht.png">Tall Bookshelf</a></td><td width="220"><a href="tar%20bucket/uebersicht.png">Tar Bucket</a></td></tr>
<tr><td width="220"><a href="teleport%20flash/uebersicht.png">Teleport Flash</a></td><td width="220"><a href="teleport%20rune/uebersicht.png">Teleport Rune</a></td><td width="220"><a href="termite/uebersicht.png">Termite</a></td><td width="220"><a href="thatched%20hut/uebersicht.png">Thatched Hut</a></td></tr>
<tr><td width="220"><a href="thermometer/uebersicht.png">Thermometer</a></td><td width="220"><a href="thermos/uebersicht.png">Thermos</a></td><td width="220"><a href="thorn%20bush/uebersicht.png">Thorn Bush</a></td><td width="220"><a href="throwing%20knife/uebersicht.png">Throwing Knife</a></td></tr>
<tr><td width="220"><a href="thunder%20bomb/uebersicht.png">Thunder Bomb</a></td><td width="220"><a href="tick/uebersicht.png">Tick</a></td><td width="220"><a href="tiger/uebersicht.png">Tiger</a></td><td width="220"><a href="toad/uebersicht.png">Toad</a></td></tr>
<tr><td width="220"><a href="toggle%20switch/uebersicht.png">Toggle Switch</a></td><td width="220"><a href="tomato%20vine/uebersicht.png">Tomato Vine</a></td><td width="220"><a href="tombstone%20cross/uebersicht.png">Tombstone Cross</a></td><td width="220"><a href="tool%20belt/uebersicht.png">Tool Belt</a></td></tr>
<tr><td width="220"><a href="tool%20chest/uebersicht.png">Tool Chest</a></td><td width="220"><a href="toolbox/uebersicht.png">Toolbox</a></td><td width="220"><a href="tortoise/uebersicht.png">Tortoise</a></td><td width="220"><a href="tower%20shield/uebersicht.png">Tower Shield</a></td></tr>
<tr><td width="220"><a href="town%20gate/uebersicht.png">Town Gate</a></td><td width="220"><a href="town%20hall/uebersicht.png">Town Hall</a></td><td width="220"><a href="town%20notice/uebersicht.png">Town Notice</a></td><td width="220"><a href="tractor%20trailer/uebersicht.png">Tractor Trailer</a></td></tr>
<tr><td width="220"><a href="trail%20marker/uebersicht.png">Trail Marker</a></td><td width="220"><a href="travel%20bag/uebersicht.png">Travel Bag</a></td><td width="220"><a href="traveler%20coat/uebersicht.png">Traveler Coat</a></td><td width="220"><a href="traveler%20trousers/uebersicht.png">Traveler Trousers</a></td></tr>
<tr><td width="220"><a href="treasure%20marker/uebersicht.png">Treasure Marker</a></td><td width="220"><a href="treasure%20pearl/uebersicht.png">Treasure Pearl</a></td><td width="220"><a href="tree/uebersicht.png">Tree</a></td><td width="220"><a href="tree%20frog/uebersicht.png">Tree Frog</a></td></tr>
<tr><td width="220"><a href="tree%20roots/uebersicht.png">Tree Roots</a></td><td width="220"><a href="tree%20spirit/uebersicht.png">Tree Spirit</a></td><td width="220"><a href="tree%20stump/uebersicht.png">Tree Stump</a></td><td width="220"><a href="tuna/uebersicht.png">Tuna</a></td></tr>
<tr><td width="220"><a href="tunic/uebersicht.png">Tunic</a></td><td width="220"><a href="turkey/uebersicht.png">Turkey</a></td><td width="220"><a href="turtle%20hatchling/uebersicht.png">Turtle Hatchling</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>U</b> &nbsp;·&nbsp; 1 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="urn/uebersicht.png">Urn</a></td><td width="220"></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>V</b> &nbsp;·&nbsp; 10 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="vanity%20table/uebersicht.png">Vanity Table</a></td><td width="220"><a href="vase/uebersicht.png">Vase</a></td><td width="220"><a href="vegetable%20stew/uebersicht.png">Vegetable Stew</a></td><td width="220"><a href="venus%20flytrap/uebersicht.png">Venus Flytrap</a></td></tr>
<tr><td width="220"><a href="vest/uebersicht.png">Vest</a></td><td width="220"><a href="viking%20helmet/uebersicht.png">Viking Helmet</a></td><td width="220"><a href="viper/uebersicht.png">Viper</a></td><td width="220"><a href="vise/uebersicht.png">Vise</a></td></tr>
<tr><td width="220"><a href="volcanic%20rock/uebersicht.png">Volcanic Rock</a></td><td width="220"><a href="vulture/uebersicht.png">Vulture</a></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>W</b> &nbsp;·&nbsp; 95 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="waffle/uebersicht.png">Waffle</a></td><td width="220"><a href="waistcoat/uebersicht.png">Waistcoat</a></td><td width="220"><a href="wall%20banner/uebersicht.png">Wall Banner</a></td><td width="220"><a href="wall%20clock/uebersicht.png">Wall Clock</a></td></tr>
<tr><td width="220"><a href="wall%20sconce/uebersicht.png">Wall Sconce</a></td><td width="220"><a href="wall%20shelf/uebersicht.png">Wall Shelf</a></td><td width="220"><a href="wall%20shield%20decor/uebersicht.png">Wall Shield Decor</a></td><td width="220"><a href="wall%20tapestry/uebersicht.png">Wall Tapestry</a></td></tr>
<tr><td width="220"><a href="walrus/uebersicht.png">Walrus</a></td><td width="220"><a href="wanted%20notice/uebersicht.png">Wanted Notice</a></td><td width="220"><a href="war%20galley/uebersicht.png">War Galley</a></td><td width="220"><a href="warding%20rune/uebersicht.png">Warding Rune</a></td></tr>
<tr><td width="220"><a href="wardrobe%20drawer/uebersicht.png">Wardrobe Drawer</a></td><td width="220"><a href="warhammer/uebersicht.png">Warhammer</a></td><td width="220"><a href="warning%20beacon/uebersicht.png">Warning Beacon</a></td><td width="220"><a href="warning%20sign/uebersicht.png">Warning Sign</a></td></tr>
<tr><td width="220"><a href="wash%20basin/uebersicht.png">Wash Basin</a></td><td width="220"><a href="wasp/uebersicht.png">Wasp</a></td><td width="220"><a href="water%20barrel/uebersicht.png">Water Barrel</a></td><td width="220"><a href="water%20breathing%20potion/uebersicht.png">Water Breathing Potion</a></td></tr>
<tr><td width="220"><a href="water%20hyacinth/uebersicht.png">Water Hyacinth</a></td><td width="220"><a href="water%20jug/uebersicht.png">Water Jug</a></td><td width="220"><a href="water%20mill/uebersicht.png">Water Mill</a></td><td width="220"><a href="water%20pipe/uebersicht.png">Water Pipe</a></td></tr>
<tr><td width="220"><a href="water%20pump/uebersicht.png">Water Pump</a></td><td width="220"><a href="water%20splash/uebersicht.png">Water Splash</a></td><td width="220"><a href="water%20stream/uebersicht.png">Water Stream</a></td><td width="220"><a href="water%20tower/uebersicht.png">Water Tower</a></td></tr>
<tr><td width="220"><a href="water%20wheel/uebersicht.png">Water Wheel</a></td><td width="220"><a href="wax%20block/uebersicht.png">Wax Block</a></td><td width="220"><a href="wax%20seal%20stamp/uebersicht.png">Wax Seal Stamp</a></td><td width="220"><a href="weapon%20shop/uebersicht.png">Weapon Shop</a></td></tr>
<tr><td width="220"><a href="weaver%20workshop/uebersicht.png">Weaver Workshop</a></td><td width="220"><a href="weevil/uebersicht.png">Weevil</a></td><td width="220"><a href="well%20crank/uebersicht.png">Well Crank</a></td><td width="220"><a href="whale/uebersicht.png">Whale</a></td></tr>
<tr><td width="220"><a href="wheat%20bundle/uebersicht.png">Wheat Bundle</a></td><td width="220"><a href="whip/uebersicht.png">Whip</a></td><td width="220"><a href="white%20orchid/uebersicht.png">White Orchid</a></td><td width="220"><a href="white%20rose%20bush/uebersicht.png">White Rose Bush</a></td></tr>
<tr><td width="220"><a href="wicker%20hamper/uebersicht.png">Wicker Hamper</a></td><td width="220"><a href="wide%20brim%20hat/uebersicht.png">Wide Brim Hat</a></td><td width="220"><a href="wild%20grass/uebersicht.png">Wild Grass</a></td><td width="220"><a href="wild%20pig/uebersicht.png">Wild Pig</a></td></tr>
<tr><td width="220"><a href="winch/uebersicht.png">Winch</a></td><td width="220"><a href="wind%20chime/uebersicht.png">Wind Chime</a></td><td width="220"><a href="wind%20spirit/uebersicht.png">Wind Spirit</a></td><td width="220"><a href="wind%20swirl/uebersicht.png">Wind Swirl</a></td></tr>
<tr><td width="220"><a href="wind%20turbine/uebersicht.png">Wind Turbine</a></td><td width="220"><a href="windmill%20house/uebersicht.png">Windmill House</a></td><td width="220"><a href="window%20shutter/uebersicht.png">Window Shutter</a></td><td width="220"><a href="wine%20cask/uebersicht.png">Wine Cask</a></td></tr>
<tr><td width="220"><a href="winter%20coat/uebersicht.png">Winter Coat</a></td><td width="220"><a href="wizard%20robe/uebersicht.png">Wizard Robe</a></td><td width="220"><a href="wombat/uebersicht.png">Wombat</a></td><td width="220"><a href="wood%20chisel/uebersicht.png">Wood Chisel</a></td></tr>
<tr><td width="220"><a href="wood%20duck/uebersicht.png">Wood Duck</a></td><td width="220"><a href="wood%20saw/uebersicht.png">Wood Saw</a></td><td width="220"><a href="wood%20stove/uebersicht.png">Wood Stove</a></td><td width="220"><a href="wooden%20arrow%20sign/uebersicht.png">Wooden Arrow Sign</a></td></tr>
<tr><td width="220"><a href="wooden%20barrel/uebersicht.png">Wooden Barrel</a></td><td width="220"><a href="wooden%20bookshelf/uebersicht.png">Wooden Bookshelf</a></td><td width="220"><a href="wooden%20box/uebersicht.png">Wooden Box</a></td><td width="220"><a href="wooden%20bucket/uebersicht.png">Wooden Bucket</a></td></tr>
<tr><td width="220"><a href="wooden%20bunk%20bed/uebersicht.png">Wooden Bunk Bed</a></td><td width="220"><a href="wooden%20chest/uebersicht.png">Wooden Chest</a></td><td width="220"><a href="wooden%20club/uebersicht.png">Wooden Club</a></td><td width="220"><a href="wooden%20cottage/uebersicht.png">Wooden Cottage</a></td></tr>
<tr><td width="220"><a href="wooden%20dining%20chair/uebersicht.png">Wooden Dining Chair</a></td><td width="220"><a href="wooden%20dowel%20bundle/uebersicht.png">Wooden Dowel Bundle</a></td><td width="220"><a href="wooden%20footstool/uebersicht.png">Wooden Footstool</a></td><td width="220"><a href="wooden%20gatehouse/uebersicht.png">Wooden Gatehouse</a></td></tr>
<tr><td width="220"><a href="wooden%20gear/uebersicht.png">Wooden Gear</a></td><td width="220"><a href="wooden%20ladder/uebersicht.png">Wooden Ladder</a></td><td width="220"><a href="wooden%20loveseat/uebersicht.png">Wooden Loveseat</a></td><td width="220"><a href="wooden%20mask/uebersicht.png">Wooden Mask</a></td></tr>
<tr><td width="220"><a href="wooden%20plank%20stack/uebersicht.png">Wooden Plank Stack</a></td><td width="220"><a href="wooden%20plaque/uebersicht.png">Wooden Plaque</a></td><td width="220"><a href="wooden%20rowboat/uebersicht.png">Wooden Rowboat</a></td><td width="220"><a href="wooden%20shield/uebersicht.png">Wooden Shield</a></td></tr>
<tr><td width="220"><a href="wooden%20shovel/uebersicht.png">Wooden Shovel</a></td><td width="220"><a href="wooden%20stairs/uebersicht.png">Wooden Stairs</a></td><td width="220"><a href="wooden%20sword/uebersicht.png">Wooden Sword</a></td><td width="220"><a href="wooden%20watch%20post/uebersicht.png">Wooden Watch Post</a></td></tr>
<tr><td width="220"><a href="woodpecker/uebersicht.png">Woodpecker</a></td><td width="220"><a href="wool%20scarf/uebersicht.png">Wool Scarf</a></td><td width="220"><a href="wool%20shirt/uebersicht.png">Wool Shirt</a></td><td width="220"><a href="wool%20socks/uebersicht.png">Wool Socks</a></td></tr>
<tr><td width="220"><a href="wool%20trousers/uebersicht.png">Wool Trousers</a></td><td width="220"><a href="wool%20yarn%20ball/uebersicht.png">Wool Yarn Ball</a></td><td width="220"><a href="work%20desk/uebersicht.png">Work Desk</a></td><td width="220"><a href="woven%20basket/uebersicht.png">Woven Basket</a></td></tr>
<tr><td width="220"><a href="woven%20carpet/uebersicht.png">Woven Carpet</a></td><td width="220"><a href="writing%20desk/uebersicht.png">Writing Desk</a></td><td width="220"><a href="writing%20table/uebersicht.png">Writing Table</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>Y</b> &nbsp;·&nbsp; 3 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="yak/uebersicht.png">Yak</a></td><td width="220"><a href="yellow%20dye%20pouch/uebersicht.png">Yellow Dye Pouch</a></td><td width="220"><a href="yellow%20tulip/uebersicht.png">Yellow Tulip</a></td><td width="220"></td></tr>
</table>
</details>

<details>
<summary><b>Z</b> &nbsp;·&nbsp; 2 subjects</summary>
<br>
<table>
<tr><td width="220"><a href="zombie%20farmer/uebersicht.png">Zombie Farmer</a></td><td width="220"><a href="zombie%20knight/uebersicht.png">Zombie Knight</a></td><td width="220"></td><td width="220"></td></tr>
</table>
</details>

---

<div align="center">

**[⬆ Back to top](#-pixel-art-1616)**

</div>
