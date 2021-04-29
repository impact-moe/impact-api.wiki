# Characters

An API query to <https://impact.moe/api/characters/> will retrieve data on all characters in our database. To get data on a single character, pass a character's name. For example, to query data for `Amber`, make a query at <https://impact.moe/api/characters/amber>. For the last 4 data fields, if you want to replace the default `null` with its respective data, you can pass an `expand` parameter. Learn more about `expand` on the [Usage](https://github.com/impact-moe/impact-api/wiki/Usage#expansion) page 

## List of characters
### Playable characters
* [albedo](https://impact.moe/api/characters/albedo)
* [amber](https://impact.moe/api/characters/amber)
* [barbara](https://impact.moe/api/characters/barbara)
* [beidou](https://impact.moe/api/characters/beidou)
* [bennett](https://impact.moe/api/characters/bennett)
* [chongyun](https://impact.moe/api/characters/chongyun)
* [diluc](https://impact.moe/api/characters/diluc)
* [diona](https://impact.moe/api/characters/diona)
* [fischl](https://impact.moe/api/characters/fischl)
* [ganyu](https://impact.moe/api/characters/ganyu)
* [hu-tao](https://impact.moe/api/characters/hu-tao)
* [jean](https://impact.moe/api/characters/jean)
* [kaeya](https://impact.moe/api/characters/kaeya)
* [keqing](https://impact.moe/api/characters/keqing)
* [klee](https://impact.moe/api/characters/klee)
* [lisa](https://impact.moe/api/characters/lisa)
* [mona](https://impact.moe/api/characters/mona)
* [ningguang](https://impact.moe/api/characters/ningguang)
* [noelle](https://impact.moe/api/characters/noelle)
* [qiqi](https://impact.moe/api/characters/qiqi)
* [razor](https://impact.moe/api/characters/razor)
* [rosaria](https://impact.moe/api/characters/rosaria)
* [sucrose](https://impact.moe/api/characters/sucrose)
* [tartaglia](https://impact.moe/api/characters/tartaglia)
* [traveler-anemo](https://impact.moe/api/characters/traveler-anemo)
* [traveler-geo](https://impact.moe/api/characters/traveler-geo)
* [venti](https://impact.moe/api/characters/venti)
* [xiangling](https://impact.moe/api/characters/xiangling)
* [xiao](https://impact.moe/api/characters/xiao)
* [xingqiu](https://impact.moe/api/characters/xingqiu)
* [xinyan](https://impact.moe/api/characters/xinyan)
* [yanfei](https://impact.moe/api/characters/yanfei)
* [zhongli](https://impact.moe/api/characters/zhongli)

### Unplayable/Future/Rumored characters
* [ayaka](https://impact.moe/api/characters/ayaka)
* [dansleif](https://impact.moe/api/characters/dainsleif)
* [eula](https://impact.moe/api/characters/eula)
* [kazuha](https://impact.moe/api/characters/kazuha)
* [mimi](https://impact.moe/api/characters/mimi)
* [paimon](https://impact.moe/api/characters/paimon)
* [sayu](https://impact.moe/api/characters/sayu)
* [shenli](https://impact.moe/api/characters/shenli)
* [yaoyao](https://impact.moe/api/characters/yaoyao)
* [yunjin](https://impact.moe/api/characters/yunjin)

## Data member details

* string : `name`
* string : `tier`
* string : `rarity`
* string : `weapon`
* string : `element`
* string : `description`
  - Official description from [Genshin Impact](https://genshin.mihoyo.com/en/character/mondstadt?char=0)'s website
* string : `region`
  - The area in game the character hails from
* string : `faction`
  - Character's affiliation
* string : `image`
  - URL for character's portrait from [Genshin Impact Fandom Wiki](https://genshin-impact.fandom.com/wiki)
* string : `quote`
  - URL for character's quote from [Genshin Impact](https://genshin.mihoyo.com/en/character/mondstadt?char=0)'s website
* string : `icon`
  - URL for character's tier list icon
* string : `squareCard`
  - URL for character's list view image, as shown on our website [impact.moe character list](https://impact.moe/character-list)
* string : `title`
* string : `birthday`
  - e.g. January 1st
* string : `constellation`
  - Name of character's constellation (e.g. Lupus Minor)
* string : `chineseVA`
  - Chinese voice actor name
  - Format: Romanization (Chinese characters) 
    * e.g. `Shuai Zhou (周帅)`
* string : `japaneseVA`
  - Japanese voice actor name
  - Format: Romanization (Kanji characters) 
    * e.g. `Koki Uchiyama (内山 昂輝)`
* string : `englishVA`
  - English voice actor name
* string : `koreanVA`
  - Korean voice actor name
  - Format: Romanization (Korean characters) 
    * e.g. `Seo-yeong Kim (김서영)`
* JSON : `talents`
  - Default value: `null`
  - To expand, pass an `expand` parameter with the value `talents`
    * Expanding this will replace `null` with a list containing all of the character's talents. Each talent will have the following data:
      - `name` 
      - `description` 
      - `image` : URL to talent icon
      - `type` : Talent type (normal, elemental-burst, elemental-burst, passive-one, passive-two, passive-three)
* JSON : `constellations`
  - Default value: `null`
  - To expand, pass an `expand` parameter with the value `constellations`
    * Expanding this will replace `null` with a list containing all of the character's constellations. Each constellation will have the following data:
      - `name`
      - `description`
      - `order` : rank of constellation (e.g. `1` means first constellation)
      - `image` : URL to constellation icon
* JSON : `roles`
  - Default value: `null`
  - To expand, pass an `expand` parameter with the value `roles`
    * Expanding this will replace `null` with a list containing all of the data related to the recommended role (e.g. DPS, Support)
      - `name` : Recommended role
      - `notes` : Role tips in HTML format 
      - `weapons` : List of recommended *weapons* for this role
      - `artifacts` : List of recommended *artifacts* for this role
      - `mainStats` : List of recommended *artifact primary stats* for this role
      - `subStats` : List of recommended *artifact secondary stats* for this role
* JSON : `characterOverview`
  - Default value: `null`
  - To expand, pass an `expand` parameter with the value `overview`
    * Expanding this will replace `null` with a list containing the following:
      - `abilityTips` : Tips for best usage of character's talents
      - `recommendedRole` : Best role to play this character 

