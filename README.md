<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25453319"><img src="assets/banner.png" alt="Beyond Grothendieck I, The generation of mathematical language: from structure to generativity. Seven glass cells: PART I, LANGUAGE, L ⊔ H; THEOREM, EXTREMAL, P → 𝒫(H); CANONICAL, MAXIMAL, d♯; CRITERION, INVARIANT, U_d = U♯; PREDICATES, MINIMAL, at most |P|; GENERATIVE, DEPTH, D_r(s) = log_2 |R_r(s)|; THE OBJECT, MODELS, P = P(c)" width="100%"></a>
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25453319"><img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25453319-1E5A88?style=flat" alt="DOI 10.5281/zenodo.25453319"></a>
  <a href="https://hexagonmath.org/abs/2612.05028"><img src="https://img.shields.io/badge/Hexagon-2612.05028-1E5A88?style=flat" alt="Hexagon 2612.05028"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/paper-CC%20BY%204.0-0A131E?style=flat" alt="Paper: CC BY 4.0"></a>
  <a href="LICENSE-CODE"><img src="https://img.shields.io/badge/code-Apache%202.0-0A131E?style=flat" alt="Code: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/version-1.0.0-536372?style=flat" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/preprint-December%202026-536372?style=flat" alt="Preprint, December 2026">
  <img src="https://img.shields.io/badge/pages-64-536372?style=flat" alt="64 pages">
  <img src="https://img.shields.io/badge/series-Beyond%20Grothendieck%20I%20of%20III-1E5A88?style=flat" alt="Beyond Grothendieck I of III">
  <a href="https://orcid.org/0009-0000-8718-222X"><img src="https://img.shields.io/badge/ORCID-0009--0000--8718--222X-A6CE39?style=flat" alt="ORCID 0009-0000-8718-222X"></a>
  <a href="https://wisemotif.ai"><img src="https://img.shields.io/badge/WiseMotif.ai-AI--native%20research-0A131E?style=flat" alt="WiseMotif.ai"></a>
  <br>
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <b><a href="paper/Beyond-Grothendieck-I.pdf">Read the paper</a></b> (0.5 MiB, 64 pages) ·
  <a href="https://doi.org/10.5281/zenodo.25453319">Zenodo</a> ·
  <a href="SHA256SUMS">Checksums</a>
</p>

<p align="center">
  The trilogy: <a href="paper/Beyond-Grothendieck-I.pdf">Part I — The generation of mathematical language</a> · <a href="https://github.com/AlienMuse/beyond-grothendieck-II">Part II — The geometry of mathematical agency</a> · <a href="https://github.com/AlienMuse/beyond-grothendieck-III">Part III — The possibility of a common world</a>
</p>

# Beyond Grothendieck I

***Beyond Grothendieck I. The generation of mathematical language: from structure to generativity***

