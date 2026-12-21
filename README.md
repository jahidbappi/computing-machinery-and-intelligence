<p align="center">
  <img src="assets/banner.svg" alt="Computing Machinery and Intelligence — A. M. Turing, Mind, 1950" width="100%">
</p>

<p align="center">
  <a href="https://doi.org/10.1093/mind/LIX.236.433"><img alt="DOI" src="https://img.shields.io/badge/DOI-10.1093%2Fmind%2FLIX.236.433-1f2533?style=for-the-badge"></a>
  <a href="https://academic.oup.com/mind/article/LIX/236/433/986238"><img alt="Read the paper" src="https://img.shields.io/badge/Read_the_paper-Oxford_Academic-e8c27a?style=for-the-badge"></a>
  <img alt="Published" src="https://img.shields.io/badge/Published-October_1950-9aa3b5?style=for-the-badge">
  <img alt="Status" src="https://img.shields.io/badge/Status-Read_✓-2ea44f?style=for-the-badge">
</p>

<p align="center"><em>“I propose to consider the question, ‘Can machines think?’”</em> (p. 433)</p>

These are my reading notes on Alan Turing's 1950 paper, the one that introduced the **imitation game**, now known as the Turing test. The notes go through the paper section by section, list the nine objections Turing answers, and quote its best-known lines with page numbers. Every citation format you might need is below.

> **The paper itself isn't in this repo.** It's free to read on Oxford Academic:
> **https://academic.oup.com/mind/article/LIX/236/433/986238**

---

## 📌 Citation

**Turing, A. M. (1950). Computing machinery and intelligence. *Mind, 59*(236), 433–460. https://doi.org/10.1093/mind/LIX.236.433**

<details>
<summary><b>BibTeX</b></summary>

```bibtex
@article{turing1950computing,
  author    = {Turing, A. M.},
  title     = {Computing Machinery and Intelligence},
  journal   = {Mind},
  volume    = {LIX},
  number    = {236},
  pages     = {433--460},
  year      = {1950},
  month     = oct,
  publisher = {Oxford University Press},
  doi       = {10.1093/mind/LIX.236.433},
  url       = {https://academic.oup.com/mind/article/LIX/236/433/986238}
}
```

Also in [`citation/turing1950.bib`](citation/turing1950.bib). [`citation/turing1950.ris`](citation/turing1950.ris) imports into Zotero, Mendeley or EndNote.
</details>

<details>
<summary><b>APA, MLA, Chicago, Harvard, IEEE</b></summary>

| Style | Citation |
|---|---|
| **APA 7** | Turing, A. M. (1950). Computing machinery and intelligence. *Mind, 59*(236), 433–460. https://doi.org/10.1093/mind/LIX.236.433 |
| **MLA 9** | Turing, A. M. “Computing Machinery and Intelligence.” *Mind*, vol. 59, no. 236, 1950, pp. 433–60, https://doi.org/10.1093/mind/LIX.236.433. |
| **Chicago 17** (author-date) | Turing, A. M. 1950. “Computing Machinery and Intelligence.” *Mind* 59 (236): 433–60. https://doi.org/10.1093/mind/LIX.236.433. |
| **Harvard** | Turing, A.M. (1950) ‘Computing machinery and intelligence’, *Mind*, 59(236), pp. 433–460. Available at: https://doi.org/10.1093/mind/LIX.236.433. |
| **IEEE** | A. M. Turing, “Computing machinery and intelligence,” *Mind*, vol. LIX, no. 236, pp. 433–460, Oct. 1950, doi: 10.1093/mind/LIX.236.433. |

*Mind* printed the volume number in Roman numerals (LIX = 59). APA, MLA and Chicago use the Arabic number.
</details>

On GitHub, the **“Cite this repository”** button in the sidebar gives you the paper's citation, generated from [`CITATION.cff`](CITATION.cff).

---

## 🧭 The paper at a glance

| | |
|---|---|
| **Author** | Alan Mathison Turing (1912–1954), Victoria University of Manchester |
| **Journal** | *Mind: A Quarterly Review of Psychology and Philosophy* |
| **Issue** | Vol. LIX, No. 236, October 1950 |
| **Pages** | 433–460 (28 pages, 7 sections) |
| **Big idea** | Swap the vague question *“Can machines think?”* for a game you can actually run: can a machine's typed answers fool an interrogator? |

## 🗺️ Section by section

| § | Section | Pages | What it says |
|---|---|---|---|
| 1 | **The Imitation Game** | 433–434 | An interrogator talks by teleprinter to a man (A) and a woman (B) and must work out which is which. Turing then asks: *what happens when a machine takes the part of A?* |
| 2 | **Critique of the New Problem** | 434–435 | The game separates intellect from physical appearance. A short sample conversation (a sonnet, a sum, a chess problem) shows the range of questions an interrogator could ask. |
| 3 | **The Machines Concerned in the Game** | 435–436 | Only **digital computers** may take part, which rules out anything “born in the usual manner”. |
| 4 | **Digital Computers** | 436–439 | Store, executive unit and control. Programming is described as a book of rules. He also covers computers with a random element. |
| 5 | **Universality of Digital Computers** | 439–442 | Discrete-state machines. One digital computer, suitably programmed, can imitate any discrete-state machine, so the question becomes about *programming*, not new hardware. |
| 6 | **Contrary Views on the Main Question** | 442–454 | Turing's own predictions, then nine objections and his replies (see the next table). |
| 7 | **Learning Machines** | 454–460 | Don't program an adult mind. Build a **child machine** and *educate* it with rewards and punishments. A random element may help. |

