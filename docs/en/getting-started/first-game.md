# Your first game

This walkthrough makes a new game, adds a card, changes the hero and plays the result. It takes about 15 minutes.

## 1. Make a new project

1. Choose **Tools > Roguelike Deckbuilder Maker > New Project...**.
2. Type the game title, for example `Night Road`. The play screen's title shows it.
3. Pick a folder inside `Assets` and a file name for the project asset. The project's own pictures and sounds will go next to it.
4. A dialog shows the content check result. Project Overview opens.


The new project has a small starter set:

| Content | What you get |
|---|---|
| Hero | "Hero", with a 10-card deck: 5 × Cut and 5 × Brace |
| Cards | Cut (deal 6 damage) and Brace (gain 5 Guard), both neutral Starter cards |
| Enemies | Shade (normal, one move "Lunge") and Warden (boss, one move "Slam") |
| Encounters | Shade (normal) and Warden (boss) |
| Run rules | The defaults |

It also has the default Art Library and Sound Library.

## 2. Set the title and subtitle

In **Project Overview**, under **Game**:

1. Check **Game title**.
2. Type a **Subtitle**, for example `A short walk after dark`. Empty shows no line.

## 3. Open the Maker window

Choose **Tools > Roguelike Deckbuilder Maker > Maker Window**. All editors are pages in this one window. The **Game project** field at the top picks the project for every page. See [The Maker window](../editors/maker-window.md).

## 4. Make a card

1. Click **Cards** in the left list.
2. Press **New**. A card "New Card" appears, with one step: **Hit** for 6 damage.
3. Set **Name** to `Twin Cut`.
4. Press **Change ID…** and type `card.twin-cut`. References to the card are updated for you.
5. In the step row, set **Damage** to `4` and **×** to `2`. The text under the steps now reads like "Deal 4 damage 2 times."
6. Press **+ Step** and choose **Status > Apply status**. Pick **Exposed** and set the amount to `1`.
7. Under **Card picture**, open **Choose another picture** and pick one.
8. Under **Upgrade**, tick **Has upgrade**. Press **+ Step change**, pick step 1, **Amount**, `+ 2`.

The preview column shows the card face and the upgraded card.


!!! tip
    Leave **Description** empty. The game writes the card text from the steps, and it stays correct when you change numbers.

New cards are **neutral** by default, so they can appear for every hero. Set **Pool** to a hero's pool to limit a card to that hero.

## 5. Change the hero

1. Click **Heroes**, then select **Hero**.
2. Set **Name** to `Walker` and pick a **Hero picture**.
3. Set **Max HP** to `60`.
4. Under **Starting deck**, use **Add card…** to add `Twin Cut`. Press **−** next to Cut to remove one copy.

## 6. Test the game

You can test in three ways. Use the first two while you build.

- **Play Preview** (fast check): in the Hero Editor preview, press **Play this hero**. Play Preview opens on that hero. Press **Run to end** to watch an automatic player play a whole run.
- **Game Screen** (play it yourself): choose **Tools > Roguelike Deckbuilder Maker > Game Screen**. Pick your hero and press **New run**.
- **Player Screen** (the real scene): choose **Tools > Roguelike Deckbuilder Maker > Player Screen**, then press Play.

![Play Preview after a run](../../assets/images/play-preview.png)

## 7. Check for problems

Go back to **Project Overview**. The **Problems** section lists content errors and warnings, grouped by item. Click an item to open it in its editor. A game with errors cannot start.

The starter set is small on purpose. Before long, add:

- elite encounters (the Encounter Editor lists chapters that have none under **Notes for the whole project**),
- events, relics and potions, so the map rooms and rewards have something to offer,
- more cards for the hero's pool, so card rewards have choices.

## Next steps

- Read [Run flow](../concepts/run-flow.md) and [Combat](../concepts/combat.md).
- Open the [sample project](sample-project.md) next to yours and copy ideas.
