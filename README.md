# Dotdew Valley

English | [한국어](README.ko.md)

A farming and life simulation game for the Dot Pad, a 60×40 tactile display. Blind and low-vision players read the world by touch and sound and act directly on the surface they are reading: farm, cook, mine, fish, trade and research across home, farm, village, mine and a fishing lake. Shapes and English speech guide the player; Braille literacy is not required.

Play in the browser with a mouse and keyboard, or connect a Dot Pad over USB or Bluetooth. An external camera can track the player’s fingertip. A separate Visual Companion window shows the same game with images for low-vision players and companions.

## Contents

- [Proposal](#proposal)
- [Install and start](#install)
- [Controls](#controls)
- [Gameplay guide](#playing-the-game)
- [Tactile design rules](#tactile-design-rules)
- [Graphic changes](#graphic-changes)
- [User tests](#user-tests)
- [Folders](#folders)
- [System and configuration](#system-structure)
- [Camera hand tracking](#camera-hand-tracking)
- [Further development](#further-development-and-evaluation)
- [Add a feature](#add-a-feature)
- [Tests](#tests)

## Proposal

Dotdew Valley adapts everyday farming-game activities, inspired by Stardew Valley, to a surface that can be explored by touch. Players find an object, hear what it is, and perform the activity in the same space. The tactile game is playable without the companion window.

| Channel | Role |
|---|---|
| Touch | Position, shape, routes, growth and task progress |
| Speech and sound | Names, quantities, results and directional guidance |
| Visual Companion | Images, larger quantities and selection highlights for low-vision players and companions |
| Buttons | Travel, menus, selection and saves |
| Pointer or tracked hand | Explore, sweep targets, trace paths and select objects |

Farming, cooking, mining, fishing, trading, research, Rowan's tutorial quests and a houseplant are implemented. Ranching, dog and cat care, and a shop prize draw are also implemented. The team has prepared artwork for additional music, crafting and new NPCs.

## Install

The first installation needs an internet connection. No account or API key is required.

| Platform | Python | Setup and launch |
|---|---|---|
| Windows or Linux | 64-bit 3.11 or 3.12 | Run `START_WINDOWS.bat` on Windows or `./START_LINUX.sh` on Linux. The launcher installs and starts the game and hand tracking together. |
| macOS | 3.11 or later | Open `install-mac.command` once, then use `start-mac.command` to launch the game. |

The game uses the project's `.venv/` and downloads two English voice models to `.audio/voices/`. The installer checks file sizes and SHA-256 hashes and downloads damaged files again. The combined launcher creates a separate environment for tracking in `hand-input-backend/.venv/`. The Bluetooth SDK from Dot Inc. is included in the repository.

For a manual game-only installation, create a virtual environment in the repository root. In Windows Command Prompt, run `py -3.12 -m venv .venv` followed by `.venv\Scripts\activate`. Use `-3.11` for Python 3.11. On macOS or Linux, run `python3 -m venv .venv` followed by `source .venv/bin/activate`. Once the environment is active, run both commands below.

```sh
python -m pip install -r engine/requirements.txt
python engine/tools/prepare_speech.py --download
```

`python engine/launcher/check_setup.py --synthesize` diagnoses packages, files, sounds and voices without starting a game. Settings files are read as UTF-8 whether or not an editor saved them with a byte-order mark, and the Windows scripts run Python in UTF-8 mode, so a Korean (cp949) Windows code page does not matter.

## Start

The combined launcher opens the [game](http://127.0.0.1:8003/) and [camera settings](http://127.0.0.1:8766/). See [Camera hand tracking](#camera-hand-tracking) for calibration. The macOS launcher and the manual command `python engine/launcher/launch_game.py --prepare-demo` in the activated environment open the [game only](http://127.0.0.1:8000/). The launcher starts or reuses the game server and prepares the demo voices. Keep the launcher window open while playing.

1. Click or press a key on the game page to enable audio.
2. Select **Open visual display** for the companion window (allow pop-ups).
3. Hold F3 for 0.8 seconds to save to `saves/` before quitting. On the next launch, press F3 briefly to open the save list.

## Controls

| Input | Action |
|---|---|
| Hover | Hear an object's name and state |
| Click, Enter, F4 | Select, use a facility, strike a rock, cast |
| Move over targets or paths | Water, fertilize, harvest, trace a cooking path |
| F1 / F2 | Map / inventory; press again to return |
| F3 short / hold | Open the save list / save to a new slot |
| Left / right arrows or pad buttons | Travel, go back or turn a page |
| W A S D | Move the pointer one dot at a time while the canvas has focus |
| Space | One selection at the pointer, like F4 (outside focused form controls) |
| Hold Shift | detailed TTS mode; release to return to normal movement |

Travel runs Farm ↔ Home ↔ Village, with separate up/down controls in the village for the mine and lake. Travelling costs no game time. Hovering over an ordinary object reads its information; inside a movement-based minigame, moving over a target advances the task. Hold Shift to inspect without advancing it. F4 currently acts as a click substitute. The original pause route remains in the code for use when gesture-based selection becomes available.

## Playing the game

### Navigation and the lower panel

Use Left and Right to travel along **Farm ↔ Home ↔ Village**. Arrival speech names the destination; an unavailable direction gives a short message. F1 opens the minimap: explore its nodes and select a destination. The node with a small solid square in its centre marks the current location; paths stop one pin short of every node. The **Guide** button in the map's top-left corner opens the tutorial and symbol key (see [Learning support](#learning-support-the-guide)). In the village, use the separate on-screen up/down controls to reach the **mine** and **lake**; both have an exit arrow in their bottom-left corner back to the village. The farm has tactile exit arrows on both sides, at the same place as the home page's doorway arrows (pasture on the left, home on the right) and the pasture one at its east edge, so travel works from the graphic as well as from the keys; on the home Care page Left and Right travel as on the home page.

F1 and F2 open one menu at a time. Press the same key again to return to the current area. Either arrow key also closes the minimap or the F3 save list.

In the inventory, Left and Right turn pages across tabs. Press Left on the first page or Right on the last page to close the inventory.

In the shop, Left and Right turn pages in the buy and sell lists. Going past either end returns to the shop menu. Press either arrow there to return to the village.

The home and village screens show the scene above a row of menu icons. A double horizontal line separates the two areas. Select objects in the scene directly or use the triangular arrows at the edges to travel. See [Tactile design rules](#tactile-design-rules) for layout details.

The lower 20-cell panel normally shows activity time. On a multi-page list it becomes a page-position strip: the width is divided by the page count and the current segment is raised. On a single-page shop screen it displays Braille **shop**, **buy** or **sell** to indicate the current menu depth. Pagination takes priority over that label; sleep blanks the panel.

Hold Shift or use the pointing gesture with hand tracking to hear details about the current location and the object under the pointer.

Moving to another map stops the previous place's speech. The location description (detailed speech over empty space) holds only basic location information: the place name, and for Home and Village what is there (for example **Farm.**, **Mine.**, **Fishing lake.**, **Pasture.**). Instructions are in the arrival speech (for example **Mine. Buy a pickaxe**) and the guide.

### Inventory and item recognition

Press F2 to open four tabs across the top of the pad, **Food**, **Seeds and crops**, **Fish and minerals** and **Tools**. The selected tab is open along its bottom edge. Selecting another tab opens its first page. An empty tab announces that it has no items and leaves the current page in place. Gold always comes first under Food. Other items with zero quantity are hidden.

The default two-row layout has four columns and holds up to eight items per page. The three-column option holds up to six. Select food to eat it. The Tools tab includes usable vouchers, care supplies and gold tool kits, as well as products such as wood, eggs and wool.

The default lattice draws lines between cells. Seeds, fish and tools use [category symbols](#symbol-vocabulary). Items without a symbol, including food and products, have a smaller rectangle inside the cell. Hover to hear the name and quantity. The Visual Companion shows the same items as image cards with quantities.

### Home, time and sleep

At home, select the bed to sleep, the research station to buy upgrades or the kitchen to cook. Choose Plants or Pets under **Care**, or select the pot or pet in the scene. A new game starts with 60 gold, two fertilizer, three tomato seeds, three carrot seeds, two potato seeds and three of each vegetable for cooking.

Time is measured in ticks consumed by activities. The current day allows 20 ticks: planting, watering, fertilizing, breaking a rock and casting each cost 2; harvesting, research and cooking cost 3. Travelling costs 0. Individual mine hits cost nothing until the rock breaks. Food can change the time cost.

When time runs out, the player returns home and must select the bed. Sleep blanks the tactile panels for two seconds and pauses the music. The next morning, watered crops grow, the houseplant updates and mine rocks refresh. The companion also follows the time of day and sleep transition.

### Farming: plant, water, fertilize and harvest

1. Travel to the farm and select a plot. A plot's interior fills from the bottom as its crop grows.
2. On an empty plot, choose planting and select an owned seed. On a planted plot, check its growth, water and fertilizer state.
3. Choose watering or fertilizing and sweep over the target dots. Holding a click is not required.
4. Sleep after watering to advance growth. Fertilizer immediately advances growth by one day; it is an optional aid.
5. Once mature, choose harvest and pass every crop target. There is no time limit or score-based yield multiplier. Basic yield, food effects and any flower or pet bonuses determine the result. Seed recovery, improved through research, is checked separately and may return seeds.

Care dots and cooking traces remain briefly after contact, then disappear. The current delay is 200 ms, configurable to 1000 ms for a one-second tactile reading interval. Completion waits for the applicable delayed display to finish.

### Cooking and food effects

Choose a recipe in the kitchen, then select its ingredients. Selecting every required ingredient starts cooking automatically. Trace from the start marker through both stages in order. If progress stops, a 4x4 square marker shows where to resume. Ingredients and cooking time are consumed after the completed dish, not after the first stage; no time limit is imposed.

The first stage depends on the ingredient: a horizontal preparation path for fish or a vertical chopping path for vegetables. The second stage depends on the cooking method. Frying, grilling and stirring soup are currently implemented.

| Vegetable dish | Ingredients (one each) | Effect | Duration |
|---|---|---|---|
| Tomato carrot stew | Tomato, carrot | Harvest boost | 6 game hours |
| Potato tomato soup | Potato, tomato | Pickaxe protection | 10 game hours |
| Vegetable fritters | Potato, carrot | Time saving | 10 game hours |

| Fish dish | Vegetable | Eligible fish | Effect |
|---|---|---|---|
| Grilled fish | Potato | Mackerel, carp, salmon | Better chances of iron, diamonds and rare fish; 12 / 14 / 16 hours |
| Fish stew | Tomato | Sardine, catfish, rainbow trout | Better selling prices for 3 / 4 / 5 sales |
| Fried fish | Carrot | Bass, flounder | Chance of double finds for 12 / 14 hours |

Fish dishes are named **Simple**, **Ordinary** or **Luxurious** according to the rarity of the fish used, which also determines the strength of the effect. Descriptions show duration or remaining sales, without exposing the probability or multiplier. Eat food from F2 to apply it. Only one food effect is active; eating another replaces it. Timed effects decrease with consumed game time, while a sale effect loses a charge only after a successful sale.

If a dish is successful, the price of the base ingredients rises by about 1.5 times, enabling efficient acquisition of goods.

### Mining

Enter the mine and select a rock to strike it. A pickaxe is required to hit, but not to enter. The shop sells one at a time; buy a replacement when it breaks. Up to seven spaced rocks appear per day, normally taking three hits each. Their interiors lose dots in fixed damage patterns while their borders remain readable. After the ninth strike, the pickaxe’s break chance increases by 5 percentage points per strike.

Each broken rock yields stone, copper, iron or diamonds according to its drop probabilities. Research and food may improve the result. Hit, rock break, rare find and tool destruction have different sounds; a tool-breaking hit uses the destruction sound instead of the ordinary hit/break sound. Tool durability and drop probabilities are not disclosed during play.

### Fishing

Entry is free without equipment, but casting requires a fishing rod (base price 100 gold, one owned at a time). Use stereo headphones and move towards the looping water sound. It is positioned relative to the pointer and becomes louder near the hidden target. The tactile outline marks the lake; the companion does not reveal the accuracy zones. Moving closer to the target improves the chance of a rare fish and reduces the chance of a miss compared with casting far away.

Click, Enter or F4 casts once inside the lake. Both a catch and a miss use 2 ticks and move the target; holding does not cast repeatedly. Input outside the circular lake boundary is ignored. A catch plays splash, with shine added for a rare fish. The lake keeps basic music at a reduced level; speech does not lower the exploration water sound. Rod use is counted only on successful catches. Starting with the fifth successful catch, its break chance increases by 10 percentage points per catch.

| Fish | Base sale price | Cooking use |
|---|---:|---|
| Sardine / mackerel / bass | 24 each | Stew / grill / fry |
| Carp / catfish / flounder | 27 each | Grill / stew / fry |
| Salmon / rainbow trout | 36 each | Grill / stew |

### Shop and the weekly calendar

Select the village shop, then Sell, General goods, Tools or Calendar. Hover an item to check its price and owned quantity; select it to trade one. The shop sells crop seeds, feed, pet medicine, tools, livestock and selected minerals, and buys eligible crops, food, fish, minerals and animal products. Fertilizer and flower seeds are now prize-draw rewards rather than direct purchases. Lists use pages rather than scrolling. Calendar speaks today's offer only, without opening another page.

| Day | Offer |
|---|---|
| Monday | Ore purchases 20% off |
| Tuesday | Cooked food sells for 20% more |
| Wednesday | Fish sells for 20% more |
| Thursday | Crop seeds 20% off |
| Friday | Ore sells for 20% more |
| Saturday | Pickaxes and rods 20% off |
| Sunday | All eligible sales earn 20% more |

Day 1 is Monday. Prices are rounded down after each applicable multiplier; food sale bonuses also affect the shown price and the paid amount.

### Prize draw and special items

**Prize draw** is the first item in General goods and costs 200 gold. It has a dedicated wheel icon; selecting the wheel beside the shopkeeper in the upper scene buys a draw directly. The reward is granted immediately. Its spoken result starts at least one second after the roulette sound begins, or later if speech is still being prepared.

| Reward | Chance | Quantity |
|---|---:|---|
| Plant nutrient | 12% | 1 |
| Special feed | 12% | 1 |
| Gold tool kit | 10% | 1 pickaxe or fishing-rod kit |
| Adoption voucher | 6% | 1 dog or cat voucher |
| Flower seed | 6% | 1 morning glory, sunflower or orchid seed |
| Diamond | 1% | 1 |
| Fertilizer | 20% | 3 |
| Crop seeds | 33% | 3 of one crop type |

Types within each reward category are equally likely. The draw always costs 200 gold, ignores weekly and food discounts, and does not consume discount charges. An adoption voucher can be used to adopt or sold for exactly 300 gold. Its sale neither applies weekly/food bonuses nor consumes sale-effect charges.

Plant nutrient resets a living plant's dry-day and bloom-age counters and prevents wilting for six days; it does not revive a wilted plant. Special feed gives a large affection increase. A gold tool kit requires the corresponding owned tool, resets its wear and divides subsequent effective use by four. Upgrades do not stack and are lost when the tool breaks. The break-probability formula still applies, so this does not guarantee exactly four times as many uses.

Five upcoming rewards are prepared in advance. Each paid draw awards the first and adds one at the end. This list and the random state are stored in the normal save slot; loading restores that slot's reward order. A failed purchase does not advance it. There is no separate prize-sequence file.

### Rowan and tutorial quests

Rowan stands beside the shop. Select him to hear his dialogue without leaving the village; only quest item submission opens a separate selection page. The companion overlays his portrait and text. Hover speech does not replace an active quest line; a new dialogue replaces the previous dialogue.

The first conversation gives **Rowan's soup**, with the stew's harvest effect. Eat it from F2 or sell it (base value 100 gold), then return to receive one seed of each crop. Talk again for the farming tutorial and vegetable request. Select any owned crop in the submission page to give one and receive 100 gold; either arrow cancels. Gifts, rewards and quest progress are saved. Later advice and reactions to recent activities use Rowan's voice.

To fix the lock where users had zero gold or no crops to plant and could no longer earn money, Rowan was set to give out free carrot seeds if no seeds were held.
### Pasture

The pasture is west of the farm. It starts empty: buy a chicken for 100 gold or a sheep for 250 gold from the shop's **Tools** counter. One of each can be kept. Select a moving animal in the upper scene or its icon in the bottom row to open its detail page. Their detail drawings also move slightly as they breathe.

The detail page has **Feed** and **Collect eggs** or **Shear wool** controls. Animals graze without feed, but feeding helps shorten production cycles and keeps them from leaving. Buy the shared **Animal feed** item from General goods; its current base price is 80 gold. Feed can be given once per animal per day. If a product is ready or due the next day, the feed bonus is carried forward to the next cycle rather than producing it immediately.

Petting is a hidden interaction: move the pointer back and forth over the animal's body. Brushing plays during movement. After at least two seconds of stroking, pause or move off the body to hear the animal’s call. Affection increases once per animal per day. There is no petting button or percentage display. Status changes from **Indifferent** to **Recognizes you** and **Seems happy**. Not petting does not itself reduce affection; prolonged lack of feed or leaving products uncollected does. Animals may leave if they go too long without feed, with more familiar animals staying longer. On entering the pasture, a short message identifies an animal that has left. Exact affection and escape rules are not spoken during play.

| Animal | Product and timing | Collection |
|---|---|---|
| Chicken | A new batch after 1–2 days; usually one egg, occasionally two. Eggs accumulate to a maximum of three. | Select the egg below the chicken directly, or choose Collect eggs and select it on the collection screen. |
| Sheep | Wool becomes ready after 2–4 days and stays ready until collected; it does not stack across cycles. | Select the ready sheep or Shear wool to open the fleece screen. Sweep across it without holding a click. A round eraser removes individual dots until enough fleece has been cut. |

Readiness is announced as **Eggs ready** or **Wool ready**, without a quantity. The collection result states the actual amount. Wool normally gives 2–5 bundles; animal-shelter research can add bonus eggs or wool. Collecting eggs or finishing shearing costs 3 ticks. Base sale values are 50 gold per egg and 100 per wool.

Only owned animals make routine calls in the pasture; the detail page plays calls for its selected animal. Entry and completed interactions use the main call. Brushing and calls can overlap. Feeding has its own sound, and shearing uses its own cut sound. A chicken also gives a morning call after sleep. Ownership, production, affection, feed history and unfinished shearing are saved.

Eggs can be cooked with a carrot to make **Fried egg**. The two stages are a bouncing egg-cracking path and the frying path. Eating it discounts the gold cost of the next successful research purchase by 20%; material requirements are unchanged.

### Research

Select the research station at home, inspect an upgrade and select it to pay its gold and material cost. The list uses three columns. Research consumes game time, and its progress is saved. More upgrades are planned.

| Upgrade | Materials | Result |
|---|---|---|
| Seed recovery | Gold and copper | Better seed recovery, up to two levels |
| Farm expansion | Gold and stone | Two initial plots, up to six |
| Mineral luck | Gold and iron | Better mineral rolls and bonus quantities, up to two levels |
| Animal shelter | 150 gold and 3 wool at level 1, 250 gold and 6 wool at level 2 | Additional eggs and wool at collection, up to two levels |

Gameplay descriptions report research levels rather than exact probabilities.

Animal shelter checks each original product separately when eggs or wool are collected: a 15% bonus chance per item at level 1, or 30% at level 2. For two eggs at level 2, two independent checks each have a 30% chance to add one egg. Bonus items do not trigger further checks. This keeps the chance per product the same for chickens and sheep. The nest still holds at most three eggs before collection; research bonuses are added when collected.

Short research speech lists the name and next-level gold/material cost. Detailed speech includes the next level, requirements and effect; Animal shelter uses “Increased yield.” At the limit it reports maximum level and no longer offers a purchase. The research level is saved, and older saves without it start at level zero.

### Flower pot

Use a morning glory, sunflower or orchid seed from the prize draw through **Care → Plants** or the lower **Flower pot** at home. Choose a species for the single pot. This is mainly a decorative activity: it costs a substantial amount of gold for a modest practical benefit. The small home drawing and the enlarged detail drawing show sprout, stem, flower or wilted states. The detail page has watering and empty-pot controls below the plant.

A blooming plant grants a hidden effect. Morning glory adds one crop to each harvest while in bloom.

Choose water, then keep the pointer on the actual pot area for a total of three seconds. Clicking is unnecessary; contact time, not a path score, determines completion. Water each day and sleep to grow the plant: two watered nights to a stem and two more to a flower. A blooming plant stays in bloom rather than returning to a stem, but becomes more likely to wilt as it ages. Missing water adds risk. A wilted plant cannot be watered and must be emptied before planting again. Hidden bloom benefits and wilt probabilities are not announced in play. The three species currently share growth, watering and bloom-effect rules. Their flower dots and existing seed images differ; dedicated detail artwork for the additional species has not been added.

### Pets

Use a dog or cat voucher from the prize draw in inventory. Choose one of 12 names for that species; the pet is displayed as **Cat Luna**, for example. The voucher is consumed only after the name is confirmed. Up to twelve pets can live together, including several of the same species.

Choose **Care → Pets** or select the pet in the home scene to open its detail page. Use **Change pet** to choose which adopted pet appears at home. Pets shift position every 3–5 seconds and stay still while the pointer is near their body.

| Detail control | Action |
|---|---|
| Give something | Choose shared Animal feed or special feed. Medicine is shown and usable only when the pet is sick. |
| Receive | Collect a waiting gift, or select the gift beside the animal directly. |
| Change pet | Open the slots and choose which pet to bring out. |
| Let pet go | Ask for confirmation. Confirm sends the pet away; Keep pet cancels. |

Stroke the body for at least two seconds, then pause or move away. Affection increases once per day. There is no percentage display or petting button; the reward plays the main call. Normal feed can be given once daily, and special feed uses the existing feed sound too. Missed feeding leads to hunger and illness. Medicine is available from General goods at a base price of 30 gold. Unlike livestock, pets do not die or escape.

Affection states are **Getting to know you → Recognizes you → Trusts you**. Healthy, fed pets may prepare gifts according to affection: crop seeds from dogs or low-tier fish from cats. One gift waits until collected. A healthy, fed pet at the highest affection stage adds one crop per harvest. Multiple pets do not stack this bonus, and it is separate from food effects. Numeric affection and probabilities are not spoken in play.

At home, routine calls rotate through owned pets; the detail page plays only the selected pet's calls. Entry and care use main calls, which can overlap with brushing. Each pet's pitch is assigned at adoption and saved. Healthy and sick pets use different recordings. Giving medicine switches the pet back to its healthy call immediately.

### Save and load

Hold F3 for 0.8 seconds to save into a new file. **Game saved.** plays while the button is held; releasing it leaves the current screen unchanged. A short press opens the save list; select a slot to restore it.

The latest 12 JSON saves are kept in `saves/`; older slots are removed. Gold, items, day, plots, research, food effects, quests, mine/fishing state, the houseplant, individual pets, the active pet, gold tool upgrades and the next five prize-draw rewards are restored. Older formats receive defaults and feature migrations. Connections, camera calibration and browser audio preferences are separate. Save before shutting down: the server's in-memory game is not an automatic persistent save.

A shared save for demos and tests is in `demo/cheat_save.json` (2000 gold, three plots, research materials, every animal, pet and flower seed, eggs and wool ready, Rowan one step before the daily requests). Run `demo/use-demo-save-windows.bat` (macOS: `demo/use-demo-save-mac.command`) or `python engine/tools/demo_save.py` to overwrite **Save 1**; the old file is copied to `saves/backup/`. See [demo/README.md](demo/README.md).

## Tactile design rules

The tactile layer follows published guidance for tactile graphics, adapted to the Dot Pad (60 × 40 single-height pins, about 2.5 mm apart). The rules live in `engine/display/tactile.py`. `python engine/tools/tactile_audit.py [--show] [--png DIR]` renders every page (see [Dot review](#dot-review)) and reports violations, and `engine/tests/python/display/test_tactile_rules.py` fails when a page breaks them. Numbers in brackets refer to [References](#references-for-the-tactile-design).

| Rule in this game | Why (source) | Where it is enforced |
|---|---|---|
| **Separation.** Every symbol, framed icon, map object and doorway arrow has at least one lowered pin around it. Lines (roads, walls, map paths) stop short of a symbol instead of running into it. | A point symbol needs at least 1/8 inch (3 mm) of space from any other component, and symbols placed closer are felt as one [1 §3.4.3.11, §8.5.3, §8.6.5]. Lines are broken where they meet other elements [1 §2.11]. One pin pitch (about 2.5 mm) is the closest the Dot Pad gets to 3 mm, so one lowered pin is the minimum. | `tactile.isolation_problems()`; `tactile.SymbolTrace` (records which drawing raised each pin, so a symbol touching a wall or its own frame fails); map paths shortened in `game/minimap`; road edges stop before the arrows and the shop in `game/village`; scenes keep two lowered rows above the double divider (`Rendering.draw_divider`, rows 26 and 27, touching) and the icon frames keep one below it |
| **Outlines and recessed details.** Map nodes and the flower pot use outlines. Home furniture, the village shop and shop counters use raised surfaces with recessed details. Lowered pins show rock damage, and lines show crop growth. | Early versions used outlines. After user test 1, the team restored recessed details on home and shop furniture. On pin displays, plain outlines with empty insides were recognised most easily, and filled circles were hard to recognise [14, citing Bellik & Clavel and Velázquez]. Important features should be raised edges, not indents [3]. Outlines were easier than solids in older studies, but that advantage "does not hold when the size is reduced" [15]; BANA likewise finds solid shapes easier for young readers on paper [1 §11.2.1, §6.11.1.2]. That is why small signs stay solid. | `tactile.solid_blocks()`: no solid block larger than 4 × 4 outside the mine and the sweep minigames. `tactile.fill_ratio()`: objects of 8 × 8 pins or more raise at most half of their interior, unless marked `filled_by_design` (the woolly sheep, the engraved furniture) |
| **Animals: solid limbs, outlined body, line texture.** The large cat, dog, chicken and shorn-sheep drawings keep thin parts (legs, tail, ears; at most five pins across, `THIN_PART`) solid. The body is a one-pin outline, then one lowered pin, then horizontal raised lines with one lowered row between them. Texture runs shorter than three pins are dropped, so no single pin stands alone. On the cat and dog only the body gets the texture; the head stays an empty outline. A checkerboard texture distinguishes a sheep with wool from a shorn sheep. | Single interior pins read as eyes or as braille [14], and fewer, isolated dots hurt recognition [21]; the earlier staggered-dot texture looked like a face for this reason (owner feedback). On pin displays the best-tested choices are an empty interior or one uniform line texture [14, citing Bellik & Clavel; 16; 23]. Line pictograms were recognised better than dot pictograms (88.0 % vs 62.6–64.8 %), and at small sizes filled parts beat outlined ones [21], hence solid limbs. Lines need at least one blank row between them and blank space from other elements [23]; at 10 dpi vertical and horizontal lines are confused with each other [16], so only one direction is used. Uniformly textured pictures were recognised better than raised-line ones on paper [17, 25], and a texture on the one identifying part (a lion's mane) helped most [17], which informed the choice of a distinct wool texture. No study of fur or petting texture on pins was found. | `tactile.fur_rows()` (optional `mask`), `shapes.TEXTURE` and `shapes.drawing()` in `game/pets`, `tactile.close_gaps()` (fills carved lines in the chicken first), `test_fur_texture_has_no_isolated_pins` |
| **Symbol structure.** Seeds and arrows are solid, crops and tools use open lines, and minerals and water drops use closed outlines. Distinctive details include the tail of the fish and the small plus inside the coin. | In 194 readers, only 13 of 30 point symbols met discriminability criteria; the most confused pairs were solids of different form, closed outlines of different form, and open outlines of different form [15, citing Jansson 1972]. Readers count corners and treat every pin as meaningful; a small feature works best as a single pin [14]. A gap under the person's head made it read as two objects (owner feedback). | Comment in `SYMBOLS`; `test_each_symbol_is_felt_as_one_object` |
| **Pixel-art drawing on the pin grid.** Outlines are one pin wide; diagonal steps touch only at their corners; drawings are redrawn for the grid instead of shrunk, and use the full space. | Guidelines G1–G6 for primitives on a pin display (square, rectangle and triangle 100 % recognised; circle 6 of 8) [14]; shrinking pictures to pin resolution lost crucial details, and larger drawings are recognised better [14, citing Bornschein et al. and Wijntjes et al.]. | `game/pets/shapes.py` (cat and dog at 36 × 24, with the proportions of the team's original drawings) |
| **Few symbols.** One shared vocabulary of 14 symbols (previously 23 names). Each symbol means one thing everywhere, and a page shows at most five different symbols. | No more than five types of point symbols on one graphic [1 §3.2.2]; symbols are assigned consistently throughout [1 §2.18]; raised-line maps support only about 10–15 distinct symbols [3]. | `SYMBOLS` and `SYMBOL_ALIASES` in `engine/display/icons.py`; the audit counts symbols per page |
| **Size and shape.** Shared menu slots are 13 × 11 pins. Default symbols fit within 9 × 7 pins. Inventory uses its own layout. Symbols use distinct shapes such as rings, diamonds, drops and crosses. | Differently shaped symbols need at least 1/4 inch (6 mm) to be told apart [1 §3.4.3.11]. Symbols of the same shape must differ in size by 25–30 % [1 §8.6.5], so the vocabulary avoids differences of size alone. | `test_symbol_vocabulary_is_small_and_fits_inside_a_frame` |
| **Spoken labels.** Roads omit decorative lines. Hover over an object to hear its name and hold Shift for details. | Simplify as long as the intent survives; drop non-essential information and decorative frames [1 §2.8, §3.7.1, §2.5–2.6]; prefer a direct label to a keyed symbol [1 §2.17]. Blind participants strongly preferred a refreshable display combined with speech [7]. | Scene code in `game/home`, `game/village`, `game/shop` |

### Symbol vocabulary

| Symbol | Shape | Meaning (old names now pointing to it) |
|---|---|---|
| `seed` | solid plus | seeds (`plant`) |
| `crop` | three stalks on a stem | crops, harvesting (`harvest`) |
| `fish` | fish outline with a tail | fish |
| `mineral` | diamond outline | stone, copper, iron, diamond |
| `tool` | hammer head on a handle | pickaxe, rod, fertilizer, feed, the tool shop (`tools`) |
| `water` | drop outline | watering |
| `coin` | ring with a small centre plus | gold, selling (`sell`) |
| `bag` | open basket (U shape) | the shop, buying (`shop_npc`, `buy`) |
| `person` | solid head joined by a neck to a closed body (shoulders and a base line) | Rowan and other people (`rowan`, `npc`) |
| `bed` | headboard and mattress | sleep |
| `pot` | pot with a lid and knob | kitchen, cooking (`stove`) |
| `page` | page with a folded corner | research, the calendar, saves, the guide (`chest`, `calendar`, `save`, `research`) |
| `arrow_up`, `arrow_down`, `arrow_left`, `arrow_right` | small solid triangle | a direction, exit or back (`nav_up`, `nav_down`, `nav_left`, `start`) |
| `check` | tick | selected or done |
| Rectangle inside a lattice cell | No category symbol | Food, vouchers and products. Hover to hear the name. |
| Individual frames (`single`) | Two outlines or one | Two for food and usable items, one for ordinary products |

Old names keep working (`IconRenderer.PATTERNS["rowan"]` returns the person symbol), so saves, features and the icon lab are unaffected. Iterating `PATTERNS` lists only the canonical symbols.

### Where each icon comes from, and why it should be recognisable

The *Recognition basis* column summarises the design reasoning and related studies. See [User tests](#user-tests) for the comparison tasks. "Team" means the drawing came from the project's own earlier icons on `main` (filled silhouettes); "this overhaul" means it was redrawn during the tactile updates. No icon was copied from a published, tested symbol set: the studies found test simple shapes and pictures, not these exact symbols.

| Symbol | Drawn as | Origin | Recognition basis | Test first |
|---|---|---|---|---|
| `seed` | 7 × 7 solid plus, arms 3 pins thick (3 × 3 plus before the frames grew) | Team's filled seed, reduced to a plus | Solid class [15]; small filled signs read better than outlines at small sizes [21]; a cross was among the shapes recognised fastest on a pin array [14, citing Bellik & Clavel] | Smallest symbol: 3 pins is the BANA minimum for telling shapes apart [1 §3.4.3.11] |
| `crop` | 9 × 7 three stalks joining a stem with a base (5 × 5 V before) | New in this overhaul (the team's sprout was a solid blob) | Open-lines class; the V top separates it from the T of `tool` | `crop` vs `tool` |
| `fish` | 9 × 7 outline with a forked tail (7 × 5 before) | Team's fish, outlined; separate eye pin removed | Closed outline plus one protruding feature [15]; exaggerate the identifying feature [3] | — |
| `mineral` | 9 × 7 diamond outline (5 × 5 before) | Team's diamond, outlined | Closed outline with four corners; corners are counted [14] | `mineral` vs `coin` and `water` |
| `tool` | 7 × 7 T: a two-row hammer head on a handle (5 × 4 before) | Team's hammer, head reduced to a bar | Open lines; a T-junction | `tool` vs `crop` |
| `water` | 7 × 7 drop outline (5 × 5 before) | Team's drop, outlined | Closed outline with one pointed top | `water` vs `mineral` |
| `coin` | 7 × 7 ring with a centre plus (5 × 5 ring with one pin before) | A central plus inside the team’s coin outline | The central plus distinguishes the coin from other closed outlines [15]. | `coin` vs `mineral`: pin circles were sometimes felt as octagons [14] |
| `bag` | 9 × 7 open basket (U) (7 × 5 before) | New in the second round (the team's bag was a solid blob) | Open structure, unlike the closed coin and page beside it; closed outlines of different form are the most confused pairs [15] | — |
| `person` | 7 × 7 solid head on a neck and shoulders (5 × 5 before), the body closed by a 5-pin base line | Team's Rowan figure, joined by a neck pin | One connected shape; a gap under the head read as two objects (owner feedback); the open bottom is closed after user test 2 feedback | — |
| `bed` | 9 × 6 headboard, pillow and mattress (7 × 4 before) | Team's bed, outlined | Open lines; one familiar side view | — |
| `pot` | 9 × 7 pot with lid and knob (7 × 5 before) | Team's stove, redrawn | Closed outline plus a feature (lid) | `pot` vs `page` |
| `page` | 7 × 7 sheet with a cut corner (5 × 5 before) | New in this overhaul | Closed outline with one cut corner | `page` vs `pot` |
| arrows | Solid triangles, 7 × 4 up/down and 4 × 7 left/right | Team's navigation arrows, simplified | Solid small sign; triangles were recognised 100 % on a pin array [14] | — |
| `check` | 8 × 6 tick | Team's tick, enlarged | Open line | — |
| frames | Items without a symbol use a rectangle inside the default lattice cell | Team's frame convention | Frames carry no picture; speech names the item [1 §2.17] | — |
| Prize draw (shop only) | 7 × 5 starburst | New in the third round (the 7 × 7 wheel touched its frame) | Radiating open lines, unlike the closed coin | — |
| animal icons | 7 × 5 cat (ear points, raised tail), dog (snout, drooping ear), chicken, sheep | Cat and dog redrawn in the second round; chicken and sheep from the team | The identifying feature is at the top [3] | Only need to differ from each other on one page |

Test these pairs first, with the Nolan & Morris criteria under [References](#references-for-the-tactile-design).

### Where each graphic comes from

| Graphic | Drawn as | Origin | Basis |
|---|---|---|---|
| Rooms (home, shop) | Double divider (rows 26 and 27, touching) above the bottom menu row, small solid doorway arrows at the side edges (rows 10–14); no walls or floor | Team's layout; walls opened around the arrows in the first round; after user test 1 the walls and floor were removed and the menu moved to the bottom (`draw_room`, `draw_divider`) | Lines break where they meet a symbol [1 §2.11]; one lowered pin of space [1 §3.4.3.11] |
| Home furniture | Bed, chest and stove engraved along the top of the scene (rows 1–9), the pot and the pet below the doorway arrows (the earlier arrangement, moved up 14 rows) | Team's engraved furniture (92e0519), restored after user test 1 | Participants found the engraved pieces easier to find and select than outlines (owner decision; exempt from the outline rule with `filled_by_design`) |
| Village | Engraved shop building, roads as two lines with one lowered pin between them (3 pins wide), arrows at the road ends two pins from the lines, Rowan as the person sign | Team's scene, simplified; roads narrowed after user test 1 (arrows felt too close to the wide road) | Remove decoration [1 §2.8]; break lines [1 §2.11] |
| Shop | Engraved calendar and prize wheel, the person sign for the shopkeeper, three engraved 13 × 9 counters with coin, bag and tool cut in | Team's scene (92e0519 engravings restored after user test 1) | One lowered pin inside each counter; the same symbol for the same thing everywhere [1 §2.18] |
| Map | Square nodes, paths that end one pin before a node; the current node has a 3 × 3 centre mark | Team's map; marks redesigned in the first round | You-are-here marking on a pin display [9]; break lines [1 §2.11] |
| Farm | Plot outlines, growth as a vertical-line texture, exit arrows at the sides | Team's plots; texture in the first round, exits in the second; after the third round the exits moved to the home page's doorway rows (10–14) and the plots narrowed from 15 to 13 pins to keep two lowered pins from them | Line texture from the pin-display pattern set [16, 23] |
| Plot detail | Growth gauge with vertical lines, field outline | Team; gauge moved one row down in the third round | One lowered row below the divider |
| Mine | Filled rocks with damage patterns | Team's original (restored) | Owner decision; exempt from the outline rule |
| Fishing lake | Large ellipse outline | Team | Outline rule |
| Pasture | East exit arrow, checkerboard fleece and a line texture on the chicken | Team's pasture; exit added in the second round | Texture or fill on the identifying part (wool), as with the textured mane [17] |
| Cat and dog | 36 × 24 side view: solid legs, tail and ears; one-pin outline; line texture on the body only | Proportions of the team's original drawings (long body, head set on the body); identifying features exaggerated. The standing cat's back once ended in a single raised pin (the top of an exact ellipse); the body is now slightly taller (ry 5.4), so the back and belly end in flat 9- and 7-pin runs | See the *Animals* rule above; full-body side view, the same view for every animal, bigger is better [3, 24] |
| Chicken, shorn sheep | Same treatment as the cat and dog | Team's drawings | Same |
| Flower pot | Pot outline; plant stages drawn pin by pin | Team; pot outlined in the third round (the watering area is unchanged) | Outline rule |
| Cooking path | A line with a solid 4 × 4 start marker one pin away | Team; gap added in the third round | Break lines at symbols [1 §2.11] |
| Minigame targets | Small plus or 2 × 2 marks inside a field outline | Team | Small solid signs; sweep pages are exempt from the fill rule |
| Shearing field | Checkerboard of 2 × 2-pin blocks | Team | Owner decision: the wool is what is sheared |

### Dot review

Run `python engine/tools/tactile_audit.py --png DIR` to render 66 views with the default settings. These cover all 46 registered pages and additional states for minigames, harvesting, cooking, animal care, flowers and inventory. Review the output in two ways.

1. **By the rules.** `audit()` checks fills and object boxes. `SymbolTrace` records which drawing raised each pin, so a symbol touching a wall, a frame, a road or another symbol is caught even when one object box contains both (the General goods bag touched its own counter this way and the box check missed it).
2. **By eye.** Inspect each image with and without object boxes for awkward shapes, crowded areas and unclear figures.

The third-round review found and fixed: the General goods bag touching its counter, the Prize draw wheel touching its frame, the growth gauge touching the divider, a solid flower pot, and the cooking start marker sitting on its path. After the fixes the audit reports 0 problems. Remaining by design: the filled mine rocks and the shearing field.

### After user test 1 (fourth round)

Changes from the owner's notes on user test 1 (`usertest/usertest1/`):

- **Bigger icons.** Grid frames grew from 12 × 10 to 13 × 11; the bottom row ends on the last pin row, two lowered pins between frames across and at least three down. Symbols grew to at most 9 × 7 (`IconGrid`, `SYMBOLS` in `engine/display/icons.py`). Menu pages share the same slots (`IconGrid.slot(row, column)`).
- **Menu at the bottom.** On icon pages with a scene (home, care, village, shop, plot detail) the grid puts the menu in the bottom row; the pasture, animal, pet and flower detail pages do the same by hand. The double divider is fixed at rows 26 and 27 (two touching lines, two lowered rows below the scene and one above the frames).
- **No outermost outlines.** The room walls and floor, the pasture fence and the plot-detail frame around the whole scene are gone.
- **Engraved furniture again** in the home and the shop (see the rule above).
- **Roads** in the village are two lines, 3 pins wide in total; the arrows sit at the road ends.
- **Exits** in the mine and at the lake: a doorway arrow in the bottom-left corner (`mine_exit`, `fishing_exit`); no rock and no lake edge comes within two pins of it.
- **Calmer animals.** Pets and pasture animals step much less often while the pointer (the hand) is on them or within two pins (`hand_on()` in `game/pets` and `game/pasture`).
- **Fewer pins** on the home flower pot.
- The care page's Back icon had no symbol (`nav_left`); it now shows the left arrow.

User test 2 (`usertest/usertest2/`) compares the menu position and engraved vs outlined furniture, three icon frame styles and five inventory layouts. It also records per-minigame recognition, clear time and satisfaction.

### Learning support: the Guide

A map scene may be easier to experience than a row of icons, but it needs more learning. Tactile pictures are named poorly without context. Across studies, raised-line pictures are named correctly about 42 % of the time on average (range 9–85 %) [5, citing Picard & Lebaz 2012]. Knowing the category, or hearing a description first, raises accuracy: from 51.6 % to 70.7 % in [5]; see also [8]. In TactIcons, "learnable" icons were remembered after a single exposure to the key [3]. Game accessibility guidance asks for a tutorial that can be replayed at any time and a way to practise without failing [10, 11]. The game therefore adds:

- **Guide** (`game/guide/`). It opens from the Guide button at the top left of the F1 map and has six topics: *Touch and listen*, *Select*, *Sweep tasks*, *Keys*, *Screen layout* and *Symbol key*. Touching a topic speaks its name; selecting it reads the explanation. It costs no time, gold or items and can be repeated at any time.
- **Symbol key.** Five pages of four symbols each (*things you grow and find*, *tools and trade*, *places and people*, *signs*, *animals*), so every page stays within the five-symbol limit. Selecting an animal opens the **animal gallery**: the same large drawing used in the game with a spoken description of what to feel for; Right shows the next animal. Touching a symbol speaks its name; selecting it describes its shape and where it is used. Left and Right turn pages.
- Rowan's tutorial quests in the village still teach the activities themselves. The guide teaches how to read the pad.

**Are the animal drawings (cat, dog, chicken, sheep) recognizable?** Probably not by touch alone. Raised-line pictures of familiar objects are identified poorly, and congenitally blind readers do worse [6]. Category information improves identification [8]. Blind participants matched pictures far more accurately than they named them [8]. No study of animal recognition on the Dot Pad itself was found. The game therefore never relies on recognition:
- every animal speaks its name and state on hover;
- the large drawings are full-body side views with the proportions of the team's original drawings and the features that tell the species apart exaggerated (cat: tall pointed ears, upright curling tail; dog: long snout, drooping ear, thick legs, short tail), solid limbs, an outlined body with a line texture to stroke, and an empty head outline;
- the small 7 × 5 icons only need to be told apart from each other on one page;
- the animal gallery in the guide lets the player feel each drawing with its name before meeting it in play. Even with a category cue, recognition stays around 31–52 % [17, 18], so speech remains the main channel.

Before changing the drawings, test them with at least three novice and three congenitally blind readers [3].

### Earlier tactile graphics revisions

Engine changes were approved by the owner and stay within the existing hover-based point-and-click design.

| Area | Change |
|---|---|
| `engine/display/tactile.py` (new) | Rules and checker: `MIN_GAP`, `MAX_SOLID_SIDE`, `MAX_FILL_RATIO`, `MAX_SYMBOLS_PER_PAGE`, `outline_rows()`, `audit()` |
| `engine/tools/tactile_audit.py` (new) | Renders the main pages (home, village, shop, map, mine, farm, inventory, pets, pasture, guide and others) and lists rule violations; `--show` prints the dots |
| `engine/tests/python/display/test_tactile_rules.py` (new) | Every audited page passes; vocabulary size and symbol size; aliases; the Tools counter symbol |
| `engine/display/icons.py` | 23 symbol names reduced to 14 outline-style symbols (`SYMBOLS`) plus aliases (`SYMBOL_ALIASES`, `SymbolTable`). An unknown kind shows the frame alone instead of a solid block |
| `engine/core/render.py` | `draw_room()`, shared by the home and shop scenes: walls open two pins around the doorway arrows |
| `engine/core/petting.py` | `next_feedback_id()`: petting sound IDs are unique (bug fix below) |
| `engine/display/keypad.py` | Uses the empty frame instead of the removed solid `material` block |
| `engine/web/game.html` | Loads `game/guide/client.js` |
| `game/__init__.py` | `guide` added at the end of `ENABLED` |
| `game/guide/` (new) | Guide topics and symbol key. Adds no engine attribute (the key page number is part of the page id), so the save format is unchanged |
| `game/minimap/` | New slot `minimap.objects` (holds the Guide button). Paths stop one pin short of nodes. The current node is an outline with a 3 × 3 centre mark |
| `game/home/`, `game/shop/`, `game/village/` | Scenes redrawn as outlines. Doorway and road-end arrows are clear of walls and road edges; road edges stop before the shop; decorative centre lines removed |
| `game/pets/`, `game/pasture/` | Large animal drawings shown with a lowered interior (replaced in the second round, below) |
| `game/farming/` | The growth fill and the growth gauge use a line texture instead of solid blocks |

Second round (owner feedback after the first update):

| Area | Change |
|---|---|
| `game/pets/` | **Bug fix:** the home Care page drew the doorway arrows but had no arrow objects, so Left/Right answered "Cannot go left/right"; they now travel to the farm and the village like on the home page. New `shapes.py`: cat and dog redrawn from simple shapes so the species differ in ears, snout, legs and tail in every pose; new 7 × 5 icons (cat: ear points and raised tail; dog: snout and floppy ear); the large drawing has solid limbs and a fur texture |
| `game/farming/`, `game/pasture/` | Tactile exits at both ends of the farm (left: pasture, right: home; now at the home page's doorway rows) and on the pasture's east fence (to the farm), selectable and spoken, one lowered pin clear of the plots and fence |
| `game/mining/` | Rolled back to the original filled rocks with damage patterns (owner decision) |
| `game/pasture/` | The original filled fleece was later replaced with a [checkerboard](#graphic-changes). The chicken and shorn sheep gained solid legs and a textured body. |
| `engine/display/icons.py` | `person` joined into one shape (head, neck, shoulders); `bag` is now an open basket so it differs in structure from the coin and page next to it; `fish` without a separate eye pin and `pot` without separate steam dots, so each is one shape |
| `game/village/`, `game/shop/` | Rowan and the shopkeeper drawn as one connected figure |
| `engine/display/tactile.py` | `fur_rows()`, `close_gaps()`, and the `filled_by_design` exemption in `audit()` |
| `game/guide/` | Fifth symbol-key page, *Animals*, and an animal gallery (`guide_animal_cat` … `guide_animal_sheep`): selecting an animal shows the same large drawing used in the game, with a spoken description of what to feel for. Practice with tactile pictures roughly doubled recognition (41.7 % for regular vs 21.2 % for rare users) [17] |

Third round (owner feedback: symbols still touched walls; the cat looked odd):

| Area | Change |
|---|---|
| `engine/display/tactile.py` | `SymbolTrace`: records which drawing raised each pin, so a symbol touching its own frame is caught. `fur_rows()` rewritten: one-pin outline, lowered channel, horizontal line texture, no isolated pins, optional `mask` |
| `engine/tools/tactile_audit.py` | Checks every registered page plus minigame, harvest, cooking, egg-collecting, shearing and flower states; `--png DIR` saves pictures for a visual dot review |
| `game/shop/` | Counters are 12 pins wide (the 7-pin bag had no gap on one side). The Prize draw icon is a 7 × 5 starburst (the 7 × 7 wheel touched its frame) |
| `game/farming/` | Growth gauge one row lower (it touched the divider) |
| `game/flowers/` | The pot is an outline (it was a 21 × 6 solid block); the blossom is drawn as part of its stem |
| `game/cooking/` | Path pins around the start and resume markers are lowered (the marker sat on the path) |
| `game/pets/` | Cat and dog redrawn with the proportions of the team's original drawings. The second-round cat had a longer neck and a smaller body; that came from building it out of shapes, not from any source. Texture only on the body (`shapes.TEXTURE`, `shapes.drawing()`) |
| `engine/tests/python/display/test_tactile_rules.py` | Trace test (a symbol touching its own frame), no isolated pins in animal drawings |

Bugs fixed:

- **The shop's Tools button showed the General goods symbol.** `shop_tools_choice` had `choice: "buy"`. It is now `"tools"` and shows the tool symbol, and the Tools counter in the shop scene shows a tool instead of a second bag.
- **Petting sounds could be skipped on Windows.** Feedback IDs came from `time.monotonic_ns()`, which repeats within its tick of about 15 ms. A second completion could reuse the first ID, and the browser would then not play it. IDs now include a counter.
- **Stale tests.** Pasture and research tests expected old prices (egg 70, feed 30, shelter wool 2 and 4). The configuration had already been changed to egg 50, feed 80 and wool 3 and 6. The tests now follow the configuration; the game rules were not changed.

### References for the tactile design

**[V]** means the item was read on its source page. **[S]** means it is known only from search results or secondary sources; check [S] items before citing them in a paper.

1. Braille Authority of North America (2010). *Guidelines and Standards for Tactile Graphics, 2010*. Web manual: https://www.brailleauthority.org/tg/web-manual/tgmanual.html (sections cited above) **[V]**. A 2022 PDF edition is on the same site; its section numbers were not re-checked. Korean translation: 국립장애인도서관 (2015) **[S]**.
2. Holloway, L., Marriott, K., & Butler, M. (2018). Accessible Maps for the Blind: Comparing 3D Printed Models with Tactile Graphics. *CHI '18* **[S]**.
3. Holloway, L., Butler, M., & Marriott, K. (2023). TactIcons: Designing 3D Printed Map Icons for People who are Blind or have Low Vision. *CHI '23*. https://doi.org/10.1145/3544548.3581359 **[V]**
4. Holloway, L., et al. (2022). Animations at Your Fingertips: Using a Refreshable Tactile Display to Convey Motion Graphics for People who are Blind or have Low Vision. *ASSETS '22*. https://doi.org/10.1145/3517428.3544797 **[S]**. A 60 × 40 refreshable display needs much more simplification than paper graphics.
5. Vinter, A., Orlandi, O., & Morgan, P. (2020). Identification of Textured Tactile Pictures in Visually Impaired and Blindfolded Sighted Children. *Frontiers in Psychology*, 11, 345. https://doi.org/10.3389/fpsyg.2020.00345 **[V]**
6. Lederman, S. J., Klatzky, R. L., Chataway, C., & Summers, C. D. (1990). Visual mediation and the haptic recognition of two-dimensional pictures of common objects. *Perception & Psychophysics*, 47, 54–64 **[S]**.
7. Reinders, S., et al. (2024). When Refreshable Tactile Displays Meet Conversational Agents. *IEEE TVCG* (VIS 2024). https://doi.org/10.1109/TVCG.2024.3456358 **[V, abstract only]**
8. Heller, M. A., Calcaterra, J. A., Burson, L. L., & Tyler, L. A. (1996). Tactual picture identification by blind and sighted people: Effects of providing categorical information. *Perception & Psychophysics* **[S]**. Heller (2002) on matching versus naming **[S]**.
9. Zeng, L., & Weber, G. (2016). Exploration of Location-Aware You-Are-Here Maps on a Pin-Matrix Display. *IEEE Transactions on Human-Machine Systems*, 46(1), 88–100 **[S]**. Zeng, L., Miao, M., & Weber, G. (2015). Interactive audio-haptic map explorer on a tactile display. *Interacting with Computers*, 27(4), 413–429. https://doi.org/10.1093/iwc/iwu006 **[S]**. Both use map symbols with audio on a pin-matrix display; the full texts were not read.
10. Yuan, B., Folmer, E., & Harris, F. C. (2011). Game accessibility: a survey. *Universal Access in the Information Society*, 10(1), 81–100. https://doi.org/10.1007/s10209-010-0189-5 **[S]**
11. Game Accessibility Guidelines, https://gameaccessibilityguidelines.com/ (practice without failing; reminders of controls and objectives) **[S]**.
12. Bhatnagar, T., et al. (2023). Pixelated Interactions: Exploring Pixel Art for Graphical Primitives on a Tactile Display. *DIS '23*. arXiv:2305.19444 **[V, abstract only]**. Eight tactile readers found pixel-art shapes on a pin array clear. Full text: [14].
13. Prescher, D., Bornschein, J., & Weber, G. (2017). Consistency of a Tactile Pattern Set. *ACM TACCESS*. https://doi.org/10.1145/3053723 **[S]**. Bornschein, J., et al. (2018). Comparing Computer-Based Drawing Methods for Blind People with Real-Time Tactile Feedback. *CHI '18*. https://doi.org/10.1145/3173574.3173689 **[S]**. Background on area patterns and drawing on pin-matrix displays, for future textures and editors.

14. Bhatnagar, T., Upadhyay, V., Sharma, A., Rao, P. V. M., Miodownik, M., Marquardt, N., & Holloway, C. (2023). Pixelated Interactions: Exploring Pixel Art for Graphical Primitives on a Tactile Display. *DIS '23*. arXiv:2305.19444 **[V, full text]**; DOI 10.1145/3563657.3596044 (from the repository record, not checked on a resolver). 27 × 27 pin display, eight blind adults; guidelines G1–G6; reviews pin-display studies by Bellik & Clavel, Velázquez, Bornschein et al. and Wijntjes et al.
15. Gill, J. M., & James, G. A. (1973). A study on the discriminability of tactual point symbols. *AFB Research Bulletin*, 26, 19–34. https://www.duxburysystems.org/downloads/library/history/afb_rb_26_1973.pdf **[V]**. Cites Nolan & Morris (1971) for the test criteria and Jansson (1972) for the confusable classes.
16. Prescher, D. (2016). *Taktile Interaktion auf flächigen Brailledisplays*. PhD thesis, TU Dresden, §7.3.2 and appendix F **[V]**; published as Prescher, D., Bornschein, J., & Weber, G. (2017). Consistency of a Tactile Pattern Set. *ACM TACCESS*, 10(2), 7. https://doi.org/10.1145/3053723 **[S]**.
17. Theurel, A., Witt, A., Claudet, P., Hatwell, Y., & Gentaz, E. (2013). Tactile picture recognition by early blind children: The effect of illustration technique. *Journal of Experimental Psychology: Applied*, 19(3), 233–240. https://doi.org/10.1037/a0034255 **[V]**
18. Picard, D., Albaret, J.-M., & Mazella, A. (2014). Haptic identification of raised-line drawings when categorical information is given. *Psicológica*, 35, 277–290 **[V]**. With a category cue, visually impaired children named 51.9 % of drawings (blindfolded sighted children 37.5 %).
19. Connor, C. E., Hsiao, S. S., Phillips, J. R., & Johnson, K. O. (1990). Tactile roughness: neural codes that account for psychophysical magnitude estimates. *Journal of Neuroscience*, 10(12), 3823–3836. https://doi.org/10.1523/JNEUROSCI.10-12-03823.1990 **[S]**. Perceived roughness of raised dots peaks near 3 mm spacing, so a 2.5 mm pin grid feels rough.
20. O'Modhrain, S., Giudice, N. A., Gardner, J. A., & Legge, G. E. (2015). Designing Media for Visually-Impaired Users of Refreshable Touch Displays. *IEEE Transactions on Haptics*, 8(3), 248–257. https://doi.org/10.1109/TOH.2015.2466231 **[S]** (full text not read).

21. Mascle, C. (2020). *Le livre tactile illustré : influence de la technique d'illustration sur la reconnaissance des images*. PhD thesis, Université Toulouse 2 Jean Jaurès. Repository PDF: https://dante.univ-tlse2.fr/files/original/2115ecdc02a126b329722093a1e11088f420fae1.pdf **[V, via text extraction]**. Study 3: 5 × 5 tactile pictograms (cat, bird, sheep and others), each keeping one identifying feature; line versions 88.0 % vs dot versions 62.6–64.8 % (cat: 75.0 % vs 50.0 / 42.8 %); in dot versions filled shapes beat outlines. Related article: *Tactile perception of line and dotted pictograms by sighted and blind people*, https://isidore.science/document/10670/1.223f20794ea2ceb76f66b394e408af46fdb5ef68 **[S]** (dot pictograms need fewer dots and no curves).
22. Kalia, A., Hopkins, R., Jin, D., Yazzolino, L., Verma, S., Merabet, L., Phillips, F., & Sinha, P. (2014). Perception of tactile graphics: embossings versus cutouts. *Multisensory Research*, 27(2), 111–125. https://pmc.ncbi.nlm.nih.gov/articles/PMC5757243 **[V]**. Cutout silhouettes were recognised more often than raised-line drawings; a textured background did not help in pilot data.
23. American Printing House for the Blind. *Best Practices and Standards for Creating Monarch Tactile Graphics* (reference document for the Monarch pin display, about 10 dpi). https://louis.aph.org/documents/Best-Practices-Monarch-Reference.docx **[V]**. "The larger the details of a texture, the better"; at least 3/16 inch between texture lines and 1/8 inch of blank space between elements.
24. Build a Better Book, University of Colorado Boulder. Tactile picture book project and guidance: https://www.colorado.edu/project/bbb/creating-tactile-graphics **[S]**. Show all animals in the same view; highlight one identifying part rather than the whole furry body.
25. Thompson, L. J., Chronicle, E. P., & Collins, A. F. (2003). The role of pictorial convention in haptic picture perception. *Perception*, 32(7), 887–893. https://doi.org/10.1068/p5020 **[S]**. Thompson, L. J., Chronicle, E. P., & Collins, A. F. (2006). Enhancing 2-D tactile picture design from knowledge of 3-D haptic object recognition. *European Psychologist*, 11(2), 110–118. https://doi.org/10.1027/1016-9040.11.2.110 **[S]**. Uniformly textured pictures were identified better than line drawings.

Pin-display studies cited through others: Bellik & Clavel (2017; 60 × 60 pins, empty outlines best) and Velázquez et al. (2008; filled shapes confused) are known from [14] and [21] only **[S]**.

Existing Dot Pad games: Dot Vision (SmileShark with Dot Inc., 2024) is a set of arcade-style Dot Pad games known only from press coverage **[S]**; no evaluated game on any pin display was found, so this game's rules rest on the symbol, picture and texture studies above.

**Test criteria for user testing.** To cut testing to a pass/fail check, use the Nolan & Morris criteria quoted in [15]: a symbol passes when its average confusion with the other symbols is at most 5 % and its confusion with any single symbol at most 10 %. Test the symbols that share a page (the per-page limit keeps that at five or fewer), and test the animal drawings by naming with the category given, as in [18].

No peer-reviewed study of icon or shape recognition on the Dot Pad itself was found, and no Korean national tactile-graphics standard with spacing figures was found. Open questions for user testing:
- large outlines versus large solid shapes on single-height pins;
- whether one lowered pin (about 2.5 mm) is enough, or two are needed;
- how well thin outlines hold up when a finger presses the pins down.

## Graphic changes

| Screen | Changes |
|---|---|
| Home, village and shop | Two horizontal lines separate the scene above from the menu below. Furniture and the shop building use raised shapes with recessed details. A one-pin gap separates the two lines of each village road. |
| Farm and pasture | Both farm exits and the east pasture exit line up with the home doorways. Plot width shrank from 15 to 13 pins to leave space around the arrows. |
| Inventory and menus | Four tabs sit above two rows of four 13×13-pin cells on the F2 screen. The comparison layout uses two rows of three 19×13-pin cells. Inventory and menu grids draw lines between cells by default. |
| Animals and shearing | The standing cat has a flat back without a single protruding pin. Small sheep drawings have single-pin gaps. The sheep detail and shearing screens use a checkerboard of 2×2-pin blocks. |
| Lower braille line | USB and Bluetooth both send the lower 20 cells in braille dot order. |

See the [configuration reference](#configuration-reference) for inventory layouts, frames and symbol sizes, and the [tactile design rules](#tactile-design-rules) for the rationale.

## User tests

The `usertest/` tools compare tactile screens and collect responses separately from the game.

| Folder | Evaluation |
|---|---|
| [`usertest1/`](usertest/usertest1/README.md) | Home, village and icons before and after the tactile redesign, with rating questions and a count of distinct icon types. |
| [`usertest2/`](usertest/usertest2/README.md) | Four combinations of menu position and furniture style, three icon frames, five inventory layouts, and minigame recognition, completion time and satisfaction. |
| [`usertest3/`](usertest/usertest3/README.md) | Two versions of the roads between scenes, six inventory frame styles and a comparison of four versus three columns in two rows. The [session configuration](usertest/usertest3/config.js) sets the versions and questions. |

1. Activate the game environment and run `python usertest/server.py` from the repository root. On Windows you can also open `usertest/start-compare.bat`.
2. Open the [test selector](http://localhost:8013/) in Chrome or Edge, choose a round and enter a participant ID. For round 3, select **이 참가자로 시작** (Start with this participant).
3. Answers are stored in the current browser. Choose sections with **CSV 포함** (Include in CSV) and select **결과 CSV 저장** (Export results as CSV). The file includes answers from all participants who responded to the selected items.

The `usertest-v1-v2-final` tag preserves the reference data for rounds 1 and 2. Add new comparisons to round 3 following the [user test instructions](usertest/README.md).

## Folders

| Folder | What is in it |
|---|---|
| `engine/` | Shared code: server, engine core, Dot Pad display, saves, speech, browser player (audio, keys, pad), Visual Companion, configuration, launcher and installer logic, camera tracking, dev tools and shared tests. See [engine/README.md](engine/README.md). |
| `game/` | One folder per feature (cook, cooking, farming, fishing, flowers, guide, harvest, home, inventory, minimap, mining, npc, pasture, pets, research, roulette, seafood, shop, village) with code, sounds, images and tests as needed. See [game/README.md](game/README.md). |
| `START_WINDOWS.bat`, `START_LINUX.sh` | Thin wrappers that call `launcher/start.py`. |
| `hand-input-backend/`, `launcher/` | Hand tracking, camera setup and calibration, the game bridge and Windows/Linux launch instructions. |
| `usertest/` | Evaluation pages for rounds 1–3, reference screen versions, CSV export and checks. |
| `demo/` | Shared demo and test save `cheat_save.json` and the scripts that put it in Save 1. See [demo/README.md](demo/README.md). |
| `.audio/`, `saves/` | Created when you install and play, not committed: voices, speech cache and audio reports; saved games. Voices and cache from older versions (`models/`, `.cache/`, `output/`) are moved into `.audio/` automatically. |

## System structure

The FastAPI server owns game state and validates actions. The browser sends pointer and key events, then receives dot matrices, public state, speech and sound events. USB, Bluetooth, mouse, keyboard and camera input feed the same game input path. The companion receives public state and never sends gameplay commands.

### Shared engine

| Path | Responsibility |
|---|---|
| `engine/server/main.py`, `engine/server/` | FastAPI app; game/static pages, state, input, command, visual-tick and speech routes |
| `engine/core/engine.py`, `registry.py`, `order.py` | One game instance; feature registration and event order |
| `engine/core/input.py`, `state.py`, `render.py` | Input dispatch, shared resource/page helpers, response and drawing coordination |
| `engine/core/time.py`, `effects.py` | Activity time, sleep, lower panel, food modifiers |
| `engine/display/icons.py`, `keypad.py`, `dotpad.py`, `tactile.py` | Three-row/four-column icon slots, the shared symbol vocabulary, frames, navigation, dot drawing and the tactile design rules |
| `engine/services/saves.py` | File slots, serialization and older-save compatibility |
| `engine/services/speech.py`, `speech_queue.py`, `audio_files.py` | Piper synthesis, cache, prioritized requests and runtime audio storage |
| `engine/spectator/state.py` | Public scene and object data for the companion |
| `engine/config/` | Rules, NPC dialogue, speech profiles and camera configuration |
| `engine/launcher/` | Installation, diagnostics, optional SDK preparation and server launch |
| `engine/tools/`, `engine/tests/` | Voice preparation, audio diagnostics and shared tests |

### Game features

Each folder's README documents its pages, actions, state, events, configuration and tests. Most behavior is in `feature.py`; farming additionally separates care, drawing and trading code.

| Folder under `game/` | Responsibility |
|---|---|
| `home/`, `minimap/` | Home facilities, location nodes and travel selection |
| `guide/` | Replayable tutorial and symbol key, opened from the F1 map |
| `farming/`, `harvest/` | Plot state, planting, water/fertilizer activities, growth and harvest |
| `cooking/`, `seafood/` | Recipes, ingredient selection, paths and fish-dish variants |
| `mining/`, `fishing/` | Rocks, catches, tool wear and resource prices |
| `flowers/` | Pot interaction, daily plant state, bloom contribution, seed selection and nutrients |
| `pets/` | Adoption, names, slots, care, health, gifts, movement and animal dots |
| `roulette/` | Weighted rewards, the five-draw queue, special items and gold tool upgrades |
| `inventory/`, `shop/` | Item lists, pagination and transactions |
| `research/` | Upgrade costs, levels, plot expansion and animal-shelter research |
| `pasture/` | Animal ownership, movement, feed, hidden petting, production, escape and collection |
| `cook/` | Shared ingredient access for eggs and the existing cooking system |
| `village/`, `npc/` | Village, tutorial progression, submission, weekly prices, dialogue and reactions |

Features register with `engine/core/registry.py`; `game/__init__.py` selects the enabled features. They contribute items and drawings through slots and react through events. Save compatibility depends on existing engine attribute names: renaming one can change the save format.

### Browser, pad and hand tracking

| Path | Responsibility |
|---|---|
| `engine/web/game.html` | Simulator page and controls |
| `engine/web/core/game.js` | Pointer queue, state drawing, detail mode, speech/audio dispatch and companion updates |
| `engine/web/core/pages.js`, `game/<feature>/client.js` | Feature-specific browser text and hooks |
| `engine/web/core/game-keys.js` | F-key/arrow handling and F3 hold detection |
| `engine/web/core/game-audio.js`, `game-speech.js` | Effects/music/spatial playback and server speech playback |
| `engine/web/core/pad/hardware.mjs` | USB Web Serial, pad buttons and tracking WebSocket client |
| `engine/web/core/pad/bluetooth-pad.mjs` | Optional Dot Inc. Bluetooth SDK connection |
| `hand-input-backend/` | Camera tracking, calibration and the game bridge used by the combined launcher |
| `engine/tracking/` | Built-in tracking and preview tools that can run separately |

In Chrome or Edge, open **Physical pad and hand tracking** in the game. Select **Connect USB pad** or **Connect Bluetooth pad**, then choose the Dot Pad in the device picker. Pad output and hand tracking connect separately.

The repository includes Dot Inc.’s Bluetooth SDK 3.0.3 in `engine/web/core/pad/vendor/`. If the files are missing or damaged, run `python engine/launcher/prepare_pad.py` in the game environment. USB works without the SDK. Serve HTML through the application. After web changes, hard-refresh and reopen the companion.

### Camera hand tracking

The Dot Pad raises pins and sends button input. A camera uses four ArUco markers to calibrate the 60×40 dot area and MediaPipe to map the index fingertip to the game pointer.

1. Mount the camera directly above the pad. Place markers 0 and 1 at the top left and top right of the camera view, and 2 and 3 at the bottom left and bottom right. Keep all four markers in the same orientation.
2. Run the combined launcher on Windows or Linux. Check the feed in [camera settings](http://127.0.0.1:8766/). The camera starts automatically. If stopped, select **카메라 시작** (Start camera).
3. After marker calibration, select **배열 영역 설정** (Set array area). Click the centres of the four corner dots of the 60×40 array in order, **top left → top right → bottom right → bottom left**. Exclude the casing and braille line. Select **저장** (Save).
4. Use **추적 손** (Tracked hand) to switch between the right hand (default) and the left. The game's **Physical pad and hand tracking → Tracking camera** selector also lets you switch cameras. Named cameras are saved for the next launch. A connected phone camera may take priority.
5. The game tries to connect to `ws://127.0.0.1:8765` when frames arrive. Select **Connect hand tracking** to reconnect. Point with the index finger to enter the same detail mode as Shift. F4 or Space selects once. The on-screen **Press** button holds the input down until you select **Release**.

The tracker holds the last position for up to 0.3 seconds by default if the fingertip briefly disappears. When coordinates become invalid, the game releases any held input and exits detail mode. The camera estimates position and pose. It cannot detect physical contact or clicks.

[Markers and hand tracking](hand-input-backend/README.md) · [Webcams and phone cameras (Korean)](launcher/WINDOWS_GUIDE_KO.md)

### Visual Companion and images

Select **Open visual display** to open the read-only window and keep the game tab open. It follows places, selections, activity progress, catches, dialogue, plant stages and time of day. Each plot and mine rock corresponds to its game object. Inventory and shop cards use the same page contents as the tactile view.

| Under `engine/web/spectator/` | Responsibility |
|---|---|
| `standalone.html`, `boot.js` | Window entry and startup integration |
| `display.js` | Existing bundle on the game page; the separate window loads `viewer.js` |
| `viewer.js`, `model.mjs`, `viewer.css` | Scene drawing, state-to-layout mapping and interface styles |
| `visual-assets.json` | Backgrounds, facilities, items and sprite rectangles |
| `scene-objects.json` | Facility positions, sizes and order |
| `assets/` | Shared atlases; feature art also lives in `game/<feature>/assets/` |

The home scene shows the active pet and its name. The shop shows the prize wheel beside the shopkeeper. The pet detail view shows a larger image of the pet and its care controls.

Backgrounds, facilities and item registrations are separate so existing art can be reused. Unknown pages fall back to the dot view; an item without art uses a name card. Keep existing atlases when adding assets. **Do not regenerate or edit `display.js` under the current repository rules:** it contains hand edits not yet reconciled with the source files (follow-up F5). The older instruction to rebuild it with `build_display.py` no longer applies.

### Audio and speech

`GameAudio` plays music, work loops, rewards, one-shots and synthetic cues. Shared recordings are in `engine/web/audio/`; feature recordings are in `game/<feature>/audio/`. `GameSpeech` plays server-generated speech through a separate gain. TTS and ordinary nonspatial cues remain nonspatial.

| Sound | Use |
|---|---|
| `background-basic`, `background-minigame`, `background-shop` | Music groups; no restart within the same group |
| `water`, `soil`, `crop`, `cut`, `cook` | Work sounds; independent of success feedback |
| `correct` | Target progress and ordinary reward |
| `step`, `door`, `coin` | Travel, shop entry, trading/paid research |
| `pickaxe`, `break`, `destroy`, `shine` | Hit, broken rock, broken tool and rare reward |
| `splash` | Fish catch, synchronized with shine for rare catches |
| `sleep` | One-shot that continues across the morning transition |
| `dog_healthy`, `cat_healthy`, `*_main`, `*_routine` | Healthy pets use `*_healthy`. Sick pets use `*_main` for interactions and `*_routine` for periodic calls. |
| `feed`, `brush` | Normal/special feed and petting, independent of animal calls |
| `roulette` | Prize draw; result speech follows the sound start by at least one second |
| Synthetic cues and target beacons | Selection, errors, progress and optional directional target guidance |

Task spatial sound places the pointer relative to the pad centre. Fishing places the hidden target relative to the pointer. Target beacons are a separate guide to remaining farm/mine targets and can be disabled with **Target cues**. Shop entry and trading remain nonspatial; travel uses the pressed direction. Current task routing uses `dry_gain: 0`, avoiding a centred copy that can weaken direction. Repeat presses do not add another copy over an active work loop, and structured sound events suppress overlapping legacy feedback. These controls do not make every sound spatial.

Speech uses fixed English Piper models, not the browser's operating-system voice. The system guide uses `en_US-hfc_female-medium`; Rowan uses `en_US-hfc_male-medium` (the internal profile key is still `shopkeeper`). Models, cached WAVs and reports are in `.audio/voices/`, `.audio/cache/` and `.audio/reports/`. **Test guide**, **Test Rowan**, **Replay**, speech stop/on/off, rate and volume controls are available. Speech volume defaults to 85% and is separate from music/effects.

Action results and dialogue take priority over hover text. Requests carry client and sequence information so stale replies do not replace newer speech. New NPC dialogue replaces old dialogue; ordinary hover does not interrupt it. Leaving the window silences playback and discards late replies. On return, current music and lake sound can resume without replaying old speech. Speech can lower background music and selected effects; fishing exploration retains its configured gain.

Initial prompts and visible page text are synthesized and decoded in the background at low priority to reduce first-play delay. Prepared speech is reused; new text or an unprepared voice model still needs synthesis time. Prize-draw results retain the existing speech priority and cancellation behavior.

### Configuration reference

Edit **`engine/config/game.json`**, not the former root `game_config.json`, then restart the server. Values below describe this checkout. Ticks are game time, `_ms` values milliseconds, coordinates dots, and probabilities normally 0–1. Audio gains are linear multipliers and can exceed 1; they are not slider percentages. The following numeric chances are developer settings, not player-facing dialogue.

| Path in `game.json` | What it changes / current value |
|---|---|
| `game.start_day`, `resources` | Starting day (1), gold, fertilizer, seeds and crops |
| `time.total_cells`, `time.action_costs` | Day length (20), per-action costs listed above |
| `seeds.<id>.growth_days`, `.yield`, `.seed_price`, `.crop_price`, `.seed_return_chance` | Growth, yield, prices and baseline seed recovery (0.1) |
| `fertilizer.growth_day_bonus`, `shop.fertilizer_price` | Immediate growth bonus (1 day); fertilizer reference price (12) retained for tool pricing, not direct fertilizer sales |
| `research.seed_return` | Gold `[30,60]`, copper `[3,6]`, recovery `[0.3,0.6]`, maximum level 2 |
| `research.field_expansion` | Initial 2 plots; gold `[40,60,100,150]`, stone `[5,10,15,20]` |
| `research.mineral_luck` | Gold `[100,200]`, iron `[3,6]`; diamond weight +1 and double-drop chance +0.15 per level |
| `research.animal_shelter` | Maximum level 2; gold `[150,250]`, wool `[3,6]`, independent per-product bonus chances `[0.15,0.30]` |
| `recipes.<id>` | Ingredients, effects, duration, sale price and `gesture_steps`; hidden quest recipes stay out of kitchen lists |
| `recipes.<id>.allowed_fish`, `.quality_effects` | Fish eligibility; grill multipliers 1.5/2/3, stew 1.25/1.5/1.8 for 3/4/5 sales, frying double chance 0.3/0.6 |
| `cooking_methods.gestures` | Shared fish-cleaning, grilling, stirring and frying paths and tolerances |
| `care_minigame` | Watering and fertilizing each have eight targets and a tolerance of four pins. All targets are required. The game ignores `success_ratio`. |
| `harvest_minigame` | Target count (6) and positions; all required. Collection tolerance is fixed at 3.5 in code |
| `interaction.feedback` | Disappearance delay 200 ms; visual refresh 100 ms (minimum 50) |
| `interaction.cooking` | Resume marker delay 400 ms; stir scale 1.6, clipped to the display |
| `interaction.inventory.grid` | Up to eight items per page with the default `2x4` grid or six with `2x3`. The grid limits capacity even when `items_per_page` is 12. |
| `interaction.inventory.frame_style`, `.symbol_set` | Defaults to `lattice` and `big`. For `double_side` on the `2x4` grid, choose `narrow` or `small` symbols. |
| `interaction.icons.frame_style` | Menu icon grids outside the inventory use `lattice` by default. |
| `interaction.sleep.blackout_ms` | Sleep blackout: 2000 ms |
| `mine.daily_rock_limit`, `.rock_width`, `.rock_height`, `.rock_gap` | 7 rocks (also capped in code), size 10×10, gap 5 |
| `mine.hits_to_break`, `.pickaxe_price_multiplier`, `.pickaxe_safe_hits`, `.pickaxe_break_increment` | 3 hits; 5× fertilizer price; safe threshold 9; break increase 0.05 |
| `mine.loot_weights` | Diamond / iron / copper / stone weights: 1 / 15 / 34 / 50 |
| `mine.mineral_sell_multipliers`, `.mineral_sell_price_bonus`, `.mineral_buy_multiplier` | Crop-based mineral pricing; +3 gold; buy at 2× sale price |
| `fishing.rod_price`, `.rod_safe_catches`, `.rod_break_increment` | 100 gold; 4 safe successful catches; then +0.1 per success |
| `fishing.near_radius`, `.middle_area_fraction` | Near radius 4; middle circle area 1/6 of the display |
| `fishing.zone_weights` | Miss/low/medium/high: far 30/40/20/10, middle 10/30/40/20, near 10/20/30/40 |
| `fishing.fish`, `.fish_sell_prices` | Species, internal grades, base prices 24/27/36 |
| `pasture.animals.<id>` | Animal purchase/product prices, `wait_days`, `wait_weights`, egg `double_egg_chance` (0.2) and `ready_capacity` (3), wool `yield_range` ([2,5]) |
| `pasture.feed_price`, `.pet_seconds` | Shared feed costs 80 gold at base price. Two seconds of petting earn affection once per day. |
| `pasture.escape_grace_days`, `.escape_increment` | Affection-tier grace periods `[1,2,3]`; daily escape chance is excess unfed days × 0.1, clamped to 0–1 |
| `pasture.move_interval_seconds`, `.flip_interval_multipliers`, `.breath_seconds` | Movement every 3–5 seconds; independent flips after 3–5 times a sampled interval; breathing step 1.5 seconds |
| `pasture.shear_radius`, `.shear_success_ratio` | Eraser radius 5.5 dots; complete at 75% of fleece dots removed |
| `pasture.audio` | Routine interval/gain, main-call gain and morning-call delay |
| `time.action_costs.animal_collect`, `recipes.fried_egg` | Collection costs 3 ticks; egg-and-carrot recipe with one-use research discount |
| `flowers.species`, `.watering_seconds`, `.contact_gap_seconds` | Morning glory, sunflower and orchid; 3 seconds contact; maximum sample gap 0.5 seconds. Legacy `seed_price` is not used for direct sales |
| `flowers.sprout_days`, `.stem_days`, `.bloom_cycle_days` | 2 watered days per early stage; 3-day bloom-age cycles |
| `flowers.bloom_wilt_increment`, `.dry_wilt_increment`, `.harvest_bonus` | Hidden wilt increments 0.1 per bloom cycle and 0.3 per dry day; blooming crop bonus +1 |
| `pets.max_pets`, `.names`, `.pitch_values` | Up to 12 pets, 12 names per species, pitches `[0.88,1.04,0.96,1.12,0.92,1.08]` |
| `pets.pet_seconds`, `.contact_gap_seconds`, `.pet_points`, `.feed_points`, `.treat_points` | Petting 2 seconds, sample gap 0.5 seconds; affection gains 10 / 5 / 60 |
| `pets.hungry_days`, `.sick_after_days`, `.neglect_points` | Hungry after 2 unfed days, sick after 4; affection loss 10 on hungry days |
| `pets.gift_chances`, `.trusted_harvest_bonus` | Gift chances by tier `[0,0.15,0.30]`; trusted-pet crop bonus 1 |
| `pets.audio` | Calls every 8–14 seconds. Routine gain is 0.6 for dogs and 1.0 for cats, capped at 0.75 for healthy pets. Sick pets use 2.0 for interactions. |
| `roulette.price`, `.weights` | 200 gold per draw; reward weights from the table above |
| `roulette.seed_quantity`, `.fertilizer_quantity`, `.voucher_sell_price`, `.medicine_price` | 3 seeds/fertilizer per reward; voucher sale 300; medicine base price 30 |
| `roulette.nutrient_days`, `.gold_durability_multiplier`, `.result_delay_ms` | Wilt protection 6 days, effective tool-use divisor 4, result speech delay 1000 ms |
| `rowan.seed_gift_each`, `.vegetable_reward_gold` | One seed each; submission reward 100 gold |
| `weekly_market.discount_percent`, `.bonus_percent`, `.days` | 20% discount/bonus and the weekday item categories |
| `dotpad`, `time.bar`, `home`, `farm`, `town`, `minimap` | Display sizes and base layouts; some are normalized by fixed-grid code |

Travel is fixed to zero in code. Several action costs have minimums in `engine/core/time.py`; lowering JSON below those minimums has no effect. Some labels and layout coordinates are normalized, so changing a JSON label alone may not change the displayed English text. F3's 800 ms threshold is `holdMs` in `engine/web/core/game-keys.js`.

All entries below are under `interaction.audio`:

| Key | What it changes / current value |
|---|---|
| `default_volume` | Master music/effects volume: 1.0 |
| `sfx_gain` | Multiplies effects by 1.25. Music and speech levels are independent. |
| `bgm_gain.basic`, `.minigame`, `.shop` | Music gains: 0.7 / 0.4 / 0.7 |
| `bgm_during_tts`, `one_shot_during_tts` | Speech-time multipliers: 0.6 / 0.7 |
| `work_gain`, `work_gain_during_tts` | With or without speech, water, soil, cutting, cooking and cracking use 1.0, harvesting and shearing use 1.5, and brushing uses 3.0. |
| `reward_gain`, `reward_gain_during_tts` | Reward gain is 0.5 with or without speech. |
| `one_shot_gain`, `one_shot_gain_links` | Per-effect gain; `step` inherits `door`; shine is 3.0 |
| `cooking_correct_interval_ms`, `other_correct_interval_ms` | Minimum reward interval of 900 ms for cooking and 90 ms otherwise |
| `click_duration_ms`, `motion_idle_ms`, `motion_check_interval_ms` | Tap duration 650 ms, motion idle 450 ms, check 120 ms |
| `correct_max_load_age_ms`, `max_reward_sources`, `hover_interval_ms` | Stale reward cutoff 650 ms, at most 2 rewards, hover interval 220 ms |
| `bgm_minigame_pages`, `bgm_shop_pages` | Music group membership by page ID |
| `task_spatial.enabled`, `.dry_gain`, `.spatial_gain` | Task spatial routing: true / 0 / 1 |
| `task_spatial.min_gain`, `.max_gain`, `.distance_scale`, `.position_scale`, `.smoothing_seconds` | Task attenuation/position: 0.65 / 1 / 40 / 10 / 0.03 |
| `fishing.min_gain`, `.max_gain`, `.distance_scale`, `.position_scale` | Lake sound: 0.12 / 0.85 / 40 / 10 |
| `fishing.tts_multiplier`, `.bgm_multiplier` | Exploration during speech 1; lake background music 0.2 |

`engine/config/npc.json` holds dialogue and advice. `speech.json` holds voice profiles, pronunciation and model download details. The combined launcher uses `config.windows.toml` or `config.linux.toml` in `hand-input-backend/`. The standalone `engine/tracking/` tools use `engine/config/tracking.json`.

### Diagnostics and developer tools

| Command from the repository root | Use |
|---|---|
| `python engine/launcher/check_setup.py --synthesize` | Validate installation and synthesize voice checks |
| `python engine/tools/prepare_speech.py --download` | Fetch verified models and prepare samples |
| `python engine/tools/prepare_demo.py --server http://127.0.0.1:8003` | Prepare demo speech for the combined Windows/Linux launcher. Use port 8000 when running the game alone. |
| `python engine/tools/prepare_demo.py --list` | Inspect demo lines without changing the live game |
| `python engine/tools/speech_inventory.py` | Catalogue speech literals/templates |
| `python engine/tools/audio_flow.py` | Scripted activity flow with temporary saves |
| `python engine/tools/audio_integration_lab.py` | Temporary browser audio lab on port 8001 |
| `python engine/tools/prepare_effects_preview.py` | Effect reel; requires FFmpeg and Node, does not reproduce live HRTF |
| `python engine/tools/tactile_audit.py [--show]` | Check the main pages against the tactile design rules (gaps, outlines, symbols per page) |
| `python engine/tools/demo_save.py [build]` | Overwrite Save 1 with the shared demo save (old file copied to `saves/backup/`); `build` regenerates `demo/cheat_save.json` |

A failed launch does not always mean the port is occupied. Check the preceding setup/speech error first, verify voices with `check_setup.py`, and rerun the installer for missing or damaged downloads. Use the address printed by the launcher. Do not close an unrelated process merely because it uses the requested port.

## Further development and evaluation

Planned work includes additional plants and pets, ranching, more recipes and quests, music and crafting. Shared work includes reconciling the companion bundle with its sources and reducing remaining cross-feature dependencies.

User evaluation should test the open tactile design questions listed under [References](#references-for-the-tactile-design) and record task success, completion time, accidental input, understanding of tactile/audio information and workload. Compare pointer delay on older laptops, camera calibration and occlusion, tactile legibility, voice pronunciation and stereo guidance with actual hardware.

## Add a feature

1. Create `game/<name>/` with `feature.py` (a `Feature` subclass whose `register(reg)` declares pages, actions, drawings, state and events through `engine/core/registry.py`) and `__init__.py` exporting it as `Feature`.
2. Add `<name>` to `ENABLED` in `game/__init__.py`.
3. Optional: `client.js` (page texts), `audio/`, `assets/`, a section in `engine/config/game.json`, tests in `game/<name>/tests/`, and a README.

Step 2, config values, sounds, images and any `engine/` change need approval. A worked example is in [game/README.md](game/README.md).

## Tests

```
.venv\Scripts\python.exe engine\tools\run_tests.py                   # everything
.venv\Scripts\python.exe engine\tools\run_tests.py --feature fishing # one feature
```

On macOS/Linux use `.venv/bin/python engine/tools/run_tests.py`. It runs the Python and Node tests (Node.js 20+) and the browser checks (`--no-browser` skips them; they need `pip install -r engine/requirements-dev.txt` and `python -m playwright install chromium`). The last line must read **All green.** Known failures are marked in the tests and listed with their reason.

## License note

Speech uses [Piper](https://pypi.org/project/piper-tts/) (GPL-3.0-or-later) with the `en_US-hfc_female-medium` and `en_US-hfc_male-medium` voice models, whose training data is licensed CC BY-NC-SA 4.0: **non-commercial use only**. The models are downloaded at install time and are not part of this repository. Sources: [engine/README.md](engine/README.md#voices-and-their-sources).

The Bluetooth pad connection uses **Dot Inc.'s DotPadSDK 3.0.3** (`engine/web/core/pad/vendor/DotPadSDK-3.0.3.js` and `.d.ts`). It is included unmodified, with permission, so that the Bluetooth pad works from a plain clone. Copyright belongs to Dot Inc.; this repository's terms do not cover it, and any other use follows Dot Inc.'s terms. Source: [dotincorp/dotpad-sdk-guide](https://github.com/dotincorp/dotpad-sdk-guide/tree/78661ff559eee6831dc85b5dea9e1e92b2a5798f/Web/3.0.3) at a fixed commit; `engine/launcher/prepare_pad.py` lists its pinned size and SHA-256.
