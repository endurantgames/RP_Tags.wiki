# Tag List
 
Current as of 9.0.5.0 beta 6 (2021-03-15).
 
## Basic
 
These tags can be used to display basic information such as name, class, race, and title.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:class]` | Class |
| `[rp:race]` | Race |
| `[rp:name]` | Name |
| `[rp:firstname]` | First Name |
| `[rp:lastname]` | Last Name |
| `[rp:me]` | Me (i.e., you) |
| `[rp:name-known]` | Name, only if known |
| `[rp:nick]` | Nickname |
| `[rp:nick-quoted]` | Nickname, in quotes |
| `[rp:title]` | Honorific |
| `[rp:fulltitle]` | Long Title |
 
## Appearance
 
These tags describe the unit's facial and bodily characteristics,
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:body]` | Body Shape |
| `[rp:eyes]` | Eyes |
| `[rp:hair]` | Hair |
| `[rp:height]` | Height |
| `[rp:markings]` | Markings |
| `[rp:physiognomy]` | Physiognomy |
| `[rp:piercings]` | Piercings |
| `[rp:sizebuff]` | Size Buff |
| `[rp:tattoos]` | Tattoos |
| `[rp:weight]` | Weight |
 
### Claims
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:actor]` | Actor |
| `[rp:bodyclaim]` | Body Claim |
| `[rp:faceclaim]` | Face Claim |
| `[rp:voiceclaim]` | Voice Claim |
 
## At First Glance
 
A unit can have up to five at-first-glance fields. Each field has an associated title, text, and icon.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
 
### Glance 1
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:glance-1]` | Glance Title 1 |
| `[rp:glance-1-text]` | Glance Text 1 |
| `[rp:glance-1-full]` | Glance Icon, Title, and Text |
 
### Glance 2
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:glance-2]` | Glance Text 2 |
| `[rp:glance-2-text]` | Glance Text 2 |
| `[rp:glance-2-full]` | Glance 2 Icon, Title, and Text |
 
### Glance 3
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:glance-3]` | Glance Title 3 |
| `[rp:glance-3-text]` | Glance Text 3 |
| `[rp:glance-3-full]` | Glance 3 Icon, Title, and Text |
 
### Glance 4
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:glance-4]` | Glance Title 4 |
| `[rp:glance-4-text]` | Glance Text 4 |
| `[rp:glance-4-full]` | Glance 4 Icon, Title, and Text |
 
### Glance 5
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:glance-5]` | Glance Title 5 |
| `[rp:glance-5-text]` | Glance Text 5 |
| `[rp:glance-5-full]` | Glance 5 Icon, Title, and Text |
 
### All Glances
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:glance]` | All Titles |
| `[rp:glance-full]` | All Icons, Titles, Text |
 
## Color
 
All color tags change the text color until the end of the current tag set, or another color tag is used. Many of the colors can be changed in [settings](opt://colors). [Relative colors](opt://colors/comparison) are based on your own values compared to the unit's values.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:color]` | Profile Color |
| `[rp:eyecolor]` | Eye Color |
| `[rp:friendcolor]` | Friend Color |
| `[rp:gendercolor]` | Gender Color |
| `[rp:guildcolor]` | Guild Color |
| `[rp:guildstatuscolor]` | Guild Status Color |
| `[rp:mecolor]` | 'Me' Color |
| `[rp:partycolor]` | Party Color |
| `[rp:profilesizecolor]` | Profile Size Color |
| `[rp:relationcolor]` | Relation Color |
| `[rp:statuscolor]` | Status Color |
| `[nocolor]` | Reset Colors |
 
### Comparison Colors
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:agecolor]` | Relative Age Color |
| `[rp:heightcolor]` | Relative Height Color |
| `[rp:weightcolor]` | Relative Weight Color |
 
### Hilite Colors
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:hilite-1]` | Hilite Color 1 |
| `[rp:hilite-2]` | Hilite Color 2 |
| `[rp:hilite-3]` | Hilite Color 3 |
 
## Formatting
 
These tags can insert blank lines.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[br]` | Line Break |
| `[p]` | Paragraph Break |
 
## Gender and Pronoun
 
RPTAGS understands a number of genders and pronouns. It will check a unit's 'Gender' or 'Pronouns' custom fields, and their 'Race' setting, before using the game gender. (See <a href= 'https://en.wikipedia.org/wiki/Third-person_pronoun#Summary'>Wikipedia</a> for details on the pronouns supported by RPTAGS.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:gender]` | Gender |
| `[rp:pronouns]` | Preferred Pronouns |
 
### Nominative Pronouns
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:s]` | she, he, they, it |
| `[rp:S]` | She, He, They, It |
 
### Object Pronouns
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:o]` | her, him, them, it |
| `[rp:O]` | Her, Him, Them, It |
 
