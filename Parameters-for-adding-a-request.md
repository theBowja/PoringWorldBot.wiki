This page describes the parameters you can add to refine your request. Once a popular snap that fits your criteria appears, it'll ping you in the channel you requested it in. `req`, `request`, `pingme`, `pingwhen`, `tagme`, `tagwhen` are all the same commands that can be used for making a snap request.\
\
The following are some examples you can learn from:\
```!pwb request -name eye of dullahan -refine 12```\
```!pwb request -name static shield -en tenacity -el 3,4```\
```!pwb pingwhen -na malang snow crab -en arch -el 4 -alias -assign @archsnapping```\
```!pwb pingme -na andre* card```\
```!pwb tagwhen -name monocle -refine 3,4 -broken -enchant none```\
```!pwb tagme -name rune boots -refine 1-4 -br -en none -slotted no```\
```!pwb -na boss card -alias -pricelower 100,000,000```\
```!pwb -na delicious bamboo shoots```\
\
Everything is **case-insensitive**. Each parameter name will be **autocompleted** meaning you can get away with typing 'br' instead of 'broken' and 'us' instead of 'unslotted'. The values for each parameter is **whitespace-insensitive**. However, there must be **NO dashes** or else the bot will not be able to read your request properly (they're allowed in -assign tags though because discord converts them to an id string).