Vincent Liu · [WiseMotif.ai](https://wisemotif.ai) · Version 1.0.0 · December 2026 · doi:[10.5281/zenodo.25453319](https://doi.org/10.5281/zenodo.25453319)

A research paper of the GAI-MUA programme of WiseMotif.ai.

## Abstract

Grothendieck's structural method changed the space in which a mathematical problem is posed, while leaving unasked how the language of the problem is itself acquired. We isolate the first half of that question for finite implicational theories. Knowing the consequences of every old premise need not determine the consequences of a newly introduced predicate. Let $P$ be the ordered set of proper meet-irreducible models of the original theory and $H$ a finite set of new predicates. The maximal conservative extensions correspond bijectively to increasing maps $P \to \mathcal{P}(H)$. Every conservative extension admits a canonical maximal strengthening, and a necessary and sufficient condition determines when this strengthening leaves the full set of consequences of each old premise unchanged. We then ask which predicates a language must acquire before every further maximal addition can be defined by conjunction. A minimal solution names precisely those complements of principal ideals in $P$ that no old conjunction defines. Thus at most $\lvert P\rvert$ new predicates suffice, and the supports in a minimal solution are unique up to permutation, even when exponentially many supports are missing.

## What this is

This repository holds one paper of the trilogy *Beyond Grothendieck*, version 1.0.0: Part I, *The generation of mathematical language: from structure to generativity*. The three papers are the volumes of one work; each part takes from the earlier ones only the results it names, and recalls them where they are first needed. Together they answer three questions that structural unity leaves open: how a language acquires a new primitive; what an investigation costs; and whether several observers, whose vocabularies change, are entitled to a common world.

**Part I — The generation of mathematical language.** Grothendieck's structural method classifies structures once a vocabulary is available; it leaves unasked how the language of a problem is itself acquired. Part I isolates the first half of that question for finite implicational theories. Knowing the consequences of every old premise need not determine the consequences of a newly introduced predicate: the example that opens the paper exhibits this. For an implicational theory with model family $\mathcal{F}$ and a finite set $H$ of new predicates, the proper meet-irreducible models form an order $P = P(c)$. The maximal, that is extremal, conservative extensions by $H$ correspond bijectively to the increasing maps $\lambda\colon P \to \mathcal{P}(H)$; the models of the extension are the intersections of the sets $p \cup \lambda(p)$, and their number is $j(P)^{\lvert H\rvert}$, where $j(P)$ is the number of order ideals of $P$ (Theorem 1.1, proved in §3.5). Every conservative extension admits a canonical maximal strengthening $d^\sharp$, whose hidden answers are read from the envelope $U^\sharp(F) = \bigcap_{p \in P,\ F \subseteq p} U(p)$, the empty intersection being $H$; its answers on all old inputs agree with those of the original extension exactly when $U = U^\sharp$ (§3.7). When the condition holds the strengthening can still delete models; when it fails, a new implication with only old premises and a new conclusion becomes visible. The paper then asks which predicates a language must acquire before every further maximal addition can be defined by conjunction: a minimal solution names precisely the complements of principal ideals in $P$ that no old conjunction defines, at most $\lvert P\rvert$ new predicates suffice, and the supports of a minimal solution are unique up to permutation, even when exponentially many supports are missing (Theorem 7.5). Generative depth $D_r(s) = \log_2 \lvert \mathcal{R}_r(s)\rvert$ counts the observations reachable from a state $s$ in at most $r$ permitted moves; the expressive deficit $\Delta(c) = j(P) - \lvert\mathcal{F}\rvert$ is the number of one-letter extremal extensions in which the new letter is not a conjunction of old letters.

**Part II — The geometry of mathematical agency.** A proof records one route to a conclusion; it does not record what the investigation would have cost had the answer fallen otherwise. Part II gives a finite theory of that record. A maximal conservative extension of a finite implicational theory by one predicate is specified by an unknown up-set $U \subseteq P$ of the order of proper meet-irreducible models; the point query at $p \in P$ asks whether $p \in U$. After any consistent transcript of answers, with positive answers $Y$ and negative answers $N$, the surviving possibilities are the up-sets of the residual order $R = P \setminus ({\uparrow}Y \cup {\downarrow}N)$, and the bijection extends to an isomorphism of the cubical complexes whose cells record simultaneous changes (Theorem 4.5). The optimal worst-case number $d(R)$ of further queries therefore depends only on $R$ and satisfies the exact recursion $d(R) = 1 + \min_{p \in R} \max\{d(R \setminus {\uparrow}p),\ d(R \setminus {\downarrow}p)\}$, with $d(\varnothing) = 0$ (Theorem 6.1). Certifying a proposed answer and identifying it can cost very differently: for a proposed answer $U$ the minimal positive and maximal negative points determine the certificate $L_U \cup H_U$ (Theorem 6.3). On $r$ disjoint four-point chains there are $5^r$ maximal extensions; each admits a certificate of at most $2r$ answers, whereas identification requires $3r$ queries in the worst case (§13). Without maximality, at least $\binom{n+1}{\lceil n/2\rceil}$ interventions may be necessary on a Boolean base with $n \ge 2$ letters, while $\lvert L\rvert - 1$ always suffice for a lattice $L$ of old models, even when every consequence of every old premise is known (§6; Theorem 12.5). For finite deterministic systems the paper characterizes the coarsest state partition preserving all future observations, with a distinguishing word $a_1 \cdots a_r$ as certificate (Theorem 8.2, Corollary 8.3).

**Part III — The possibility of a common world.** Three observers may each verify every comparison they are able to make and still share no assignment; and even when a common assignment exists, a choice made before the next question is known may have no continuation answering it. Part III studies when observers are entitled to speak of a common world as their questions change. A challenge $e\colon s \to t$ carries a relation $R_e$ of admissible continuations and is chosen after the current assignment is fixed; the operator $\Phi(X)_s = \{g \in G_s : \forall e\colon s \to t\ \exists g' \in X_t,\ (g, g') \in R_e\}$.

