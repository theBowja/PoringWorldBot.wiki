This page describes the parameters you can add to refine your request. Once a popular snap that fits your criteria appears, it'll ping you in the channel you requested it in.\
\
The following are some examples you can learn from:\
`@PoringWorldBot request -name eye of dullahan -refine 12`\
`@PoringWorldBot request -name static shield -en tenacity -el 3,4`\
`@PoringWorldBot pingwhen -category headwearface -enchant morale -el 2,3,4`\
`@PoringWorldBot pingme -ca tail -enchant arch -assign @archsnapping`\
`@PoringWorldBot tagwhen -name monocle -refine 3,4 -broken yes -enchant none`\
`@PoringWorldBot tagme -name rune boots -refine 1,2,3,4 -br true -en none -slotted no`\
\
The values for each parameter is **case-insensitive** and **whitespace-insensitive**. However, there must be **NO dashes** or else the bot will not be able to read your request properly (they're allowed in -assign tags though because discord converts them to an id string).

- [-name, -na](#-name--na)
- [-enchant, -en](#-enchant--en)
- [-enchantlevel, -el](#-enchantlevel--el)
- [-refine, -re](#-refine--re)
- [-slotted, -sl](#-slotted--sl)
- [-broken, -br](#-broken--br)
- [-alias, -al](#-alias--al)
- [-category, -ca](#-category--ca)
- [-pricehigher, -ph](#-pricehigher--ph)
- [-pricelower, -pl](#-pricelower--pl)
- [-stock, -st](#-stock--st)
- [-buyer, -buyers, -bu](#-buyer--buyers--bu)
- [-assign, -as, -for](#-assign--as--for)

# -name, -na
**Exact** string match. If the name does not exactly match the name from poring.world, then it will not find what you are looking for.\
default behavior: any item\
examples:\
`-na s t A u N c H R i N g`\
`-na Anubis ★ card`\
`-na Lernaean Hydra`

# -enchant, -en
**Exact** string match\
one of following values: **none, sharp, sharp blade, arch, zeal, morale, blasphemy, tenacity, divine blessing, armor breaking, anti mage, arcane, armor, magic, insight**\
default behavior: any enchant or not\
example:\
`-en morale`

# -enchantlevel, -el
Comma-separated list of numbers between **0** and **4**\
default behavior: any enchant level\
example:\
`-el 4`\
`-el 3,4`

# -refine, -re
Comma-separated list of numbers between **0** and **15**\
default behavior: any refine level\
examples:\
`-re 15`\
`-re 3,4`\
`-re 10,11,12,13,14,15`

# -slotted, -sl
One of the following values: **yes, no, y, n, true, false, t, f, 1, 0**\
default behavior: any\
example:\
`-sl no`

# -broken, -br
**One** of the following values: **yes, no, y, n, true, false, t, f, 1, 0**\
default behavior: any\
example:\
`-br true`

# -alias, -al
**One** of the following values: **yes, no, y, n, true, false, t, f, 1, 0**\
If yes, then requesting for 'Strength Ring' would also match you against 'Powerful Ring'\
You can check the list of aliases here: TODO. Message me if a certain alias is not there.\
default behavior: no alias\
example:\
`-al yes`

# -category, -ca
**Exact** string match\
One of the following:
* **Equipment Weapon, Equipment OffHand, Equipment Armor, Equipment Garment, Equipment Footgear, Equipment Accessory,**
* **Headwear Head, Headwear Face, Headwear Mouth, Headwear Back, Headwear Tail,**
* **Card Weapon, Card OffHand, Card Armor, Card Garment, Card Shoe, Card Accessory, Card Headwear,**
* **Item Potion/Effect, Item Refine, Item Scroll/Album, Item Material, Item Holiday Material, Item Pet Material,**
* **Card, Blueprint, Mount, Costume, Premium**

default behavior: any category\
example:\
`-ca headweartail`

# -pricehigher, -ph
Notifies when price matches this number or higher; allows commas\
default behavior: 0\
examples:\
`-ph 1000000`\
`-ph 1,000,000`

# -pricelower, -pl
Notifies when price matches this number or lower; allows commas\
default behavior: inf\
examples:\
`-pl 2000000`\
`-pl 2,000,000`

# -stock, -st
Notifies when number of stock matches this number or higher\
default behavior: 1\
example:\
`-st 2`

# -buyer, -buyers, -bu
Notifies when number of buyers matches this number or higher; allows commas\
Warning: the bot only checks buyers once when the snap first appears on poring.world. It will not check again later
default behavior: 0\
example:\
`-bu 100`

# -assign, -as, -for
Tag a **person** or a **role** in discord and assign this request to them\
Cannot assign to someone who's internal permission level is equal to or higher than yours\
default behavior: request assigned to you\
examples:\
`-assign @Lovyrn`\
`-assign @Arch-snapping-squad`


