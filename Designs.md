The product design document shows how each tool was meant to look and behave inside Discord before it was built. It has four boards: the main control entry and one board for each tool.

![Product design document: four annotated boards of Discord mock-ups](images/product-design-document.jpg)

Open the image, or the [original PDF](https://github.com/qinghuai999/DECO-3500-Team-07-Mermer-Coming/blob/main/Team%20Document/04-MVP%20%26%20Product%20Design/Product_Design_Document.pdf), to read it at full size.

## What each board shows

The notes below are the annotations written on the boards.

**1. Main control entry**

- When the bot is invited to this channel, it will automatically send a message containing a panel with three tools. Clicking each tool will trigger the related feature.
- Users can also use “/tools” to bring up the Pally tool panel.

**2. Random Pick**

- After clicking “Random Pick”, the prompt appears. It is visible to everyone in this server.
- It then turns into a rolling animation and stops on the result after 3 seconds. The name list is pulled from members in the voice channel.
- Finally, the name and its description text will be displayed.

**3. Trait Picker**

- After clicking “Trait Picker”, the bot will randomly choose one user in the voice channel and introduce the rules.
- Then a private message will pop up on the screen of every user in the voice channel for them to make their selection. Each message contains different words.
- After submitting the words, the text prompt will show up.
- Finally, an AI-edited summary will be displayed to everyone.

**4. Excuse Generator**

- After clicking “Excuse Generator”, the bot will pop up a private message with multiple categories for you to select from.
- After selecting a specific category, the bot generates an excuse text that users can copy. If users dislike this excuse, they can click “Try another” to generate a new one.
- The old excuse will disappear and be replaced by the new one.

## What changed when it was built

The prototype follows these boards closely. The differences are listed here, and the reasons and full behaviour are in the [Requirements](Requirements) page, which records what changed in each version.

| In the design document | In the prototype |
|---|---|
| The panel is sent automatically when the bot is invited; `/tools` brings it up again | Any member types `/social` to bring up the panel, and nobody can see who asked. A pinned panel is optional |
| Trait Picker asks each player for one or two words | One word per player, from 24 words in three groups, locked with `Submit`. A round lasts up to 30 seconds |
| Trait Picker ends with an AI-edited summary | The title and text come from a hand-written library with an entry for every word and every pair of words. No AI is used at run time |
| The round ends when the summary is shown | The player described can reply on the same card |
| Excuse Generator gives a private text with `Copy text` and `Try another` | A private preview with `Send`, `Another One` and `Cancel`. `Send` posts the excuse publicly with a plain announcement line |
| The excuse category is called Blame | It is called Defence |
| Random Pick shows a rolling list, then the result | The same flow, in one message that changes in place. The rotation is fair and is remembered across restarts |