The reconstruction operator $C$ replaces the separate ranges of the observations at $s$ by the assignments realizing them, $C_s X_s = \bigcap_i p_{si}^{-1}(p_{si}(X_s))$. The exact iteration and its reconstructed version agree at every step from every saturated input if and only if $\Phi$ preserves saturated families, equivalently $C\Phi C = \Phi C$ (Theorem 1.1); the first discrepancy can occur at any prescribed step (Theorem 6.4). The paper characterizes the existence of a least exact refinement of the observations, and four points already suffice for its failure (Theorem 6.5). For prescribed assertions, those shared by every admissible design are exactly the intersections of the prescribed sets together with the singletons $\{a\}$ for which $a$ is separated from every other point by the prescribed assertions — the compulsory assertions $\mathcal{H}(\mathcal{B})$ (Theorem 6.7). For the even-weight class $E_n^0 = \{x \in \mathbb{F}_2^n : \sum_i x_i = 0\}$, the least number $r_3(E_n^0)$ of auxiliary bits in a width-three representation satisfies $r_3(E_n^0) \ge \lceil n/2 \rceil$ for $n \ge 6$, with $r_3(E_6^0) = 3$ and $r_3(E_7^0) = 4$, whereas for ternary affine equations the minimum equals $n - 3$ for every $n \ge 3$ (§15, Theorem 15.6; §10, Theorem 10.3). Finally, for presheaves on a small category, a new probe adds no distinguishing power beyond a given family of probes if and only if it is a retract of one of them (Theorem 14.5).

## What the trilogy does and does not claim

The mathematical results of the three parts are proved in full. A subset is also checked by a proof assistant or by finite enumeration, and the appendices record what was checked and the limits of the check. The trilogy is explicit about the extent of its claims.

- **The objects are finite.** The three parts study finite implicational theories and their closure systems, finite orders and up-set lattices, finite safety games, and finite categories with their presheaves. Appendix B of Part I states exactly what survives when the alphabet is infinite and what fails.
- **No arithmetic conjecture is proved, and no foundational status is claimed.** Nothing in the trilogy bears on the truth of an arithmetic conjecture; the formal targets discussed in §5 of Part I and §1 of Part II are material for a mathematical comparison of statements. The work is “not a rival to schemes or to toposes, and nothing below is a foundation for either” (Part I, §1).
- **A philosophical sentence is asserted no more strongly than the theorem cited for it permits.** The trilogy keeps a three-tier discipline: a theorem with all hypotheses stated, a conditional statement whose hypothesis is named, or an explicit conjecture. Two mathematical conjectures close Part III (Conjectures 15.1 and 15.7); a philosophical conjecture about further intelligibility is stated in §16 of Part III, used in no proof and in no formal declaration. The philosophical claims are conditional on the theorems cited for them.
- **The computational checks are domain-limited.** The enumerations accompany the papers and are stated with their domains; the text says of its tests that they “do not establish any statement beyond their stated domains”, and it does not present a result as formalised unless the correspondence with the text is complete.
- **No physical claim is drawn.** The hidden-coordinate construction of Part III supplies no measurement of an extra dimension, and no claim is made that a stronger oracle is physically realisable.

## The architecture of the three parts

<p align="center">
  <img src="assets/flow.png" alt="Three columns, one per part. Part I, Language: the question L ⊔ H, the object P → 𝒫(H), the result d♯ and D_r(s). Part II, Agency: R ⊆ P, U ⊆ P, d(R). Part III, Common world: three reports, Φ and C, CΦC = ΦC. Arrows: generates inside a column, prices from I to II, compares from II to III. The column of Part I is highlighted" width="100%">
