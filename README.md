# Papers worth reading

A small archive of the AI research papers worth reading, laid out as **timelines by field**: neural networks, machine learning & training, language models, computer vision, robotics & reinforcement learning, and safety & security.

Each entry gives the year, the paper's **main finding in one line**, and its title, which opens the full paper (usually its free arXiv page). **Built on** and **Led to** link each paper to the ones before and after it, so you can follow an idea from where it started to the technique that improved on or replaced it: LSTM → attention → the transformer, RLHF → DPO → GRPO → DeepSeek-R1, abliteration → its follow-ups and defences.

A **Further reading & learning** section ends the page: 28 free resources, with six to take in order first (3Blue1Brown → Karpathy's Zero to Hero → fast.ai → *Understanding Deep Learning* → the Hugging Face LLM course → *The Illustrated Transformer*), then the rest grouped by field.

**Every link is open, free and needs no sign-in.** Papers link to arXiv, the proceedings, or an author's or lab's own PDF, never a publisher page with a paywall or login. `verify.mjs` refuses known walled hosts (doi.org, ACM, Nature, IEEE, APA, MIT Press, Springer, Coursera and others).

Read it at **[lovespark.love/papers](https://lovespark.love/papers/)**, or open `index.html` in any browser. `index.html` is one self-contained file, and so is each study guide in `guides/`: fonts and the mascot are inlined, it makes no network requests, and nothing leaves your machine except the papers you choose to open.

## Editing

`data/papers.json` is the source of truth. `index.html` is generated from it:

```bash
python3 scripts/build.py           # regenerate index.html
node scripts/verify.mjs            # offline: build freshness, links point forward in time, anchors, no network, no personal paths
python3 guides-src/build.py         # rebuild the study guides in guides/ (then rerun scripts/build.py)
python3 -I scripts/check_links.py  # online: every arXiv title matches arXiv, every other link resolves
```

To add a paper, add an object to `papers` with `id`, `field`, `year`, `short`, `title`, `authors`, `venue`, `finding`, `url` and `next` (ids of later papers that built on or replaced it), then run all three. Findings are one-line summaries in our own words, never quotes. Incident reports carry `"kind": "Incident report"` so they are never mistaken for peer-reviewed work. A paper with no free, no-sign-in copy carries `"nofree": "<explainer name>"`: it is labelled **No free copy** and its `url` points to a free explainer instead.

## Design and accessibility

Set `"guide": false` on a paper to deliberately omit its study guide. Keep both its guide source and generated guide absent; the build omits guide links and the verifier checks that they stay absent. A paper entry does not require creating a guide when this flag is set.

Same template as the [Qwen guide](https://lovespark.love/qwen-guide/): flat paper, hairline rules, a contents rail of numbered field cards. The **Change Font & Theme** menu has the five LoveSpark themes (Basalt, Bubblegum, Retro Pink, Dark Noir and Beige Paper) and the four **Korean** themes from the LoveSpark Retro Cursor extension's popup: Seoul Y2K 서울 (the default for new readers), Gingham Sticker 깅엄, Holo Mochi 모찌 and Neon Usagi 네온. Each keeps its own palette, background and card style, and the build refuses any theme whose text falls below 4.8:1 contrast against anything it can sit on, gradient stops included. Six reading fonts: Serif, Sans, OpenDyslexic, and the extension's Lexend, Comfortaa and Atkinson Hyperlegible (all SIL OFL 1.1, bundled in the file). Keyboard navigation, visible focus, `prefers-reduced-motion`, and it works down to 320 px.

## License

MITNC-1.0. The papers belong to their authors; this archive only links to them.

100% local · no tracking · made for neurodivergent learners 🐺
