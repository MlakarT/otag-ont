# Otag-ont: Scryfall Oracle Tag Ontology

An ontology of [Scryfall](https://scryfall.com)'s oracle tags with typed **synergy edges** between them, and a graph viewer to explore it.
Tags form a hierarchy (a card tagged `pridemate` is also `lifegain-matters`); edges say how two kinds of card interact:
a producer **feeds** a payoff, a permission **enables** an effect, a hate effect **conflicts with** an engine, two tags **substitute for** each other.

**Open the viewer:** https://MlakarT.github.io/otag-ont/

## Using it
- Search a tag, alias or card. Focus a **tag** to see its parents, children, cards and synergy edges; focus a **card** to see every edge that holds for it, including the ones inherited from its tags' ancestors (faded, "via ...").
- **edge types** filters relations; **fluff tags** shows non-mechanical tags (card names, errata, cycles, printing trivia), hidden by default.
- Each edge was derived from a rule over the tags' cards and checked against two example cards (its witnesses).

## Feedback (beta)
Don't see a connection that should be there, or see one that's wrong? [Report it here](https://docs.google.com/forms/d/e/1FAIpQLSdIkaHQMljQmqsZRWy-QpMuBhiP6fmEAGauEsfCu08v60NXKA/viewform?usp=publish-editor) or [contact me on Discord](https://discord.com/users/258951928581455883)
Reports are used as evidence for the rules that derive edges; nothing is added by hand.

## Data and credits
- Card data and oracle tags: [Scryfall](https://scryfall.com) bulk data and the [Scryfall Tagger](https://tagger.scryfall.com) community. This project is not affiliated with or endorsed by Scryfall.
- Card images are loaded from Scryfall and shown uncropped.
- Otag-ont: Scryfall Oracle Tag Ontology is unofficial Fan Content permitted under the Fan Content Policy. Not approved/endorsed by Wizards. Portions of the materials used are property of Wizards of the Coast. ©Wizards of the Coast LLC.

## Updates
See [CHANGELOG.md](CHANGELOG.md): one entry per data update, with what changed.