- [-name, -na](#-name--na)
- [-enchant, -en](#-enchant--en)
- [-enchantlevel, -el](#-enchantlevel--el)
- [-refine, -re](#-refine--re)
- [-slotted, -unslotted](#-slotted--unslotted)
- [-broken, -unbroken](#-broken--unbroken)
- [-alias](#-alias)
- [-category, -ca](#-category--ca)
- [-pricehigher, -ph](#-pricehigher--ph)
- [-pricelower, -pl](#-pricelower--pl)
- [-stock, -st](#-stock--st)
- [-buyer, -buyers, -bu](#-buyer--buyers--bu)
- [-assign, -as, -for](#-assign--as--for)

# -name, -na
**Exact** string match. Asterisk **\*** substitutes for **★**. Punctuation like apostrophes don't matter. If the name does not exactly match the name from poring.world, then it will not find what you are looking for.
* **MVP Card** matches for all regular MVP cards only.
* **Mini Card** matches for all regular Mini cards only.
* **MVP★ Card** matches for all starred MVP cards only.
* **Mini★ Card** matches for all starred Mini cards only.
* **MVP/Mini Card** matches for all regular MVP and Mini cards only.
* **MVP/Mini★ Card** matches for all starred MVP and Mini cards only.
* **Undead Card, Dead Card, Revenant Card** matches for all Revenant cards only.
* **Boss Card** matches for all MVP, Mini, MVP★, Mini★, and Revenant Cards.
* **Ancient Tier 1**, **Ancient Tier 2**, **Ancient Tier 3**, **Ancient Tier 4**, **Ancient Tier 5**, **Ancient Voucher** - please [see this wiki page.](https://github.com/theBowja/PoringWorldBot/wiki/Ancient-Voucher).

Default exclude behavior: matches any snap\
Examples:\
`-na s t A u N c H R i N g :)`\
`-na Anubis * card`\
`-na Lernaean Hydra`\
`-na Mini *card -alias on`

# -enchant, -en
**Autocompleted** string for **one** of following values: **none, sharp, sharp blade, arch, zeal, morale, blasphemy, tenacity, divine blessing, armor breaking, anti mage, arcane, armor, magic, insight**\
Warning: sharp will not match against sharp blade\
Default exclude behavior: matches both enchant and non-enchanted snaps\
Example:\
`-en morale`\
`-en sb` -> `-en sharp blade`

# -enchantlevel, -el
Comma-separated list of numbers or ranges between **0** and **4**\
Default exclude behavior: matches snaps at any enchant level\
Examples:\
`-el 4`\
`-el 3,4`\
`-el 2-6` -> `-el 2-4`

# -refine, -re
Comma-separated list of numbers or ranges between **0** and **15**\
Default exclude behavior: matches snaps at any refine level\
Examples:\
`-re 15`\
`-re 3,4`\
`-re 10,11,12,13,14,15` -> `-re 10-15`\
`-re 4,5-8,7-11` -> `-re 4-11`

# -slotted, -unslotted
Does not need a value provided.\
**Optional** value must match *one* of the following: **yes, no, y, n, true, false, t, f, 1, 0**\
Default exclude behavior: matches both slotted and non-slotted snaps\
Example:\
*excluded*: matches both slotted and non-slotted equipments\
`-sl` -> `-slotted`: matches only slotted equipments\
`-slot no` -> `-unslotted`: matches only non-slotted equipments

# -broken, -unbroken
Does not need a value provided.\
**Optional** value must match *one* of the following: **yes, no, y, n, true, false, t, f, 1, 0**\
Default exclude behavior: matches both broken and non-broken snaps\
Example:\
`-br yes` -> `-broken`\
`-unbrok false` -> `-broken`\
`-ub` -> `-unbroken`

# -alias
Does not need a value provided.\
Including this parameter will allow you to get pinged for snaps across equipment upgrades.\
For example if you do `-name Strength Ring -alias`, then you'll also get pinged for Powerful Ring and Ring of Contract.\
TODO: refine drop will also be accounted for you.\
TODO: For example doing `-name Rune Boots -refine 12 -alias` will get you pings for +14 Rune Shoes.\
You can check the [list of aliases here](https://github.com/theBowja/PoringWorldBot/blob/master/aliases.js). Make a github issue or message me in discord secretlyrice#5536 if a certain alias is not there.\
Default exclude behavior: doesn't match you against aliased equipments\
Example:\
`-alias`

# -category, -ca
**Exact** string match\
**One** of the following:
* **Weapon, OffHand, Armor, Garment, Footgear, Accessory,**
* **Head, Face, Mouth, Back, Tail,**
* **Card Weapon, Card OffHand, Card Armor, Card Garment, Card Shoe, Card Accessory, Card Headwear,**
* **Item Potion/Effect, Item Refine, Item Scroll/Album, Item Material, Item Holiday Material, Item Pet Material,**
* **Card, Blueprint, Mount, Costume, Premium**

Default exclude behavior: any category is matched\
Examples:\
`-ca accessory`\
`-ca headweartail`

# -pricehigher, -ph
Enter an integer or a decimal number followed by an optional modifier\
* **t** - multiplies the number by 1000
* **m** - multiplies the number by 1000000
* **b** - multiplies the number by 1000000000

Notifies when price matches this number or higher; commas will be automatically stripped\
Default excluded behavior: matches a snap at any price\
Examples:\
`-ph 1200000`\
`-ph 1,200,000`\
`-ph 1.2m`

# -pricelower, -pl
Enter an integer or a decimal number followed by an optional modifier\
* **t** - multiplies the number by 1000
* **m** - multiplies the number by 1000000
* **b** - multiplies the number by 1000000000

Notifies when price matches this number or lower; commas will be automatically stripped\
Default behavior: matches a snap at any price\
Examples:\
`-pl 2440000`\
`-pl 2,440,000`\
`-pl 2.44m`

# -stock, -st
Notifies when number of stock matches this number or higher\
Default behavior: 1\
Example:\
`-st 2`

# -buyer, -buyers, -bu
Notifies when number of buyers matches this number or higher; allows commas\
Warning: the bot only checks buyers once when the snap first appears on poring.world. It will not check again later. I probably won't get around to fixing this anytime soon\
default behavior: 0\
Example:\
`-bu 100`

# -assign, -as, -for
Tag a **user** or a **role** in discord and assign this request to them\
Do not tag your userself\
Cannot assign to someone who's internal permission level is equal to or higher than yours\
I recommend tagging roles over special mentions but in case you really need to... put 'everyone' and 'here' without the '@'\
Default excluded behavior: request will be assigned to you\
Examples:\
`-assign @Lovyrn`\
`-assign @Arch-snapping-squad`\
`-assign everyone`


