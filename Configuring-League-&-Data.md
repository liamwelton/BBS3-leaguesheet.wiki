# Spreadsheet structure
The spreadsheet only has a few visible sheets, but there are several hidden ones which store data or calculate results. Most people will never need to touch these, but if you would like to customise your league or put variant rules in place, details on how to change these values are detailed below.

## Hidden sheets
To find the hidden sheets, click the burger menu in the bottom left corner of the page next to the tabs. The hidden sheets will be greyed out.

It is advised that you hide these sheets again once you have finished editing them.

## Team Roster template 
Team Rosters are all duplicates of this sheet. It is not recommended you edit this sheet, unless you are sure you know what you're doing.

## Hidden cells in visible sheets
You will notice several sheets have hidden rows or columns. These contain messy aggregate data used for the visible information, such as populating dropdown lists with the correct options. It is recommended that these are left hidden.

# League Setup
This tab contains a series of tables that allow you to set the values that determine the outcomes of your league, as well as the appearance of your league sheet.

**League Rules**
* **Win Points:** the League Points gained for winning a game.
* **Draw Points:** the League Points gained for drawing a game.
* **Lose Points:** the League Points gained for losing a game.
* **Points per Touchdown:** the League Points for each Touchdown scored.
* **Points per Casualty:** the League Points for each Casualty inflicted.
* **Major Win Touchdown Threshold:** how many Touchdowns a team needs to score for it to be considered a Major Win.
* **Bonus points for a Major Win:** how many League Points are gained for a Major Win.
* **Bonus points for a Clean Sheet:** how many League Points are gained for not conceding any Touchdowns.
* **Major Beating Casualty Threshold:** how many Casualties a team needs to inflict for it to be considered a Major Beating. 
* **Bonus Points for a Major Beating:** how many League Points are gained for a Major Beating.
* **Bonus Winnings for Not stalling:** how much additional GP a team earns for not Stalling during a match.
* **Tiebreak Points (all):** used to calculate tiebreaks when working out team League Rankings. This is best left alone.
* **Tiebreak Multipliers (all):** used to calculate tiebreaks when working out team League Rankings. This is best left alone.
* **Team Draft Budget:** how much GP each Coach gets for drafting a new Team.
* **Team Redraft Budget:** how much GP each Coach gets for redrafting an old Team.
* **Allow Megastars:** should Megastars be selected as **Star Players**.
* **Include Deathzone Rules:** should **Mercenaries** and **Inducements** from *Deathzone (2021) be included. Note: these rules are currently incompatible with *Blood Bowl 2025*, but have been included in case anybody wants to use them.
* **Allow Giants:** allow **Giants** as **Mercenaries**.
* **Include Sponsorship:** allow **Sponsors** in the League. Note: these rules are currently incompatible with *Blood Bowl 2025*, but have been included in case anybody wants to use them.

# Modifying Data
There are 6 hidden sheets that contain data relevant to the rules of Blood Bowl. These do **not** explain how to play the game, but instead determine how you can build your Team Roster.

If new Teams or rule changes occur in the middle of your league, you may need to edit this data if you want to play with the most recent rules.

## General
This sheet contains rule data related to several aspects of the game:
* **Team_Goods** lists the cost of **Team Goods** that can be purchased for teams.
* **SPP** details the **Star Player Points (SPP)** awarded for various activities.
* **Leagues** contains all the **Leagues** teams are able to play for.
* **Misc** contains other general rules.

## Teams
This sheet contains data related to the Team Types in Blood Bowl and their various rules.
* **Name:** the name of the Team Type.
* **Tier:** the offical Tier of this Team.
* **Reroll Costs:** how much **GP **it costs this team to purchase rerolls.
* **Touchdown SPP:** how much SPP a player on this team will get for scoring a Touchdown.
* **Casualty SPP:** how much SPP a player on this team will get for inflicting a Casualty.
* **Apothecary:** whether or not this team can purchase an Apothecary.
* **Has Captains:** whether or not this team can assign a player as a Captain.
* **Leagues:** the valid Leagues this team can play for.
* **Special Rules:** the Special Rules this team has associated with it.