### Possessive Pronouns
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:p]` | her, his, their, its |
| `[rp:P]` | Her, His, Their, Its |
 
### Absolute Pronouns
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:a]` | hers, his, theirs, its |
| `[rp:A]` | Hers, His, Theirs, Its |
 
### Reflexive Pronouns
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:r]` | herself, himself, themselves |
| `[rp:R]` | Herself, Himself, Themselves |
 
## History
 
These tags give information based on the unit's age, birthplace, or custom birthday field.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:age]` | Age |
| `[rp:years]` | Age, in Years |
| `[rp:years-old]` | Age, in Years Old |
| `[rp:years-ago]` | Age, Years Ago Born |
| `[rp:birthday]` | Birthday |
| `[rp:birthplace]` | Birthplace |
 
## Icon
 
These tags display inline icons based on various fields.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:icon]` | Profile Icon |
| `[rp:gendericon]` | Gender Icon |
| `[rp:raceicon]` | Race Icon |
| `[rp:statusicon]` | IC/OOC Status Icon |
| `[rp:pvpicon]` | PVP Icon |
| `[rp:pvpicon-square]` | Square PVP Icon |
| `[rp:relationicon]` | Relation Icon |
| `[rp:sizebufficon]` | Size Buff Icon |
 
### At First-Glance Icons
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:glance-1-icon]` | Glance Icon 1 |
| `[rp:glance-2-icon]` | Glance Icon 2 |
| `[rp:glance-3-icon]` | Glance Icon 3 |
| `[rp:glance-4-icon]` | Glance Icon 4 |
| `[rp:glance-5-icon]` | Glance Icon 5 |
| `[rp:glance-icons]` | All Glance Icons |
 
### Note Indicator Icons
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:note-1-icon]` | Note Keyword 1 Icon |
| `[rp:note-2-icon]` | Note Keyword 2 Icon |
| `[rp:note-3-icon]` | Note Keyword 3 Icon |
 
### RP Experience Icons
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:xp-icon]` | XP Icon |
| `[rp:rookie-icon]` | Beginner Icon |
| `[rp:volunteer-icon]` | Volunteer Icon |
 
### RP Style Icons
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:style-ic-icon]` | IC Frequency Icon |
| `[rp:style-injury-icon]` | Accept Character Injury Icon |
| `[rp:style-death-icon]` | Accept Character Death |
| `[rp:style-battle-icon]` | Battles |
| `[rp:style-romance-icon]` | Accept Character Romance Icon |
| `[rp:style-guild-icon]` | Guild Membership IC/OOC Icon |
| `[rp:style-icons]` | All RP Style Icons |
 
## Profile and Client
 
These tags include those based on your note and relationship settings for the unit, and the unit's roleplaying client.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:profilesize]` | Profile Size |
 
### Note Matches
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:note-1]` | Note Keyword 1 |
| `[rp:note-2]` | Note Keyword 2 |
| `[rp:note-3]` | Note Keyword 3 |
 
### Relation Tags
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:relation]` | Relation Type |
| `[rp:relation-who]` | Relation Description |
 
### Roleplaying Client Tags
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:client]` | Client Name |
| `[rp:client-short]` | Abbreviation |
| `[rp:client-version]` | Version |
| `[rp:client-full]` | Name and Version |
 
### rp:Specific Clients
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:mrp]` | MyRolePlay indicator |
| `[rp:trp]` | Total RP 3 indicator |
| `[rp:extended]` | TRP3 Extended indicator |
| `[rp:xrp]` | XRP indicator |
 
## Roleplaying Status
 
These tags are based on in-character/out-of-character status, the currently/oocinfo setting, or the roleplaying experience setting.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:status]` | Status (IC, OOC, or NPC) |
| `[rp:ic]` | IC Indicator |
| `[rp:ooc]` | OOC Indicator |
| `[rp:npc]` | NPC Indicator |
| `[rp:open]` | Looking for Contact Indicator |
| `[rp:storyteller]` | Storyteller Indicator |
 
### Currently
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:curr]` | IC Currently |
| `[rp:info]` | OOC Info |
 
### Roleplaying Experience
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:experience]` | Rookie, Experienced, or Volunteer |
| `[rp:xp]` | [R], [E], or [V] |
| `[rp:rookie]` | Rookie RPer indicator |
| `[rp:volunteer]` | Volunteer RPer indicator |
 
## Roleplaying Style
 
These tags are based on the unit's roleplay style preferences.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
 
### RP Styles
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:style-ic]` | IC Frequency |
| `[rp:style-injury]` | Accept Character Injury |
| `[rp:style-death]` | Accept Character Death |
| `[rp:style-romance]` | Accept Character Romance |
| `[rp:style-battle]` | RP Battles |
| `[rp:style-guild]` | IC Guild |
 