</p>

The figure reads from left to right. Three columns, one per part. In each column the question produces the object that answers it (the vertical arrow, *generates*). Part II prices the experiments of Part I (*prices*), and Part III compares observers whose vocabularies change (*compares*). The column of this paper is highlighted.

- **Part I — Language.** An old theory $L$ is extended by new predicates $H$; the object is the order $P$ of proper meet-irreducible models and the increasing maps $\lambda\colon P \to \mathcal{P}(H)$; the result is the extremal extensions, the canonical maximal strengthening $d^\sharp$ and generative depth.
- **Part II — Agency.** An investigator queries the residual order $R$; the unknown up-set $U \subseteq P$ is certified by $L_U \cup H_U$; the result is the exact minimax recursion $d(R)$, $5^r$ extensions with a $2r$ certificate against $3r$ queries, and the distinguishing word $a_1 \cdots a_r$.
- **Part III — Common world.** Observers verify every comparison they are able to make and still share no assignment; a challenge is chosen after the assignment is fixed and reconstruction $C$ acts from componentwise ranges; the result is the criterion $C\Phi C = \Phi C$, the compulsory assertions $\mathcal{H}(\mathcal{B})$, and the auxiliary bits $r_3(E_n^0) \ge \lceil n/2 \rceil$ for $n \ge 6$.

## The architecture of this part

Part I is nine sections and four appendices. The sections are taken in order.

**The question (§1).** The introduction separates three questions left open by structural unity — how a new primitive enters a language, what an investigation costs, and how investigations with changing vocabularies are compared — and locates each in one part; §1.4 gives the order of reading. It states what is proved, what is checked, and where the answers stop: “This is not a rival to schemes or to toposes, and nothing below is a foundation for either.”

**From structure to generativity (§2).** A relative ontology for generated objects: presentations and their semantics, the content, work and history of a generated object, and an identity criterion for it.

**A geometry of possible extensions (§3).** The data of a universal construction; the least extension and the absence of a greatest one (Proposition 3.3, Intervals); indispensable models and a section over the old models (Proposition 3.6, Realization); the classification of extremal extensions (Theorem 3.7): maximal conservative extensions by $H$ correspond bijectively to increasing maps $P \to \mathcal{P}(H)$, with models the intersections of the sets $p \cup \lambda(p)$; a formula for every experiment; the obstruction seen from old inputs (Theorem 3.10, Visibility), giving the necessary and sufficient condition $U = U^\sharp$ under which the canonical maximal strengthening $d^\sharp$ leaves the full set of consequences of each old premise unchanged; and the hidden disagreement that remains after the obstruction vanishes (Proposition 3.12, Rigidity).

**Foundations under change of language (§4).** Foundations are compared by transport along translations rather than by coincidence: a skeletal representative (Theorem 4.3), expressive completion (Theorem 4.4): when a formula may translate a letter; the obstruction to a natural choice (Proposition 4.5); a derived calculation and a test of higher coherence; what survives a change of foundation.

**Tools for creating and checking mathematics (§5).** From an answer to an inspectable argument; seven functions of a research system with different failure conditions; the totality of the two certificate forms (Proposition 5.1); what was verified in December 2026, a mathematical comparison with external Lean targets (Proposition 5.2, the continuation comparison; Proposition 5.3, two changes of quantifier) that neither repeats nor relies on their proofs; Schanuel's statement and the choice of independent generators; the tensor example as a change of unit; returning a result to the next investigation.

**Dynamics of mathematical theories (§6).** Composition of extremal steps along a vocabulary (Theorem 6.2); the rule for a union of presentations (Proposition 6.4, free amalgamation); simultaneous realization (Theorem 6.6); detection of distributivity by concept formation (Theorem 6.7); repetition and reconstruction (Theorem 6.9); where ambiguity can be created (Proposition 6.11).

