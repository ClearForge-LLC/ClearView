# ClearView

**An honest account of things Christians are often taught wrong, or never taught at all.**

ClearView is a set of claims about what scripture says on topics where the popular teaching and the text part ways, plus a few lenses for making sense of the text, held loosely and labelled as such. It is written for a believer who reads the Bible seriously and has noticed that some of what they were taught does not appear in it. It is not a systematic theology, and it is not an apologetic.

This repository is the document's home: the place to share it, correct it, and go deeper on it. It also holds the reading site at [clearview.clearforge.dev](https://clearview.clearforge.dev) and its companion chapbook, [The Words of Jesus](https://woj.clearforge.dev). The two are built from the same source and always published together.

## Read it

| File | What it is |
|---|---|
| [`ClearView_v4_0.md`](ClearView_v4_0.md) | **Start here.** Version 4.0, the current text. |
| [`history/ClearView_v3_3.txt`](history/ClearView_v3_3.txt) | Version 3.3 (February 2026), kept as history. Version 4.0 replaces it, and section 21 lists what was retracted and why. |

## The three labels

Every numbered section from 1 to 19 carries at least one label, and so do many of the claims inside it. A label says what kind of claim you are reading, not how sure anyone feels about it.

| Label | Name | What it means |
|---|---|---|
| **[E]** | Exegetical | The text says this, read in context and in its original language. Context, translation, genre and interpretation can still be questioned. |
| **[I]** | Inferential | This follows from [E] claims plus reasonable premises. You can accept the text and still reject the inference. |
| **[S]** | Speculative | The text inspires this but does not state it. It is a way of wondering, not a claim to believe. |

You will also see **Steelman** passages, which give the strongest case against the section they sit in.

## Corrections

The document has to be correctable or it refutes itself. If a sentence in it is false, it should come out.

To report an error, open an issue with:

1. the section number and the sentence,
2. what is wrong with it,
3. the source that shows it: the passage, or the book and page.

When a correction is accepted:

- It is made in `ClearView_v4_0.md` through a pull request, with the site rebuilt in the same change, so it can be read before it lands.
- It gets a dated row in the Amendments table in section 21.
- If a claim is withdrawn, it is added to the retractions in section 21. Retractions are never quietly removed.
- `history/` is not edited. Old versions stay as they were.

## Going deeper on one section

Longer pieces on a single section go in a `deeper/` folder, one file each, named by the section number and a short title, such as `deeper/03-bodily-resurrection.md`. There are none yet.

A piece there follows the same rules as the document. It labels its claims [E], [I] or [S], names who else holds the view, gives a fair steelman, and links back to its section. It adds to the section without replacing it: if the piece shows that the section is wrong, the section gets corrected too.

## The reading site

[`site/`](site/README.md) builds the reading site and its print editions from this document, the essays in [GalacticChristianity](https://github.com/ClearForge-LLC/GalacticChristianity) and the 329 passages in [WordsOfJesus](https://github.com/ClearForge-LLC/WordsOfJesus). The other two are read at fixed commits. A change here reaches the live site only when a new edition is built and published, so the site can be a step behind.

The plans behind it are the [north star](docs/northstar.md), the [architecture](docs/architecture.md) and the [roadmap](docs/roadmap.md).

The site grew up in GalacticChristianity and moved here in December 2026. Its earlier history is [in that repository](https://github.com/ClearForge-LLC/GalacticChristianity/commits/488f13b037876278ea91f70b43b0b24b7104c582).

## Credit

Version 4.0 is authored by Scotty and Claude, and its Provenance section says how it was written. The wider project, the reading site included, is Scotty's work with four AI models: Claude, Grok, Gemini and ChatGPT. Editorial responsibility for the text is his.