### RP Styles, long form
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:style-ic-long]` | In-Character Frequence |
| `[rp:style-injury-long]` | Accept Character Injury |
| `[rp:style-death-long]` | Accept Character Death |
| `[rp:style-romance-long]` | Accept Character Romance |
| `[rp:style-battle-long]` | Roleplay Battle Resolution |
| `[rp:style-guild-long]` | Guild Membership IC/OOC |
 
### All Style Preferences
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:style-yes]` | All 'Yes' |
| `[rp:style-no]` | All 'No' |
| `[rp:style-ask]` | All 'Ask First' |
 
## Server
 
These tags return information about the unit's home server.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:server]` | Server Name |
| `[rp:server-mine]` | Server Name, if yours |
| `[rp:server-notmine]` | Server Name, if not yours |
| `[rp:server-abbr]` | Server Name, abbreviated |
| `[rp:server-lang]` | Server Language |
| `[rp:server-lang-short]` | Server Language, abbreviated |
| `[rp:server-region]` | Server Region |
| `[rp:server-subregion]` | Server Subregion |
| `[rp:server-type]` | Server Type |
| `[rp:server-type-short]` | Server Type, abbreviated |
 
### Conditional Punctuation
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:server-star]` | An asterisk, if not your server |
| `[rp:server-dash]` | A hyphen, if not your server |
 
## Social
 
The unit's role in society are defined by these tags.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:alignment]` | Alignment |
| `[rp:family]` | Family |
| `[rp:house]` | House Name |
| `[rp:guild]` | Guild Name |
| `[rp:guild-rank]` | Guild Rank |
| `[rp:guild-status]` | Guild IC or OOC |
| `[rp:motto]` | Motto |
| `[rp:religion]` | Religion |
| `[rp:rstatus]` | Relationship Status |
| `[rp:home]` | Residence |
| `[rp:sexuality]` | Sexuality |
| `[rp:tribe]` | Tribe |
 
## Target
 
These tags don't draw data from the unit's profile, but from that unit's target.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:target]` | Target's Name |
| `[rp:target-class]` | Class |
| `[rp:target-gender]` | Target's Gender |
| `[rp:target-race]` | Target's Race |
| `[rp:target-status]` | Target's Status |
| `[rp:target-title]` | Target's Title |
| `[rp:target-me]` | Target, if Me |
 
### Colors
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:target-color]` | Character Color |
| `[rp:target-gendercolor]` | Target's Gender Color |
| `[rp:target-statuscolor]` | Target's Status Color |
| `[rp:target-mecolor]` | Target's Color, if Me |
 
### Icons
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:target-icon]` | Target's Character Icon |
| `[rp:target-gendericon]` | Target's Gender Icon |
| `[rp:target-statusicon]` | Target's Status Icon |
 
### Shorthand Tag
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:target-details]` | All Target's Details |
 
## Listener
 
Tags that provide information from the Listener addon.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[rp:listen-last]` | Last thing heard by Listener |
| `[rp:listen-count]` | Count of Listener entries |
| `[rp:listen-emote]` | Last thing emoted |
| `[rp:listen-say]` | Last thing said |
| `[rp:listen-party]` | Last thing said in party or raid |
| `[rp:listen-toyou]` | Last thing said to you. |
| `[rp:listen-whisper]` | Last thing whispered to you |
| `[rp:listencolor]` | Color for last time whispered |
 
## Appendix: oUF Frames
 
oUF is the unit frame structure upon which RPTAGS is built. It provides tags mostly related to game play, but you can mix-and-match these with the tags from RPTAGS. These tags are those which are most useful in a roleplaying setting.
 