**Agency and generative depth (§7).** Three judgements an investigator owes; a relative depth $D_r(s) = \log_2 \lvert \mathcal{R}_r(s)\rvert$, where $\mathcal{R}_r(s) = \{q(t) : s \xrightarrow{\le r} t\}$ is the set of observations reachable from $s$ in at most $r$ permitted moves (Proposition 7.1, sensitivity to observation); after duplicates have been removed; the expressive deficit $\Delta(c) = j(P) - \lvert\mathcal{F}\rvert$ (Theorem 7.3); the minimum number of new predicates (Theorem 7.5): a minimal solution names precisely those complements of principal ideals in $P$ that no old conjunction defines, at most $\lvert P\rvert$ new predicates suffice, and the supports are unique up to permutation; a cost formula (Proposition 7.6); agency as responsibility for a comparison.

**A research programme for generative mathematics (§8).** Criteria for a new foundation; a language for generation, where the full extension is a lattice (Proposition 8.1), free finite joins on the tests (Theorem 8.2), an extension test (Theorem 8.3) and functoriality on a specified class (Theorem 8.6); a system for proposing changes (Proposition 8.8, relational comparison); a system proposing its own foundations.

**The space of possibilities and the production of unity (§9).** Recovering a common language from tests; two fragments and a common set of tests; complementary vocabularies (Theorem 9.2); relative positions; the best and the worst alignment; when the identification is itself an experiment; the question of a law of formation for unity.

**Appendices.** A: the full fibre for one hidden predicate (Theorem A.1, two families; Theorem A.3, completion of partial intervention data). B: infinite alphabets and the scope of the classification — completely meet-irreducible models $P^\infty$; under condition (B.1), $F = \bigcap_{p \in P^\infty,\ F \subseteq p} p$ for every closed $F$, maximal conservative extensions are classified by increasing maps $P^\infty \to \mathcal{P}(H)$ (Theorem B.1); finite character supplies separation (Proposition B.2); compactness is an exact test (Proposition B.4); Example B.3 is a maximal theory of finite character that is not maximal absolutely. C: a finite census and its checks, over 61 bases. D: terms and abbreviations.

