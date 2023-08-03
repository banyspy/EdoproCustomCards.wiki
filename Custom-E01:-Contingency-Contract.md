# Overview
Contingency Contract is a special card that will allow you to adjust your current duel to be way harder than it normally is, by adjust several condition that will take effect for the rest of duel. The harsher the condition, the more **Risk** count it give. Your goal is to push **Risk** count as high as possible, or just play for fun.<br> It is largely inspire by **[Contingency Contract](https://arknights.fandom.com/wiki/Contingency_Contract)** gamemode from **[Arknight](https://www.arknights.global/)** game, even copy its name.

# How to use

<p align="center">
  <img width="200px" height="100%" src="https://github.com/banyspy/EdoproCustomCards/blob/assets/ContingencyContractInDeck.PNG?raw=true">
</p>

<br>Simply include the card in your deck and start duel.<br><br>

<p align="center">
  <img width="40%" height="100%" src="https://github.com/banyspy/EdoproCustomCards/blob/assets/ContingencyContractMainOption.PNG?raw=true">
</p>

<br>At the beginning of duel, card will dissappear and prompt you to choose option and then proceed to duel. <br>
If you choose **Introduce Contingeny Contract** then prompt will show you short introduction to Contingeny Contract.<br>
If you choose **Preset** then the operation will finish with preselect option (#1 is **No Risk**, #2 is **Max Risk**, We will learn about what risk is later)<br>
If you choose **Choose by yourself** then you will prompt to the next page that will show you numerous option to choose.<br><br>

<p align="center">
  <img width="40%" height="100%" src="https://github.com/banyspy/EdoproCustomCards/blob/assets/ContingencyContractRiskSelection.PNG?raw=true">
</p>

<br>These are option that you can choose to change how the current duel change.<br>
Aside from those effect option, there are:<br>
**Full Explanation** (Self Explanatory)<br>
**Total Risk Amount** Show total risk amount of all previous option you chose combined.<br>
**Skip the rest** Choose the same option for current option and every other remaining option, either no risk at all or option with highest risk count<br>
**Back to Previous Risk** Undo the last option you chose and go back to make new decision.<br><br>

<p align="center" valign="center">
  <img width="15%" height="100%" src="https://github.com/banyspy/EdoproCustomCards/blob/assets/ContingencyContractInGameRiskPlayer.PNG?raw=true">
  <img width="15%" height="100%" src="https://github.com/banyspy/EdoproCustomCards/blob/assets/ContingencyContractInGameRiskOpponent.PNG?raw=true">
</p>

You can also tap/move your mouse at the player's name to show the Risk that you chosen<br>

# Default Ruling
Regardless of option you choose to increase difficulty, these are effect that will be made:<br>
1. Your **opponent has no hand limit**<br>
2. Your **opponent cannot be defeated by other way than bring their LP down to 0**.<br>

# Risk and Contract
Risk are number to determine the harshness of each condition and difficulty of challenge when multiple condition are together in a single gameplay.<br>
Contract are the condition that change gameplay of current duel and has Risk count for each of them depend on its difficulty. Although the term **Risk** can also be used to call them as well.<br>
Contract will be catergorized base on what kind of effect it take, each of category can only have one option chosen.<br><br>
Here are summarize of all risk you can chosen, their Risk count and effect<br>

<details open>
<summary>

#### How to read table </summary>
<table>
         <tr>
            <td valign="center">
                Name
            </td>
            <td align="center">
                Risk Amount
            </td>
            <td align="center">
                Effect
            </td>
        </tr>
</table>
</details>

<details open>
<summary>

### Rejuvenation</summary>
<table>
        <tr>
            <td valign="center">
                Rejuvenation I
            </td>
            <td valign="center">
                ⚫
            </td>
            <td valign="center">
                ⚪
            </td>
            <td valign="center">
                ⚪
            </td>
            <td valign="center">
                Opponent gain 1000 LP per End Phase
            </td>
        </tr>
        <tr>
            <td valign="center">
                Rejuvenation II
            </td>
            <td valign="center">
                🟤
            </td>
            <td valign="center">
                🟤
            </td>
            <td valign="center">
                ⚪
            </td>
            <td valign="center">
                Opponent gain 2000 LP per End Phase
            </td>
        </tr>
        <tr>
            <td valign="center">
                Rejuvenation III
            </td>
            <td valign="center" width="20px">
                🔴
            </td>
            <td valign="center" width="20px"  >
                🔴
            </td>
            <td valign="center" width="20px" >
                🔴
            </td>
            <td valign="center">
                Opponent gain 4000 LP per End Phase
            </td>
        </tr>
</table>
</details>

### Extra Draw
<table>
        <tr>
            <td valign="center">
                Extra Draw I
            </td>
            <td valign="center">
                ⚫⚪⚪
            </td>
            <td valign="center">
                Opponent draw extra 1 card in Draw Phase
            </td>
        </tr>
        <tr>
            <td valign="center">
                Extra Draw II
            </td>
            <td valign="center">
                🟤🟤⚪
            </td>
            <td valign="center">
                Opponent draw extra 2 cards in Draw Phase
            </td>
        </tr>
        <tr>
            <td valign="center">
                Extra Draw III
            </td>
            <td valign="center">
                🔴🔴🔴
            </td>
            <td valign="center">
                Opponent draw extra 3 cards in Draw Phase
            </td>
        </tr>
</table>

### Strengthen
<table>
        <tr>
            <td valign="center">
                Strengthen I
            </td>
            <td valign="center">
                ⚫⚪⚪
            </td>
            <td valign="center">
                Your opponent monster's ATK/DEF +20%
            </td>
        </tr>
        <tr>
            <td valign="center">
                Strengthen II
            </td>
            <td valign="center">
                🟤🟤⚪
            </td>
            <td valign="center">
                Your opponent monster's ATK/DEF +30%
            </td>
        </tr>
        <tr>
            <td valign="center">
                Strengthen III
            </td>
            <td valign="center">
                🔴🔴🔴
            </td>
            <td valign="center">
                Your opponent monster's ATK/DEF +50%
            </td>
        </tr>
</table>

### Weaken
<table>
        <tr>
            <td valign="center">
                Weaken I
            </td>
            <td valign="center">
                ⚫⚪⚪
            </td>
            <td valign="center">
                Your monster's ATK/DEF -20%
            </td>
        </tr>
        <tr>
            <td valign="center">
                Weaken II
            </td>
            <td valign="center">
                🟤🟤⚪
            </td>
            <td valign="center">
                Your monster's ATK/DEF -30%
            </td>
        </tr>
        <tr>
            <td valign="center">
                Weaken III
            </td>
            <td valign="center">
                🔴🔴🔴
            </td>
            <td valign="center">
                Your monster's ATK/DEF -50%
            </td>
        </tr>
</table>

### Targeting Detection
<table>
        <tr>
            <td valign="center">
                Targeting Detection
            </td>
            <td valign="center">
                🟤🟤⚪
            </td>
            <td valign="center" align="center">
                Once per turn, your first card or effect<br> that target your opponent's monster that<br> will be resolved will be negated
            </td>
        </tr>
</table>

### Struggle
<table>
        <tr>
            <td valign="center">
                Struggle
            </td>
            <td valign="center">
                🟤🟤⚪
            </td>
            <td valign="center" align="center">
                Each monster your opponent control<br>cannot be destroyed by battle once per turn 
            </td>
        </tr>
</table>

### Tactical Defense
<table>
        <tr>
            <td valign="center">
                Tactical Defense
            </td>
            <td valign="center">
                🟤🟤⚪
            </td>
            <td valign="center" align="center">
                Each monster your opponent control<br>cannot be destroyed by card effect once per turn 
            </td>
        </tr>
</table>

### Unyielding Command
<table>
        <tr>
            <td valign="center">
                Unyielding Command
            </td>
            <td valign="center">
                🔴🔴🔴
            </td>
            <td valign="center" align="center">
                Your first card effect that will be<br>resolved each turn is negated
            </td>
        </tr>
</table>

### Extra life
<table>
        <tr>
            <td valign="center">
                Extra life I
            </td>
            <td valign="center">
                🟤🟤⚪
            </td>
            <td valign="center">
                1 Extra Lifes
            </td>
        </tr>
        <tr>
            <td valign="center">
                Extra life II
            </td>
            <td valign="center">
                🔴🔴🔴
            </td>
            <td valign="center">
                2 Extra Lifes
            </td>
        </tr>
        <tr>
            <td valign="center" align="center" colspan="3">
                When your opponent LP reach 0 while they have "Extra Life" left,<br>
                they don't be defeated, instead deduct 1 "Extra Life"<br>
                and remains invincible for the rest of the turn.<br>
                "Extra Life" can only be deducted once per turn.<br>
                If LP is 0 at the end of turn, LP become 1.
            </td>
        </tr>
</table>

### Harsh Terrain
<table>
        <tr>
            <td valign="center">
                Harsh Terrain I-A
            </td>
            <td valign="center">
                ⚫⚪⚪
            </td>
            <td valign="center">
                Select 1 of your Main Monster zone. It become unusable.
            </td>
        </tr>
        <tr>
            <td valign="center">
                Harsh Terrain I-B
            </td>
            <td valign="center">
                ⚫⚪⚪
            </td>
            <td valign="center">
                Select 1 of your Spell/Trap zone. It become unusable.
            </td>
        </tr>
        <tr>
            <td valign="center">
                Harsh Terrain II
            </td>
            <td valign="center">
                🟤🟤⚪
            </td>
            <td valign="center">
                Select 1 each of your Main Monster zone and Spell/Trap zone.<br>They become unusable.
            </td>
        </tr>
</table>

### Uncontrollable Fury
<table>
        <tr>
            <td valign="center">
                Uncontrollable Fury
            </td>
            <td valign="center">
                ⚫⚪⚪
            </td>
            <td valign="center" align="center">
                Your monster must attack,if able
            </td>
        </tr>
</table>

### Glorious Headstart
<table>
        <tr>
            <td valign="center">
                Glorious Headstart
            </td>
            <td valign="center">
                🔴🔴🔴
            </td>
            <td valign="center" align="center">
                At the start of duel, your opponent can special summon 1 monster<br> from their deck or extra deck, ignoring its summoning condition.
            </td>
        </tr>
</table>