| rp:tag | Displays |
| :---------------------- | :-------------------------- |
| `[level]` | Character Level |
| `[smartclass]` | Class or Creature Type |
| `[creature]` | Creature Type |
| `[dead]` | Death Indicator |
| `[class]` | Game Class |
| `[faction]` | Game Faction |
| `[name]` | Game Name |
| `[race]` | Game Race |
| `[sex]` | Game Sex |
| `[status]` | Game Status Indicator |
| `[group]` | Group Number in Raid |
| `[offline]` | Offline Indicator |
| `[pvp]` | PVP Indicator |
| `[difficulty]` | Relative Difficulty |
| `[resting]` | Resting Indicator, self only |
| `[classification]` | Unit Classification |
# All Tags (636)
 

 - `[br]`
 - `[newline]`
 - `[nl]`
 - `[nocolor]`
 - `[p]`
 - `[rp:A]`
 - `[rp:a]`
 - `[rp:actor-label]`
 - `[rp:actor]`
 - `[rp:actress-label]`
 - `[rp:actress]`
 - `[rp:addon-full-label]`
 - `[rp:addon-full]`
 - `[rp:addon-label]`
 - `[rp:addon-short]`
 - `[rp:addon-version-label]`
 - `[rp:addon-version]`
 - `[rp:addon]`
 - `[rp:age-label]`
 - `[rp:age]`
 - `[rp:agecolor]`
 - `[rp:align-label]`
 - `[rp:align]`
 - `[rp:alignment-label]`
 - `[rp:alignment]`
 - `[rp:battle-icon]`
 - `[rp:battle-label]`
 - `[rp:battle-long-label]`
 - `[rp:battle-long]`
 - `[rp:battle]`
 - `[rp:bday-label]`
 - `[rp:bday]`
 - `[rp:birthday-label]`
 - `[rp:birthday]`
 - `[rp:birthplace-label]`
 - `[rp:birthplace]`
 - `[rp:body-label]`
 - `[rp:body]`
 - `[rp:bodyclaim-label]`
 - `[rp:bodyclaim]`
 - `[rp:bodyshape-label]`
 - `[rp:bodyshape]`
 - `[rp:born-label]`
 - `[rp:born]`
 - `[rp:catchphrase-label]`
 - `[rp:catchphrase]`
 - `[rp:class-label]`
 - `[rp:class]`
 - `[rp:classcolor]`
 - `[rp:client-full-label]`
 - `[rp:client-full]`
 - `[rp:client-label]`
 - `[rp:client-mrp]`
 - `[rp:client-myroleplay]`
 - `[rp:client-short]`
 - `[rp:client-totalrp3]`
 - `[rp:client-totalrp]`
 - `[rp:client-trp-extended]`
 - `[rp:client-trp3]`
 - `[rp:client-trp]`
 - `[rp:client-version-label]`
 - `[rp:client-version]`
 - `[rp:client-xrp]`
 - `[rp:client]`
 - `[rp:color-label]`
 - `[rp:color]`
 - `[rp:color]`
 - `[rp:curr-label]`
 - `[rp:curr]`
 - `[rp:currently-label]`
 - `[rp:currently]`
 - `[rp:death-icon]`
 - `[rp:death-label]`
 - `[rp:death-long-label]`
 - `[rp:death-long]`
 - `[rp:death]`
 - `[rp:emoted-label]`
 - `[rp:emoted]`
 - `[rp:experience-label]`
 - `[rp:experience]`
 - `[rp:extended]`
 - `[rp:eyecolor]`
 - `[rp:eyes-label]`
 - `[rp:eyes]`
 - `[rp:face-label]`
 - `[rp:face]`
 - `[rp:faceclaim-label]`
 - `[rp:faceclaim]`
 - `[rp:faith-label]`
 - `[rp:faith]`
 - `[rp:fam-label]`
 - `[rp:fam]`
 - `[rp:family-label]`
 - `[rp:family]`
 - `[rp:firstname-label]`
 - `[rp:firstname]`
 - `[rp:friendcolor]`
 - `[rp:fullname-label]`
 - `[rp:fullname]`
 - `[rp:fulltitle-label]`
 - `[rp:fulltitle]`
 - `[rp:gender-label]`
 - `[rp:gender]`
 - `[rp:gendercolor]`
 - `[rp:gendericon]`
 - `[rp:glance-1-full]`
 - `[rp:glance-1-icon]`
 - `[rp:glance-1-text]`
 - `[rp:glance-1-title]`
 - `[rp:glance-1]`
 - `[rp:glance-2-full]`
 - `[rp:glance-2-icon]`
 - `[rp:glance-2-text]`
 - `[rp:glance-2-title]`
 - `[rp:glance-2]`
 - `[rp:glance-3-full]`
 - `[rp:glance-3-icon]`
 - `[rp:glance-3-text]`
 - `[rp:glance-3-title]`
 - `[rp:glance-3]`
 - `[rp:glance-4-full]`
 - `[rp:glance-4-icon]`
 - `[rp:glance-4-text]`
 - `[rp:glance-4-title]`
 - `[rp:glance-4]`
 - `[rp:glance-5-full]`
 - `[rp:glance-5-icon]`
 - `[rp:glance-5-text]`
 - `[rp:glance-5-title]`
 - `[rp:glance-5]`
 - `[rp:glance-all-full-label]`
 - `[rp:glance-all-full]`
 - `[rp:glance-all-label]`
 - `[rp:glance-all]`
 - `[rp:glance-full-label]`
 - `[rp:glance-full]`
 - `[rp:glance-icons]`
 - `[rp:glance-label]`
 - `[rp:glance]`
 - `[rp:glanceicons]`
 - `[rp:gm]`
 - `[rp:guild-ic-label]`
 - `[rp:guild-ic-long-label]`
 - `[rp:guild-ic-long]`
 - `[rp:guild-ic]`
 - `[rp:guild-label]`
 - `[rp:guild-membership-label]`
 - `[rp:guild-membership-long-label]`
 - `[rp:guild-membership-long]`
 - `[rp:guild-membership]`
 - `[rp:guild-name-label]`
 - `[rp:guild-name]`
 - `[rp:guild-ooc-label]`
 - `[rp:guild-ooc-long-label]`
 - `[rp:guild-ooc-long]`
 - `[rp:guild-ooc]`
 - `[rp:guild-rank-label]`
 - `[rp:guild-rank]`
 - `[rp:guild-status]`
 - `[rp:guild]`
 - `[rp:guildcolor]`
 - `[rp:guildstatuscolor]`
 - `[rp:hair-label]`
 - `[rp:hair]`
 - `[rp:height-label]`
 - `[rp:height]`
 - `[rp:heightcolor]`
 - `[rp:hilite-1]`
 - `[rp:hilite-2]`
 - `[rp:hilite-3]`
 - `[rp:hilite-color-1]`
 - `[rp:hilite-color-2]`
 - `[rp:hilite-color-3]`
 - `[rp:hilite-color]`
 - `[rp:hilite]`
 - `[rp:home-label]`
 - `[rp:home]`
 - `[rp:honorific-label]`
 - `[rp:honorific]`
 - `[rp:house-label]`
 - `[rp:house]`
 - `[rp:ic-frequency-label]`
 - `[rp:ic-frequency]`
 - `[rp:ic]`
 - `[rp:icicon]`
 - `[rp:icon-battle]`
 - `[rp:icon-death]`
 - `[rp:icon-gender]`
 - `[rp:icon-glance-1]`
 - `[rp:icon-glance-2]`
 - `[rp:icon-glance-3]`
 - `[rp:icon-glance-4]`
 - `[rp:icon-glance-5]`
 - `[rp:icon-glance]`
 - `[rp:icon-guild-ic]`
 - `[rp:icon-guild-ooc]`
 - `[rp:icon-ic]`
 - `[rp:icon-injury]`
 - `[rp:icon-name]`
 - `[rp:icon-note-1]`
 - `[rp:icon-note-2]`
 - `[rp:icon-note-3]`
 - `[rp:icon-npc]`
 - `[rp:icon-ooc]`
 - `[rp:icon-pvp-square]`
 - `[rp:icon-pvp]`
 - `[rp:icon-race]`
 - `[rp:icon-relation]`
 - `[rp:icon-romance]`
 - `[rp:icon-rookie]`
 - `[rp:icon-sex]`
 - `[rp:icon-sizebuff]`
 - `[rp:icon-species]`
 - `[rp:icon-status]`
 - `[rp:icon-style-battle]`
 - `[rp:icon-style-death]`
 - `[rp:icon-style-guild]`
 - `[rp:icon-style-ic]`
 - `[rp:icon-style-injury]`
 - `[rp:icon-style-romance]`
 - `[rp:icon-style]`
 - `[rp:icon-styles]`
 - `[rp:icon-volunteer]`
 - `[rp:icon-xp]`
 - `[rp:icon]`
 - `[rp:in-character]`
 - `[rp:incharacter]`
 - `[rp:info-label]`
 - `[rp:info]`
 - `[rp:injury-icon]`
 - `[rp:injury-label]`
 - `[rp:injury-long-label]`
 - `[rp:injury-long]`
 - `[rp:injury]`
 - `[rp:lastname-label]`
 - `[rp:lastname]`
 - `[rp:lfc]`
 - `[rp:lfm]`
 - `[rp:listen-color]`
 - `[rp:listen-count-label]`
 - `[rp:listen-count]`
 - `[rp:listen-emote-label]`
 - `[rp:listen-emote]`
 - `[rp:listen-emoted-label]`
 - `[rp:listen-emoted]`
 - `[rp:listen-label]`
 - `[rp:listen-last-label]`
 - `[rp:listen-last]`
 - `[rp:listen-party-label]`
 - `[rp:listen-party]`
 - `[rp:listen-raid-label]`
 - `[rp:listen-raid]`
 - `[rp:listen-said-label]`
 - `[rp:listen-said]`
 - `[rp:listen-say-label]`
 - `[rp:listen-say]`
 - `[rp:listen-tell-label]`
 - `[rp:listen-tell]`
 - `[rp:listen-toyou-label]`
 - `[rp:listen-toyou]`
 - `[rp:listen-whisper-label]`
 - `[rp:listen-whisper]`
 - `[rp:listen-you-label]`
 - `[rp:listen-you]`
 - `[rp:listen]`
 - `[rp:listencolor]`
 - `[rp:listener-color]`
 - `[rp:listener-count-label]`
 - `[rp:listener-count]`
 - `[rp:listener-emote-label]`
 - `[rp:listener-emote]`
 - `[rp:listener-emoted-label]`
 - `[rp:listener-emoted]`
 - `[rp:listener-label]`
 - `[rp:listener-last-label]`
 - `[rp:listener-last]`
 - `[rp:listener-party-label]`
 - `[rp:listener-party]`
 - `[rp:listener-raid-label]`
 - `[rp:listener-raid]`
 - `[rp:listener-said-label]`
 - `[rp:listener-said]`
 - `[rp:listener-say-label]`
 - `[rp:listener-say]`
 - `[rp:listener-tell-label]`
 - `[rp:listener-tell]`
 - `[rp:listener-toyou-label]`
 - `[rp:listener-toyou]`
 - `[rp:listener-whisper-label]`
 - `[rp:listener-whisper]`
 - `[rp:listener-you-label]`
 - `[rp:listener-you]`
 - `[rp:listener]`
 - `[rp:listenercolor]`
 - `[rp:longtitle-label]`
 - `[rp:longtitle]`
 - `[rp:markings-label]`
 - `[rp:markings]`
 - `[rp:me-label]`
 - `[rp:me]`
 - `[rp:mecolor]`
 - `[rp:motto-label]`
 - `[rp:motto]`
 - `[rp:mrp]`
 - `[rp:my-realm-label]`
 - `[rp:my-realm]`
 - `[rp:my-server-label]`
 - `[rp:my-server]`
 - `[rp:mycolor]`
 - `[rp:myroleplay]`
 - `[rp:name-first-label]`
 - `[rp:name-first]`
 - `[rp:name-full-label]`
 - `[rp:name-full]`
 - `[rp:name-known-label]`
 - `[rp:name-known]`
 - `[rp:name-label]`
 - `[rp:name-last-label]`
 - `[rp:name-last]`
 - `[rp:name]`
 - `[rp:namecolor]`
 - `[rp:nameicon]`
 - `[rp:new]`
 - `[rp:nick-label]`
 - `[rp:nick-quoted-label]`
 - `[rp:nick-quoted]`
 - `[rp:nick]`
 - `[rp:nickname-label]`
 - `[rp:nickname-quoted-label]`
 - `[rp:nickname-quoted]`
 - `[rp:nickname]`
 - `[rp:noble-house-label]`
 - `[rp:noble-house]`
 - `[rp:noblehouse-label]`
 - `[rp:noblehouse]`
 - `[rp:nonplayer-character]`
 - `[rp:not-my-realm-label]`
 - `[rp:not-my-realm]`
 - `[rp:not-my-server-label]`
 - `[rp:not-my-server]`
 - `[rp:note-1-icon]`
 - `[rp:note-1-label]`
 - `[rp:note-1]`
 - `[rp:note-2-icon]`
 - `[rp:note-2-label]`
 - `[rp:note-2]`
 - `[rp:note-3-icon]`
 - `[rp:note-3-label]`
 - `[rp:note-3]`
 - `[rp:note1-label]`
 - `[rp:note1]`
 - `[rp:note2-label]`
 - `[rp:note2]`
 - `[rp:note3-label]`
 - `[rp:note3]`
 - `[rp:npc]`
 - `[rp:npcicon]`
 - `[rp:O]`
 - `[rp:o]`
 - `[rp:ooc]`
 - `[rp:oocicon]`
 - `[rp:oocinfo-label]`
 - `[rp:oocinfo]`
 - `[rp:open]`
 - `[rp:out-of-character]`
 - `[rp:outofcharacter]`
 - `[rp:p]`
 - `[rp:P]`
 - `[rp:partycolor]`
 - `[rp:physiognomy-label]`
 - `[rp:physiognomy]`
 - `[rp:piercings-label]`
 - `[rp:piercings]`
 - `[rp:profilesize-label]`
 - `[rp:profilesize]`
 - `[rp:profilesizecolor]`
 - `[rp:profsize-label]`
 - `[rp:profsize]`
 - `[rp:pronouns-label]`
 - `[rp:pronouns]`
 - `[rp:pvpicon-square]`
 - `[rp:pvpicon]`
 - `[rp:r]`
 - `[rp:R]`
 - `[rp:race-label]`
 - `[rp:race]`
 - `[rp:raceicon]`
 - `[rp:raidcolor]`
 - `[rp:realm-abbr-label]`
 - `[rp:realm-abbr]`
 - `[rp:realm-asterisk]`
 - `[rp:realm-dash]`
 - `[rp:realm-hyphen]`
 - `[rp:realm-kind-label]`
 - `[rp:realm-kind-short-label]`
 - `[rp:realm-kind-short]`
 - `[rp:realm-kind]`
 - `[rp:realm-label]`
 - `[rp:realm-lang-code-label]`
 - `[rp:realm-lang-code]`
 - `[rp:realm-lang-label]`
 - `[rp:realm-lang-short-label]`
 - `[rp:realm-lang-short]`
 - `[rp:realm-lang]`
 - `[rp:realm-language-code-label]`
 - `[rp:realm-language-code]`
 - `[rp:realm-language-label]`
 - `[rp:realm-language-short-label]`
 - `[rp:realm-language-short]`
 - `[rp:realm-language]`
 - `[rp:realm-mine-label]`
 - `[rp:realm-mine]`
 - `[rp:realm-notmine-label]`
 - `[rp:realm-notmine]`
 - `[rp:realm-pvp-label]`
 - `[rp:realm-pvp-short-label]`
 - `[rp:realm-pvp-short]`
 - `[rp:realm-pvp]`
 - `[rp:realm-region-label]`
 - `[rp:realm-region]`
 - `[rp:realm-rp-label]`
 - `[rp:realm-rp-short-label]`
 - `[rp:realm-rp-short]`
 - `[rp:realm-rp]`
 - `[rp:realm-star]`
 - `[rp:realm-subregion-label]`
 - `[rp:realm-subregion]`
 - `[rp:realm-type-label]`
 - `[rp:realm-type-short-label]`
 - `[rp:realm-type-short]`
 - `[rp:realm-type]`
 - `[rp:realm]`
 - `[rp:relation-label]`
 - `[rp:relation-who-label]`
 - `[rp:relation-who]`
 - `[rp:relation]`
 - `[rp:relationcolor]`
 - `[rp:relationicon]`
 - `[rp:relationship-status-label]`
 - `[rp:relationship-status]`
 - `[rp:relationshipstatus-label]`
 - `[rp:relationshipstatus]`
 - `[rp:religion-label]`
 - `[rp:religion]`
 - `[rp:residence-label]`
 - `[rp:residence]`
 - `[rp:romance-icon]`
 - `[rp:romance-label]`
 - `[rp:romance-long-label]`
 - `[rp:romance-long]`
 - `[rp:romance]`
 - `[rp:rookie-icon]`
 - `[rp:rookie]`
 - `[rp:rstatus-label]`
 - `[rp:rstatus]`
 - `[rp:S]`
 - `[rp:s]`
 - `[rp:said-label]`
 - `[rp:said]`
 - `[rp:saying-label]`
 - `[rp:saying]`
 - `[rp:server-abbr-label]`
 - `[rp:server-abbr]`
 - `[rp:server-asterisk]`
 - `[rp:server-dash]`
 - `[rp:server-hyphen]`
 - `[rp:server-kind-label]`
 - `[rp:server-kind-short-label]`
 - `[rp:server-kind-short]`
 - `[rp:server-kind]`
 - `[rp:server-label]`
 - `[rp:server-lang-code-label]`
 - `[rp:server-lang-code]`
 - `[rp:server-lang-label]`
 - `[rp:server-lang-short-label]`
 - `[rp:server-lang-short]`
 - `[rp:server-lang]`
 - `[rp:server-language-code-label]`
 - `[rp:server-language-code]`
 - `[rp:server-language-label]`
 - `[rp:server-language-short-label]`
 - `[rp:server-language-short]`
 - `[rp:server-language]`
 - `[rp:server-mine-label]`
 - `[rp:server-mine]`
 - `[rp:server-name-label]`
 - `[rp:server-name]`
 - `[rp:server-notmine-label]`
 - `[rp:server-notmine]`
 - `[rp:server-pvp-label]`
 - `[rp:server-pvp-short-label]`
 - `[rp:server-pvp-short]`
 - `[rp:server-pvp]`
 - `[rp:server-region-label]`
 - `[rp:server-region]`
 - `[rp:server-rp-label]`
 - `[rp:server-rp-short-label]`
 - `[rp:server-rp-short]`
 - `[rp:server-rp]`
 - `[rp:server-star]`
 - `[rp:server-subregion-label]`
 - `[rp:server-subregion]`
 - `[rp:server-type-label]`
 - `[rp:server-type-short-label]`
 - `[rp:server-type-short]`
 - `[rp:server-type]`
 - `[rp:server]`
 - `[rp:sex-label]`
 - `[rp:sex]`
 - `[rp:sexcolor]`
 - `[rp:sexicon]`
 - `[rp:sexual-orientation-label]`
 - `[rp:sexual-orientation]`
 - `[rp:sexuality-label]`
 - `[rp:sexuality]`
 - `[rp:shape-label]`
 - `[rp:shape]`
 - `[rp:shorttitle-label]`
 - `[rp:shorttitle]`
 - `[rp:sizebuff-label]`
 - `[rp:sizebuff]`
 - `[rp:sizebufficon]`
 - `[rp:slogan-label]`
 - `[rp:slogan]`
 - `[rp:species-label]`
 - `[rp:species]`
 - `[rp:speciesicon]`
 - `[rp:status-label]`
 - `[rp:status]`
 - `[rp:statuscolor]`
 - `[rp:statusicon]`
 - `[rp:storyteller]`
 - `[rp:style-all-icon]`
 - `[rp:style-all-icons]`
 - `[rp:style-ask-label]`
 - `[rp:style-ask]`
 - `[rp:style-battle-icon]`
 - `[rp:style-battle-label]`
 - `[rp:style-battle-long-label]`
 - `[rp:style-battle-long]`
 - `[rp:style-battle]`
 - `[rp:style-death-icon]`
 - `[rp:style-death-label]`
 - `[rp:style-death-long-label]`
 - `[rp:style-death-long]`
 - `[rp:style-death]`
 - `[rp:style-guild-icon]`
 - `[rp:style-guild-label]`
 - `[rp:style-guild-long-label]`
 - `[rp:style-guild-long]`
 - `[rp:style-guild]`
 - `[rp:style-ic-icon]`
 - `[rp:style-ic-label]`
 - `[rp:style-ic-long-label]`
 - `[rp:style-ic-long]`
 - `[rp:style-ic]`
 - `[rp:style-icons]`
 - `[rp:style-injury-icon]`
 - `[rp:style-injury-label]`
 - `[rp:style-injury-long-label]`
 - `[rp:style-injury-long]`
 - `[rp:style-injury]`
 - `[rp:style-no-label]`
 - `[rp:style-no]`
 - `[rp:style-ooc-label]`
 - `[rp:style-ooc]`
 - `[rp:style-romance-icon]`
 - `[rp:style-romance-label]`
 - `[rp:style-romance-long-label]`
 - `[rp:style-romance-long]`
 - `[rp:style-romance]`
 - `[rp:style-yes-label]`
 - `[rp:style-yes]`
 - `[rp:target-class-label]`
 - `[rp:target-class]`
 - `[rp:target-color]`
 - `[rp:target-details-label]`
 - `[rp:target-details]`
 - `[rp:target-gender-label]`
 - `[rp:target-gender]`
 - `[rp:target-gendercolor]`
 - `[rp:target-gendericon]`
 - `[rp:target-icon]`
 - `[rp:target-label]`
 - `[rp:target-me-label]`
 - `[rp:target-me]`
 - `[rp:target-mecolor]`
 - `[rp:target-name-label]`
 - `[rp:target-name]`
 - `[rp:target-race-label]`
 - `[rp:target-race]`
 - `[rp:target-status]`
 - `[rp:target-statuscolor]`
 - `[rp:target-statusicon]`
 - `[rp:target-title-label]`
 - `[rp:target-title]`
 - `[rp:target]`
 - `[rp:tattoos-label]`
 - `[rp:tattoos]`
 - `[rp:title-full-label]`
 - `[rp:title-full]`
 - `[rp:title-label]`
 - `[rp:title-long-label]`
 - `[rp:title-long]`
 - `[rp:title-short-label]`
 - `[rp:title-short]`
 - `[rp:title]`
 - `[rp:totalrp3]`
 - `[rp:totalrp]`
 - `[rp:toyou-label]`
 - `[rp:toyou]`
 - `[rp:tribe-label]`
 - `[rp:tribe]`
 - `[rp:trp-extended]`
 - `[rp:trp3-extended]`
 - `[rp:trp3]`
 - `[rp:trp]`
 - `[rp:trpe]`
 - `[rp:voiceclaim-label]`
 - `[rp:voiceclaim]`
 - `[rp:volunteer-icon]`
 - `[rp:volunteer]`
 - `[rp:weight-label]`
 - `[rp:weight]`
 - `[rp:weightcolor]`
 - `[rp:whisper-label]`
 - `[rp:whisper]`
 - `[rp:xp-icon]`
 - `[rp:xp]`
 - `[rp:xrp]`
 - `[rp:years-ago-label]`
 - `[rp:years-ago]`
 - `[rp:years-label]`
 - `[rp:years-old-label]`
 - `[rp:years-old]`
 - `[rp:years]`
 