## Positionals
This sheet contains data about the Positionals of each team.
* **Position Name:** the name of the Positional.
* **Team:** the Team Type this Positional plays for.
* **Max:** the maximum number of this Positional a team can have.
* **Cost:** how much **GP** (x1,000) this Positional costs to hire.
* **MA:** the **Movement Allowance** of this Positional.
* **ST:** the **Strength** of this Positional.
* **AG:** the **Agility** of this Positional.
* **PA:** the **Passing** of this Positional.
* **AV:** the **Armour Value** of this Positional.
* **Skills:** the Skills possessed by this Positional.
* **Hatreds:** the **Hatreds **of this Positional.
* **Primary:** the **Primary Skills** this Positional has access to through Advancements.
* **Secondary:** the **Secondary Skills** this Positional has access to through Advancements.
* **Keywords:** the **Keywords** this Positional has.
* **TV Cost Multiplier:** how much to multiply this player's **Team Value (TV)** contribution by (this is used for teams with the Low Cost Lineman Special Rule).

## Star Players
This sheet contains data about the star players available for teams to hire.
* **Name:** the name of the Star Player.
* **Leagues:** the Leagues this Star player will play for (determines which teams can take this Star Player).
* **Keywords:** the **Keywords **associated with this Star Player.
* **Max:** the maximum number of this Star Player a team can hire.
* **Megastar:** whether or not this Star Player is considered a Megastar (not currently used by the sheet, but stored here for reference).
* **Cost:** how much **GP** (x1,000) this Star Player costs to hire.
* **MA:** the **Movement Allowance** of this Star Player.
* **ST:** the **Strength** of this Star Player.
* **AG:** the **Agility** of this Star Player.
* **PA:** the **Passing** of this Star Player.
* **AV:** the **Armour Value** of this Star Player.
* **Skills:** the Skills possessed by this Star Player.
* **Hatreds:** the **Hatreds **of this Star Player.

## Skills & Traits
This sheet contains data about the skills available to players, as well as the associated advancement costs.

**Skills**
* **Name:** the name of the Skill.
* **Category:** which Category (**A**gility, **D**evious, **G**eneral, **M**utation, **P**assing, or **S**trength) this Skill belongs to.
* **Elite:** whether or not this is considered an Elite Skill (Elite Skills increase a player's **TV** by more).

**Skill_Options**
* **Random Primary:** the **TV** increase and SPP costs (escalating 1-6) for selecting this Advancement type.
* **Chosen Primary:** the **TV**increase and SPP costs (escalating 1-6) for selecting this Advancement type.
* **Chosen Secondary:** the **TV**increase and SPP costs (escalating 1-6) for selecting this Advancement type.
* **Improve AV:** the **TV**increase and SPP costs (escalating 1-6) for selecting this Advancement type.
* **Improve MA:** the **TV**increase and SPP costs (escalating 1-6) for selecting this Advancement type.
* **Improve PA:** the **TV**increase and SPP costs (escalating 1-6) for selecting this Advancement type.
* **Improve AG:** the **TV**increase and SPP costs (escalating 1-6) for selecting this Advancement type.
* **Improve ST:** the **TV**increase and SPP costs (escalating 1-6) for selecting this Advancement type.
* **Elite Bonus:** how much more an Elite Skill increases **TV**by.

**Hatreds** is a list of valid **keywords** players can select as **Hatreds**.

## Inducements
This sheet contains the **Inducements** teams can purchase.
* **Name:** the name of the **Inducement**.
* **Leagues:** which Leagues a team can be playing for and be able to take this **Inducement**.
* **Max:** the maximum number of this **Inducement** a team can take.
* **Additional:** how many additional instance of this **Inducement** a team with matching Special Rules can take.
* **Cost:** how much **GP** (x1,000) this **Inducement** costs.
* **Discounted Cost:** how much **GP** (x1,000) this **Inducement** costs a team with matching Special Rules can take.
* **Teams With Special Rules:** which Teams have Special Rules which mean they will get the Discounted Cost/Additional purchase options of this *Inducement**.
* **Ruleset:** which Ruleset the **inducement** is valid for.

## Mercenaries
This sheet contains the additional **Mercenaries** available when playing with the **Deathzone** rules in play. There settings and values appear much the same as they do for **Positionals**, so they won't be detailed here.

## Sponsors
This sheet contains **Sponsors** available, if your League includes this as a rule.
* **Name:** the name of the **Sponsor**.
* **Leagues:** which Leagues a team can be playing for and be able to take this **Sponsor**.

# Calc Sheet
The Calc: Table sheet is used to determine the rankings of the League Table. You should never need to modify this table, and it is recommended you leave the tab hidden and protected.