## ⚔️ The nine objections

| # | Objection (page) | The claim | Turing's reply, in short |
|---|---|---|---|
| 1 | **Theological** (443) | Thinking belongs to the immortal soul, and God gave souls only to humans. | That limits God's omnipotence. Theological arguments have been wrong before: Galileo and the Copernican theory. |
| 2 | **“Heads in the Sand”** (444) | The consequences of thinking machines would be too dreadful, so let's hope they can't exist. | Not substantial enough to need a reply. *“Consolation would be more appropriate.”* |
| 3 | **Mathematical** (444) | Gödel's and Turing's own results show limits on what discrete-state machines can do. | No one has shown that human intellect has no such limits, and humans give wrong answers too. |
| 4 | **Argument from Consciousness** (445) | Jefferson's Lister Oration: no machine equals a brain until it writes a sonnet *because of* what it feels. | Taken to its extreme this is **solipsism**. A viva voce exam would show whether the machine really understands, as in the Mr. Pickwick dialogue. |
| 5 | **Various Disabilities** (447) | “You'll never make one do X”: be kind, fall in love, *enjoy strawberries and cream*, make mistakes… | These are inductions from the limited machines people have seen so far, and many are the consciousness argument in disguise. |
| 6 | **Lady Lovelace's Objection** (450) | *“The Analytical Engine has no pretensions to originate anything.”* | Machines take Turing by surprise all the time. A machine that learns could produce something new. |
| 7 | **Continuity in the Nervous System** (451) | The brain isn't a discrete-state machine. | Over a teleprinter the interrogator can't tell the difference, just as a digital computer can imitate a differential analyser. |
| 8 | **Informality of Behaviour** (452) | No set of rules could cover every situation. | This confuses *rules of conduct* with *laws of behaviour*. We can't be sure no such laws exist for us. |
| 9 | **Extra-Sensory Perception** (453) | Telepathy would let humans beat machines at the game. | Turing calls the evidence for telepathy “overwhelming” and suggests a **“telepathy-proof room”**. It's a surprising moment from 1950. |

## 💬 Lines worth remembering

> “The original question, ‘Can machines think?’ I believe to be too meaningless to deserve discussion.” (p. 442)

> “I believe that in about fifty years' time it will be possible to programme computers, with a storage capacity of about 10⁹, to make them play the imitation game so well that an average interrogator will not have more than 70 per cent. chance of making the right identification after five minutes of questioning.” (p. 442)

> “…at the end of the century the use of words and general educated opinion will have altered so much that one will be able to speak of machines thinking without expecting to be contradicted.” (p. 442)

> “Instead of trying to produce a programme to simulate the adult mind, why not rather try to produce one which simulates the child's?” (p. 456)

> “We can only see a short distance ahead, but we can see plenty there that needs to be done.” (p. 460, the last line)

## 🔭 Reading it today

- **The prediction.** Turing gave his test concrete terms: storage of about 10⁹ binary digits (roughly 125 MB), an *average* interrogator, **five minutes** of questioning, and no more than a **70%** chance of guessing right. Today's language models get compared against exactly these numbers.
- **Learning over programming.** §7 asks for a machine with *“rather little mechanism, and lots of blank sheets”* that learns from experience, with rewards, punishments and some randomness. That is close to how machine learning works today.
- **Engineering estimates.** He reckons the brain stores 10¹⁰ to 10¹⁵ binary digits and that he writes about *a thousand digits of programme a day*. He argues that the hard part of building such a machine is programming it, not the hardware.

## 📚 Works Turing cites (p. 460)

- Samuel Butler, *Erewhon* (1865): chapters 23–25, “The Book of the Machines”
- Alonzo Church, “An Unsolvable Problem of Elementary Number Theory”, *American J. of Math.*, 58 (1936)
- K. Gödel, “Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme, I” (1931)
- D. R. Hartree, *Calculating Instruments and Machines* (1949)
- S. C. Kleene, “General Recursive Functions of Natural Numbers”, *American J. of Math.*, 57 (1935)
- G. Jefferson, “The Mind of Mechanical Man”, Lister Oration, *British Medical Journal* (1949)
- Countess of Lovelace, “Translator's notes to an article on Babbage's Analytical Engine”, *Scientific Memoirs*, vol. 3 (1842)
- Bertrand Russell, *History of Western Philosophy* (1940)
- A. M. Turing, “On Computable Numbers, with an Application to the Entscheidungsproblem”, *Proc. London Math. Soc.* (2), 42 (1937)

---

<sub>The notes in this repo are © 2026 Md. Jahidul Islam, licensed under <a href="LICENSE">CC BY 4.0</a>. The quotations are short excerpts used for commentary. The paper belongs to its rights holders and is not included here. Read it at <a href="https://doi.org/10.1093/mind/LIX.236.433">doi.org/10.1093/mind/LIX.236.433</a>.</sub>