| At&nbsp;a&nbsp;glance | Beyond Grothendieck I |
|---|---|
| Length | 64 pages, nine sections and four appendices |
| Subject | the acquisition of new predicates by a finite implicational theory |
| Central&nbsp;objects | the order $P$ of proper meet-irreducible models, increasing maps $P \to \mathcal{P}(H)$, the envelope $U^\sharp$ |
| Main&nbsp;results | the classification of extremal conservative extensions (Theorem 1.1), the canonical maximal strengthening $d^\sharp$, the minimum number of new predicates (Theorem 7.5), generative depth |
| MSC&nbsp;2020 | 06A15, 03G10 (primary), 18A40, 68V15 (secondary) |
| Record | doi:[10.5281/zenodo.25453319](https://doi.org/10.5281/zenodo.25453319) |

## The figure of the banner

The banner is a design of the release, not a figure of the paper: seven glass cells on the aurora of the programme, each stating one object or theorem of the part and nothing else. Centre: PART I · LANGUAGE, $L \sqcup H$. Around it, clockwise from the top: THEOREM · EXTREMAL, $P \to \mathcal{P}(H)$; CANONICAL · MAXIMAL, $d^\sharp$; CRITERION · INVARIANT, $U_d = U^\sharp$; PREDICATES · MINIMAL, at most $\lvert P\rvert$; GENERATIVE · DEPTH, $D_r(s) = \log_2 \lvert R_r(s)\rvert$; THE OBJECT · MODELS, $P = P(c)$. The left block carries the series, the title, the subtitle, the author, the version and the DOI. The banner carries no claim that the paper does not make.

## Contents of the repository

Every file of the repository. The directories generated by Git, the caches of Python and the seal file itself are not listed.

| Path | Contents |
|---|---|
| [`paper/Beyond-Grothendieck-I.pdf`](paper/Beyond-Grothendieck-I.pdf) | the paper, as deposited at Zenodo, byte for byte; 64 pages, 0.5 MiB |
| `README.md, README.zh-CN.md` | the English and the Chinese README, with the same sections and the same links |
| [`assets/banner.png`](assets/banner.png) | the banner, 7200 × 2700: seven glass cells on the aurora of the programme |
| [`assets/flow.png`](assets/flow.png) | the flow figure of the trilogy, 3200 × 1800, the column of this paper highlighted |
| [`assets/social-preview.png`](assets/social-preview.png) | the social preview, 1280 × 640 |
| [`CITATION.cff`](CITATION.cff) | the citation record of the paper |
| [`LICENSE`](LICENSE) | the licence of the text, CC BY 4.0 |
| [`LICENSE-CODE`](LICENSE-CODE) | the licence of the code of this repository, tools/verify_seal.py, Apache License 2.0 |
| [`NOTICE`](NOTICE) | the licences, the attribution and the use of AI |
| [`SHA256SUMS`](SHA256SUMS) | the SHA-256 of the PDF |
| [`SEAL-v1.0.0.sha256`](SEAL-v1.0.0.sha256) | the seal: the SHA-256 of every file of the repository |
| [`tools/verify_seal.py`](tools/verify_seal.py) | the verifier of the seal, Python 3 |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | the templates for an erratum and for a question (English) |

The LaTeX source is not kept in this repository; this repository distributes the text as the PDF deposited at Zenodo. The other two papers are in [`beyond-grothendieck-II`](https://github.com/AlienMuse/beyond-grothendieck-II) and [`beyond-grothendieck-III`](https://github.com/AlienMuse/beyond-grothendieck-III), each with its own README, banner and figure.

## How to verify

The paper: open [`paper/Beyond-Grothendieck-I.pdf`](paper/Beyond-Grothendieck-I.pdf). It is the file deposited at Zenodo, byte for byte, and its SHA-256 is in [`SHA256SUMS`](SHA256SUMS):

```sh
sha256sum -c SHA256SUMS                                   # Linux and macOS
certutil -hashfile paper/Beyond-Grothendieck-I.pdf SHA256  # Windows
```

The paper proves its statements in full. Appendix C reports a finite census over 61 bases, with the scripts that produce it; §1.4 and §5 state what was and was not verified by an external system, and the text does not present a result as formalised unless the correspondence with the text is complete. The census is domain-limited: its tests do not establish any statement beyond their stated domains.

The release: every file of the repository, with its SHA-256, is listed in [`SEAL-v1.0.0.sha256`](SEAL-v1.0.0.sha256). From the repository root, with Python 3:

```sh
python tools/verify_seal.py
```

It prints `seal check: PASS (15 files)` when the tree is the sealed one; any missing, changed or new file is reported and the exit code is 1. The seal was written when the repository was built and is rechecked before the repositories are exchanged; the PDF has SHA-256 `16c2ad14a0192aeaf5250b2167e24322d5048b1c5c18127bc133ae42212ee816`.

## Citation

```bibtex
@misc{Liu2026BeyondGrothendieckI,
  author    = {Liu, Vincent},
  title     = {Beyond Grothendieck I. The generation of mathematical language: from structure to generativity},
  year      = {2026},
  version   = {1.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25453319},
  url       = {https://doi.org/10.5281/zenodo.25453319}
}
```

The other parts carry their own DOIs: Part II doi:[10.5281/zenodo.25453332](https://doi.org/10.5281/zenodo.25453332) · Part III doi:[10.5281/zenodo.25453334](https://doi.org/10.5281/zenodo.25453334). The machine-readable record is [`CITATION.cff`](CITATION.cff).

## Authorship and the use of AI

WiseMotif.ai is an AI-native company, and the research reported here was carried out throughout with AI assistance, including the GAI-MUA engine for reasoning and the discovery of mathematical structure, for search and for formal verification. The ideas, the framework and the theory originate with the author, who is responsible for the work; it is protected by copyright. This is the statement printed in the Declarations of the paper.

## Licence

The text of the paper is released under the Creative Commons Attribution 4.0 International licence ([`LICENSE`](LICENSE)), as printed on its copyright page and as deposited at Zenodo. The code of this repository, `tools/verify_seal.py`, is released under the Apache License 2.0 ([`LICENSE-CODE`](LICENSE-CODE)). The appendices describe the computational files and what they check.

<p align="center">© 2026 Vincent Liu · <a href="https://wisemotif.ai">WiseMotif.ai</a> · Beyond Grothendieck I of III · Version 1.0.0 · doi:10.5281/zenodo.25453319</p>
