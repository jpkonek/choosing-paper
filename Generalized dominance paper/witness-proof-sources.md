# Paper 2 (witness.tex): proof sources, status, and reconciliation with v3 and Paper 1

Paper 2: "Witnessing rankings for coherent imprecise models on compact spaces", Jason Konek.

- `witness.tex`, `witness.pdf` in this folder (checksums in the covering report; the PDF has 32 pages).
- Source: `/mnt/user-data/outputs/round305/completion/completion.tex` (v3, md5 7876640af6335821fe2f791fc7de3706). Not modified.
- Paper 1: `/mnt/user-data/outputs/round306/paper1/dominance.tex` (revised version, md5 5abb0a8d60beaecf15abc3b70c079ee6). Not modified. Cited in Paper 2 as `\cite{Konek-dominance}`, with Paper 1's numbering as in its `dominance.aux`: Def. 2.1–2.8; Def. 3.1; Lemma 3.2; Def. 3.3 (ignoring, monotonicity, 𝓑_j); Def. 3.4 (sorting); Lemma 3.5 (sorting lemma); Lemma 3.6 (face members); Section 4 (six axioms); Def. 5.1; Lemma 5.2; Def. 5.3; Thm 6.1; Cor. 6.2; Cor. 6.4. Paper 1 no longer states (SG) and (SM); Paper 2 states them in its Def 2.10. **If Paper 1's numbering changes, the explicit numbers in Paper 2's citations must be updated** (they are hard-coded, not cross-file `\ref`s).
- `/mnt/user-data/outputs/paper/desirability.tex` not modified.
- Compile: `pdflatex` ×3. 0 LaTeX warnings, 0 undefined references or citations, 0 overfull/underfull boxes.

All status information below comes from v3's Appendix A ("Status of results and referee checks"). As v3 states there, all working reports and referee reports were written by AI agents; none records a human peer review. W296 (`round296/W296/infinite-structural-theorem.tex`) records statements with `\status{}`/`\src{}` pointers, not proofs; its line numbers are given only as cross-references to an earlier formulation, which can differ in its setting (e.g. W296 states some results for the unrooted law Λ or with extra measure hypotheses).

---

## 1. Results whose proofs are still to be imported

In the PDF each is marked in bold: **[Proof to be imported; source Pn.]**. There are **30 keys (P1–P30)**, attached to **30 results** (29 numbered results and one remark):

- In **21 results the whole proof is still to be imported**: P1, P2, P3, P5, P7, P8, P9, P10, P12, P13, P15, P16, P17, P18, P19, P22, P23, P24, P27, P28, P29.
- In **9 results only part of the proof is**: P4, P6, P11, P14 (two markers, 14(a) and 14(b)), P20, P21, P25, P26, P30.

"Line" means the line number in the named file. A "§" with no file means a section of the file listed first in that row.

| Key | Paper 2 result | What is still missing | Where the proof is (primary first) | Checks (from v3) | W296 statement |
|---|---|---|---|---|---|
| P1 | Prop 2.3 `prop:measure-exists` | whole proof | `round291/A291-report.md` T2.2, line 170 ((Q1),(Q4),(Q5),(FL)); `round295/G295b-report.md` §1.2 Prop. G, line 107 ((Q5_F)) | RA291a, RA291b; RG295b-2 §4 for (Q5_F) | line 129 |
| P2 | Prop 2.5 `prop:vietoris` | whole proof | `round291/A291-report.md` §1.3 T1.2–T1.3, lines 98–122; T1.4, line 123 | two checks | line 138 |
| P3 | Prop 2.7 `prop:coherent-credal` | whole proof | `round288/F288-report.md` §6 Lemma 6.2, line 550; `round291/A291-report.md` §2.1 T2.1, line 157; last sentence: `round295/G295b-report.md` §1.1, condition (A4), line 88 (from (Q1),(Q4), via RK287a G1) | two checks | line 151 |
| P4 | Prop 2.9 `prop:candidate` | Ψ(P) ⊆ 𝒫(supp P) for all P; Ψ is a closed continuous surjection onto 𝒢. (Compactness and Ψ(δ_x)={δ_x} are cited to Paper 1 Lemma 5.2.) | `round292/D292-report.md` §2.1 Prop. N, line 66; Prop. P0, line 77 | RD292a, RD292b | line 240 (`prop:candidate-exist`) |
| P5 | Lemma 3.1 `lem:scale` | whole proof | `round297/RU297-report.md` §3.1 Lemma SC′, line 92; `round297/B297-report.md` §5.3 Lemma SC, line 295, and §5.2 Lemma IB, line 284 | RU297, RS297; RB297a §7, RB297b §2. SC′ is not necessary (RS297 §1.3) but correct | — |
| P6 | Prop 3.5 `prop:map` | continuity, precision pattern, dimension property, (f) | `round297/RU297-report.md` §3.2 (continuity at P₀≠u, line 106), §3.3 (at u, line 127), §3.4 (precision, line 134), §3.5 (dimension, line 145), §3.6 (TV-compact values, line 152); second derivation `round297/RB297b-report.md` §6.4, line 168 | two derivations | line 500 |
| P7 | Thm 3.6 `thm:sat` | whole proof | `round297/RU297-report.md` §3.7 Theorem SAT′, line 167 (approaches to P*≠u: Cor. SAT′-1, line 203); scale functions RU297 §§2–3.1 | RU297, RS297 (two checks) | line 511 |
| P8 | Prop 3.7 `prop:reg` | whole proof | (Reg) for dominated sets: `round295/G295b-report.md` §6 Lemma RG, line 575. Upper semicontinuity at (Reg) sets under the rooted law on the closed cover: `round296/D296-report.md` §4.6, line 239, with `round296/RD296a-report.md` §6.2 Lemma NB-clopen, line 182, used in place of (Q4); re-derived in `round304/RM304-report.md` §8, line 229. Uses Lemma LC (`round295/G295b-report.md` line 586) and no property of the roots | RD296a, RD296b; RG295b-1, RG295b-2 for LC | line 482 (earlier, narrower formulation) |
| P9 | Lemma 4.3 `lem:chainfacts` | whole proof | `round288/W288a-report.md` §2.2 (Ch-i)–(Ch-vi), line 117; `round295/Z295-report.md` §2 Lemma CH, line 183; (iv): `round296/D296-report.md` §1.3, line 70 | RW288a-1, RW288a-2; RZ295a, RZ295b; RD296a, RD296b | — |
| P10 | Prop 4.5 `prop:Rprime` | whole proof | `round295/Z295-report.md` §6.3 Prop. RC, line 428; `round295/G295b-report.md` §2.2 Prop. R′, line 202; `round301/RLD301-report.md` (raw cover, §§1–4) | RZ295a, RZ295b; RG295b-2 | — |
| P11 | Lemma 4.9 `lem:basic` | items (a), (b), (c), (f). (Proofs of (d) and (e) are given.) | (a) `round298/F298-report.md` §2.2 Lemma ZL, line 111. (b) `round296/N296-report.md` §3.2 Lemma Z, line 122; `round290/M290-report.md` C1, line 122; `round296/D296-report.md` §3.1 Lemma RA, line 118. (c) `round301/B301-report.md` §4.4 Lemma LK, line 371. (f) `round295/Z295-report.md` §6.6 Lemma SUPP, line 510 (v3 writes "T297 Lemma SUPP"; T297 only uses it, at line 403); `round295/G295b-report.md` §2.3 Prop. IP, line 238 | (a) RF298a, RF298b; (b) two checks each; (c) RB301b, RB301d; (f) two checks | — |
| P12 | Lemma 4.12 `lem:chainbound` | whole proof | (a) `round288/W288a-report.md` §3.2 Thm MS_K, line 198; on K `round295/G295b-report.md` §4.2 Thm MJ, line 425; fixed roots `round289/RE289b-report.md` §C, line 201; per-realisation form (a): `round304/M304-report.md` §4.4, line 340. (b) `round288/W288a-report.md` §3.3, line 233 ((V1), (P_K), (K2=-fd)); `round295/G295b-report.md` §5.1, line 493 (incl. fd–fd monotonicity) | RW288a-1, RW288a-2; RG295b-1, RG295b-2; fd–fd monotonicity: IA304a F4 | — |
| P13 | Lemma 4.17 `lem:caplemmas` | whole proof | (a) `round297/RT297b-report.md` §1.3 Lemma ISO, line 96. (b) `round297/T297-report.md` §3.1 POS-K, line 384. (c) `round297/RT297b-report.md` §1.4 Lemma NC, line 108, with repairs NC-a, NC-b in `round301/RA301a-report.md` §3.2, line 195 (and §12). (d) `round295/G295c-report.md` §4, line 180, and §10, line 444; `round298/U298-report.md` §6.5, line 234 (level lemma averaged with a declared set). (e) `round297/T297-report.md` §5.1 FDC-K, line 515 (step 2 never uses c_w(T)=0: RFB303a, RFC303); per-realisation form: `round304/M304-report.md` §4.4 | (a) RT297a; (b) RT297a, RT297b; (c) two checks; (d) RG295c-2, RU298a; (e) RT297a, RT297b | line 592 (`lem:capK`, earlier formulation) |
| P14(a) | Lemma 4.24 `lem:package` (proof given) | the cited ingredient for (SG): strict monotonicity of the sorted credit under Λ_D | `round295/G295b-report.md` §5.2, line 514 ((G⁺_fd)_K: C285b K1 with (Ch-v), which holds under the rooted law with lifted roots, step 4); `round296/D296-report.md` §4.1, line 195 (strictness under the rooted design); `round288/W288a-report.md` §6.2 item 3, line 369 | RG295b-2, RS295b; RD296a §5.1 | — |
| P14(b) | Lemma 4.24 `lem:package` | the cited ingredient for (SM)/(JS): coherent anchors survive sorting, and sorting does not lower the sorted credit | `round295/G295b-report.md` §5.3 Lemma SL, line 542, and the paragraph "(SM_fd)_K and (JS_b)_K" after it (around line 562); `round288/W288a-report.md` §6.2 item 5 (Lemma Tr; ĉ^♭(sort_k Y) ≥ ĉ^♭(Y)), line 369 | RG295b-2; RS295b | — |
| — | (Lemma 4.24, (FA)) | realisation on faces (DD1): see P26 | — | — | — |
| P15 | Lemma 4.26 `lem:FSX` | whole proof | `round296/RE296b-report.md` §7 Lemma FSX, line 151 (k ∈ U(M) not needed: RX296 §3.2); `round295/G295c-report.md` §3 Lemma CAP′, line 169, via `round295/G295a-report.md` §3.2 Lemma UA, line 129; `round299/E299-report.md` §3.3 Lemma ZC-S, line 156 | RE296b, RX296; two checks; RE299a | line 1052 (`lem:ZCS`) |
| P16 | Thm 4.27 `thm:gs` | whole proof | `round296/N296-report.md` §2 Theorem GS, line 98 (any κ(M) ≥ 0; ingredients §3, incl. Lemma FIT §3.4, line 147); (N2) from (L) and the dimension property: N296 §3.4, `round297/RV297a-report.md` §3, `round297/RU297-report.md` §3.5 | RN296a, RN296b; with b^ρ: RFB303b §3.3, RFB303c §4.1 | line 617 |
| P17 | Thm 4.28 `thm:ntf` | whole proof | `round298/F298-report.md` §5.3 Theorem NT-F, line 301 (with Lemmas POS-fd, line 284, and STR-fd, line 295); rooted form §5.4, line 318 | RF298a, RF298b | line 803 |
| P18 | Thm 5.4 `thm:finite` | whole proof | `paper/desirability.tex`: `prop:radial` line 214, `def:witness` line 365, `thm:realisation` line 397; reduction of the axioms: `round294/F294-report.md` §3.5, line 297; `round288/F288-report.md` §3.1, line 222 | RF294a, RF294b | lines 374, 414 (`prop:finite-axioms`, `thm:finite-witness`) |
| P19 | Lemma 5.9 `lem:PJ` | whole proof | `round301/B301-report.md` §4.5 Lemma PJ-K, line 395 (measurable choice in step 2 repaired per IA304a F10) | RB301b, RB301c | — |
| P20 | Lemma 5.10 `lem:Z0` | first sentence. (The deduction of the second sentence is given.) | `round301/B301-report.md` §4.1 Lemma L-Z0, line 248; TB on non-perfect K: §4.6, line 464 | RB301a, RB301d | — |
| P21 | Lemma 5.11 `lem:freeassign` (proof given) | the cited inequality for finite anchors (the "fd shadow lemma"): raw increment ≤ 0 a.s. when FS(M)=∅ | `round295/G295a-report.md` §4 Lemma SH, line 192; on K via Lemma LF: `round295/G295b-report.md` §3.3, line 315; rooted: `round296/D296-report.md` §4.2, line 207 | two checks each | — |
| P22 | Lemma 5.12 `lem:1G` | whole proof | `round295/S295-report.md` §3.1 Lemma 1G, line 132 | RS295a, RS295b | — |
| P23 | Lemma 5.16 `lem:LD` (new statement; see §4 below) | whole proof | `round301/RA301c-report.md` §1 Lemma LD⁺, lines 51–94 (statement line 65, proof §1.3 line 67); second check `round301/RLD301-report.md` (verdict CONFIRMED; §§2–4) | RA301c, RLD301 | — |
| P24 | Lemma 5.23 `lem:levelcount` | whole proof | `round295/G295c-report.md` §4 Theorem LL, steps 1–4, line 182; `round297/T297-report.md` §5.3 Lemma LL_G, line 554; `round288/W288a-report.md` §3.2 (e1), (e2), line 198; frame check with credit-atom witnesses: `round303/RFB303b-report.md` §1.3, line 96, and RFB303c §1.2; the frame and the admissibility of its sort: `round304/IA304a-report.md` F9, lines 165 and 330; IA304b item 6a; M304 §4.2 | RG295c-1, RG295c-2; RT297a §4, RT297b §§4–5 | — |
| P25 | Remark 5.28 `rem:strict`, case (II) | whole case (II) | `round301/C301-report.md` §2.2, line 87 | **one check only (RC301b)**. The remark is not used anywhere | — |
| P26 | Lemma 6.2 `lem:DDhyp` (proof given) | (DD1), face realisation | `round295/G295b-report.md` §7 Theorem R_K(a), line 610 (onto: S284 Prop. 3.3(c)); route audit: `round301/C301-report.md` §3.3, line 270 | RG295b-2, RS295b; C301 §3.3 with RC301a, RC301b. R_K(b) is not used | — |
| P27 | Thm 6.5 `thm:EQK` | whole proof | `round295/G295b-report.md` §8 Theorem EQ-K, line 636 (proof §8.3, line 729); under the rooted law via Lemma TT-rel, line 801, and Theorem E289-rel, line 812 (§8.5); background `round288/W288a-report.md` §10, line 500; `round289/E289-report.md` §§2–5, lines 76–208 | RG295b-1, RG295b-2 ((TQ) not needed: RG295b-1 addendum, RG295b-2 2a); RE289a, RE289b | — |
| P28 | Lemma 6.6 `lem:GL6` | whole proof | `round299/E299-report.md` §3.1 Lemma GL6, line 81 | RE299a, RE299c | line 1057 (W296 adds (Q1),(Q4) explicitly; implied by admissibility here) |
| P29 | Thm 6.8 `thm:CEsharp` | whole proof | `round300/Z300-report.md` §4 Theorem CE♯, line 349 ("if" direction), using §3 lemmas (PR line 201, NM line 258, F line 320); K-specific steps `round300/RZ300b-report.md` §1, line 28; `round301/RCE301-report.md` §§1–3 | two full checks (RZ300b, RCE301) | line 1244 |
| P30 | Lemma 7.3 `lem:borel` | items (a), (b) other than N_sep, (c), (f), and independence of versions. (Proofs of (d), (e) are given.) | (a)–(c), (f): `round295/Z295-report.md` §5.1 Theorem M1, line 260; §6.7 Theorem M2, line 516; Lemma CH, line 183; Lemma GL, line 212; Lemma LM, line 493; Lemma FD, line 365; cover datum: `round295/G295b-report.md` Prop. R′, line 202. (b) N_sep, (d), (e): `round304/M304-report.md` Lemmas M1 (line 145), M3 (line 179), M4 (line 194); versions: M304 Lemma V0, line 243 | RZ295a, RZ295b; RG295b-2; RM304 | — |

Results that v3 marks PROVED with the proof given in v3 keep their proofs in Paper 2. Their v3 sources are not repeated here; see v3's Appendix A.

---

## 2. Map from v3 to Paper 2

| v3 (label) | Paper 2 |
|---|---|
| Changes record; abstract; table of contents | removed |
| `def:setting` | Paper 1 Def. 2.1, plus Def 2.3 (d_K, Iso(K), **1**) |
| `def:measure` | Def 2.1 (Q4, Q5, FL, Q5_F) and Def 2.2 `def:admmeasure` (admissible reference measure; the conditions Paper 1 Cor. 6.4 refers to); (Q1) is Paper 1 Def. 2.2; "(FL) implies (FR)" is the paragraph after Def 2.2 |
| `prop:measure-exists` | Prop 2.3 [P1] |
| `def:credal` | Paper 1 Def. 2.3, plus Def 2.4 (supp P for general P, FSP, P̄_N, charges, precise, finitely carried, FS, FS₁, A, U, Ũ) |
| `prop:vietoris` | Prop 2.5 [P2] |
| `def:models` | Paper 1 Defs. 2.4, 2.6, plus Def 2.6 (change set, D_P, D_x, target, numeric responses, resolution) |
| `prop:coherent-credal` | Prop 2.7 [P3] |
| `def:guidance` | Paper 1 Def. 2.7 (status, ⊴_w); the resolution moves to Def 2.6 |
| `def:rankings` | Paper 1 Def. 2.8 |
| `def:fd` | Paper 1 Def. 3.1 |
| `def:sort` | Paper 1 Defs. 3.3 (ignoring, monotonicity) and 3.4 (sorting) |
| `lem:sort` | Paper 1 Lemmas 3.2, 3.5 (proved there) |
| `thm:A` (Theorem A) | removed; it is Paper 1 Thm 6.1 with Cor. 6.2 |
| `thm:B` = `thm:main` (Theorem B) | **Theorem 1.1** `thm:B` |
| `cor:all` | **Corollary 1.2** `cor:all` (second half of Paper 1 Cor. 6.4) |
| `rem:limits` | Remark 1.3 |
| §1.6 "How the witness works" | §1.3 (references to Theorem A and the selection section replaced by Paper 1 Thm 6.1 and Cor. 6.2) |
| `def:package` (eight axioms) | Paper 1 §4 (six axioms); (SG), (SM) in Paper 2 Def 2.10 `def:SGSM`; "the eight conditions" in Def 2.11; strong form of (BP) in Def 2.12 |
| `def:candidate` | Paper 1 Def. 5.1, plus Def 2.8 ((Ψ3), (Ψ4)) |
| `prop:candidate` | Prop 2.9 (part from Paper 1 Lemma 5.2; rest [P4]) |
| `lem:face-members` | Paper 1 Lemma 3.6 (and Lemma 2.5 for coherence) |
| `def:admissible` | Paper 1 Def. 5.3 (relative to Ψ) + Def 2.11 (admissible for T) |
| `def:scored` | Def 2.12 |
| §3.1 properties; `lem:scale`; `def:map`; `def:LUD`; `lem:LUD`; `prop:map`; `thm:sat`; `prop:reg` | §3.1; Lemma 3.1 [P5]; Def 3.2; Def 3.3; Lemma 3.4; Prop 3.5 [P6]; Thm 3.6 [P7]; Prop 3.7 [P8] |
| `rem:usc` | removed; its content is in Prop 3.7's statement ("under the rooted law on the closed cover") and its sources are listed under P8 |
| `def:cantor`, `def:chains`, `lem:chainfacts` | Def 4.1, Def 4.2, Lemma 4.3 [P9] |
| `def:cover`, `prop:Rprime`, `def:experiment` | Def 4.4, Prop 4.5 [P10], Def 4.6 |
| `def:credit`, `def:fdcredit`, `lem:basic` | Def 4.7, Def 4.8 ("Sorted credits"), Lemma 4.9 [P11] |
| `def:anchors`, `lem:compat`, `lem:chainbound` | Def 4.10, Lemma 4.11, Lemma 4.12 [P12] |
| `def:LM`, `def:slack`, `thm:R` | Def 4.13, Def 4.14, Thm 4.15 |
| `def:capacity`, `lem:caplemmas`, `def:greedy`, `lem:greedy` | Def 4.16, Lemma 4.17 [P13], Def 4.18, Lemma 4.19 |
| `rule:alloc` | Rule 4.20 |
| `lem:familyscore`, `lem:protection`, `lem:closed`, `lem:package` | Lemmas 4.21, 4.22, 4.23, 4.24 [P14] |
| `def:ZC`, `lem:FSX` | Def 4.25, Lemma 4.26 [P15] |
| `thm:gs`, `thm:ntf` | Thm 4.27 [P16], Thm 4.28 [P17] |
| `def:clauses`, `thm:witness` | Def 5.1, **Thm 5.2** |
| `prop:split` | Prop 5.3 |
| `thm:finite`, `prop:finite-admissible`, n=1 paragraph | Thm 5.4 [P18], Prop 5.5, paragraph after it |
| `thm:zero`, `lem:Ainf`, `cor:countable` | Thm 5.6, Lemma 5.7, Cor 5.8 |
| `lem:PJ`, `lem:Z0`, `lem:freeassign`, `lem:1G`, `thm:caseI` | Lemma 5.9 [P19], Lemma 5.10 [P20], Lemma 5.11 [P21], Lemma 5.12 [P22], Thm 5.13 |
| `lem:meetD`, `lem:EV`, (inline claim in `lem:EXk`), `lem:EXk`, `lem:CARk`, `lem:SMk`, `thm:caseII` | Lemma 5.14, Lemma 5.15, **Lemma 5.16 `lem:LD` (new statement)** [P23], Lemma 5.17, Lemma 5.18, Lemma 5.19, Thm 5.20 |
| `lem:mass`, `lem:FCrho`, `lem:levelcount`, `lem:LLplus`, `cor:JB`, `lem:CARrho`, `thm:RI` | Lemma 5.21, Lemma 5.22, Lemma 5.23 [P24], Lemma 5.24, Cor 5.25, Lemma 5.26, Thm 5.27 |
| `rem:strict` | Remark 5.28 [P25 for case (II)] |
| `tab:cases` | Table 1 (clause 8 column: Prop 6.10 and Paper 1 Thm 6.1, Cor. 6.2) |
| `lem:DD`, `lem:DDhyp`, `lem:C6R` | Lemma 6.1, Lemma 6.2 [P26], Lemma 6.3 |
| `prop:ND` | **Prop 6.4** |
| `thm:EQK`, `lem:GL6`, `thm:CE`, `thm:CEsharp`, `prop:tie` | Thm 6.5 [P27], Lemma 6.6 [P28], Thm 6.7, Thm 6.8 [P29], Prop 6.9 |
| — (v3 `rem:aux` (ii) as an argument) | **Prop 6.10 `prop:clause8` (new numbered statement): clause 8 for L^M, proved directly from Prop 6.4** |
| — | **Remark 6.11 `rem:clause8` (new): clause 8 also follows from Paper 1 Thm 6.1(b) and Cor. 6.2** |
| `rem:aux` | Remark 6.12 (items (i)–(iv); the "Correction" item (v), which referred to version 2, is removed; the content of `rem:order` that concerns the witnesses is its first sentence) |
| §6 `lem:face`, `lem:coverage`, `lem:kkm`, `thm:S`, `cor:family`, `rem:order` | **removed**; replaced by citations to Paper 1 (Lemmas 7.1, 7.2, Thm 7.3, which now contains the KKM step, Thm 6.1, Cor. 6.2) |
| proofs of `thm:A`, `thm:witness`, `thm:B`, `cor:all`; closing "In words" paragraph | §8: proofs of Thm 5.2, Thm 1.1, Cor 1.2; the proof of Theorem A and the closing summary paragraph are removed |
| §9 measurability: `def:Omega`, `lem:N`, `lem:borel`, `prop:B`, `lem:betameas`, `lem:S`, `lem:SAI`, `rem:formb`, countable reductions, `thm:C9` | §7: Def 7.1, Lemma 7.2, Lemma 7.3 [P30], Prop 7.4, Lemma 7.5, Lemma 7.6, Lemma 7.7, Remark 7.8, §7.5, Thm 7.9 |
| Appendix A (status table) | removed from the paper; its status information is in §1 of this file |

---

## 3. Notation reconciliations (v3 → Paper 1 conventions)

1. **Guidance-below.** v3's `Y \gle_w X` / `X \gge_w Y` became Paper 1's `Y ⊴_w X` (`\gb`). The 7 occurrences of `\gge` were rewritten with the operands swapped. Example: in Lemma 4.24, "(G): if X ≥^G_w Y then X̲^w ≥^G_w Y̲^w" became "if Y ⊴_w X then Y̲^w ⊴_w X̲^w".
2. **Statuses.** v3 coded statuses as 1, 0, −1, × with σ_w = sgn f(w)·r_X(f). Paper 2 uses Paper 1's words (correct, silent, wrong, confused) and states that statuses are never identified with numbers. The places where numeric statuses occurred:
   - "status 1 a.e." (in `thm:CE`, and `lem:face-members`) became "correct";
   - the n = 1 score φ is stated on the words (correct 1, silent 0, wrong −1, confused −2).
3. **Responses as numbers.** The construction adds responses (lifted windows, raw increments, slice values). Def 2.5 therefore says explicitly that in Sections 3–7 the responses +, 0, − are identified with 1, 0, −1. This is consistent with Paper 1's order − < 0 < +, and −× := ×. The resolution X̲^w uses the response −sgn f(w), the response that is wrong at w.
4. **Axiom labels.** (G⁺_fd) → (SG); (SM_fd) → (SM); (JS_b) → (JS); (BP_ff) → (BP); FG_j → 𝓑_j.
   - **(SG):** v3 requires the set {f ∈ C(X,Y) : (σ_w(X,f), σ_w(Y,f)) ≠ (−1, ×)} to be non-null, where C(X,Y) = {r_X ≠ r_Y} is the change set. Paper 1 instead requires the set of f with σ_w(X,f) ≠ σ_w(Y,f) and the pair ≠ (wrong, confused) to be non-null. The two agree a.e.: for f(w) ≠ 0 (a.e. by (FR)), r ↦ σ_w is injective, so r_X(f) ≠ r_Y(f) iff σ_w(X,f) ≠ σ_w(Y,f).
   - (SG) and (SM) are now stated in Paper 2 Def 2.10 (Paper 1 dropped its Remark 4.1), with the wording of Paper 1's former Remark 4.1. Paper 1's (JS), (BP) and (FA), and Paper 2's (SM), are word-for-word v3's, with "fd" read as "looks only at finitely many worlds", "x-blind" as "ignores x", and "finitely grounded" as "grounded".
5. **Admissibility conditions.**
   - (Prot_fd) → (Prot);
   - (CLC[𝓜]) → (Cl): identical, since A_w(X) is closed for every model X;
   - (Tie^U[𝓜∖𝓒]) → (T): identical, since Paper 1's "incoherent" means "outside 𝓒".
   - v3's general (CLC[𝒳]) and (Tie^U[𝒳]) for arbitrary classes 𝒳 appeared only in `cor:family` and `thm:S`, which were removed, so no class-indexed versions are needed.
6. **"Admissible relative to Ψ" has a different scope.**
   - v3: the six principles **plus** (Prot), (CLC[𝓜]), (Tie^U[𝓜∖𝓒]).
   - Paper 1 (Def. 5.3): (Prot), (Cl), (T) **only**; the six axioms are separate hypotheses of Thm 6.1 and Cor. 6.2 and part of the class 𝔄_μ.
   - Paper 2 uses Paper 1's meaning throughout. Where v3 said "admissible relative to Ψ", Paper 2 says "satisfies the six axioms and is admissible relative to Ψ" (Thm 1.1(a)+(b), Thm 5.2, Rem 6.11, Cor 1.2). So v3's class 𝔄⁰_K equals Paper 1's class 𝔄_μ.
7. **"Admissible for T".** v3 Def `def:admissible`: package + some u and candidate map for M at u with L admissible relative to Ψ (v3 sense) + T undominated. Paper 2 Def 2.11 is the same content written with Paper 1's terms: (i) the eight conditions; (ii) a candidate map for M at u with L admissible relative to Ψ in Paper 1's sense; (iii) T undominated. The six axioms are contained in (i), so nothing is lost. v3's class 𝔄_K is Paper 2's 𝔄⁺_μ.
8. **Theorem 1.1 vs v3 Theorem B.**
   - "a candidate map Ψ for M at u" is written "a candidate map Ψ with Ψ(u) = M", i.e. (Ψ1), (Ψ2), (Ψ3).
   - (a) "the package" is spelled out as the eight conditions.
   - (b) gives Paper 1's admissibility relative to Ψ, plus undominatedness, plus "so L_T is admissible for T".
   - v3's parenthetical in the theorem (models identified modulo null sets; (SG), (SM) only on finitely determined models) moved to the sentence after the theorem and to Remark 1.3(ii), (iii). No hypothesis changed.
9. **Candidate family.** v3's 𝒢_Ψ → 𝒢 (Paper 1), with 𝒢⋆ for Ψ⋆'s family. v3's Ψ⋆_M and 𝒢⋆_M → Ψ⋆ and 𝒢⋆ (the subscript M is dropped; §3.1 says the map depends on the fixed M). v3's D(𝒢_Ψ) ("member of D(𝒢)") → "candidate model D_N, N ∈ 𝒢" (Paper 1's term).
10. **Finitely determined models.**
    - "fd" → "looks only at finitely many worlds" (Paper 1);
    - "F-based" → "based on F"; "carrier F" → "the finite set F on which it is based";
    - "S-regular" → "regular on S"; "finitely grounded" → "grounded"; "x-blind" → "ignores x"; "x-monotone" → "monotone in x";
    - "fd anchor" → **"finite anchor"** (a new term defined in Def 4.10: an unconfused model that looks only at finitely many worlds with Y ⊴_w X̲^w);
    - "fd credits" → "sorted credits" (Def 4.8 title);
    - "fd shadow lemma" → "the inequality for finite anchors in the proof of Lemma 5.11".
11. **Support.** Paper 1 defines supp p only for finitely supported p. Paper 2 Def 2.3 defines supp P for every P (the smallest closed set of full measure) and notes that the two agree. This is used in Prop 2.8 and Prop 3.5(d).
12. **Lower previsions.** Paper 1: P̲_N(f) = min over N for f ∈ C(K). Paper 2 extends this to bounded Borel h as an inf, and adds P̄_N. These agree on C(K).
13. **Clashes renamed.**
    - The magnitude space 𝔄 in Ω (v3 Def `def:Omega`) became Ω_mag, to avoid Paper 1's class 𝔄_μ.
    - The anchor sets 𝔄_w(X) in `thm:EQK`, `thm:CE` and `prop:tie` became 𝔖_w(X).
    - The band B(P), B^c(P) and B := supp b in case (II) are kept as in v3; Paper 2 never uses Paper 1's B(X) = ∩A_w(X).
14. **Item names removed.** These lemma items lost their parenthetical names: `lem:basic` (a)–(f), `lem:chainbound` (a), (b), `lem:caplemmas` (a)–(e). The phrase "mixed chain bound" is kept as a defined term for Lemma 4.12(a), because later text uses it.
15. **Finite paper's labels.** v3 cited "[Konek-finite, Definition def:witness]" in a typewriter font. Paper 2 writes "the witnessing ranking L_F of [Konek-finite]". Thm 5.4 keeps the finite paper's own name (G⁺) for its strict Guidance condition, and flags it as that paper's notation. The reduction paragraph says that on finite K, (SG) is (G⁺) there.

---

## 4. Presentation changes that touch statements or proofs (for audit)

- **Clause 8.** v3 proved clause 8 in each case through `cor:family` (that is, Theorem A).
  - Paper 2's case theorems (Thms 5.6, 5.13, 5.20, 5.27, Cor 5.8) still assert "clauses 1–8". Their clause-8 line is now "Proposition 6.10".
  - Prop 6.10 is the argument v3 gave in `rem:aux`(ii), written as a proof: from the joint bound (both halves), Σ V⁺ ≥ 1 ⇒ Σ E = 1 ⇒ coherent by the case analysis of Prop 6.9 (which uses only Σ E = 1); so incoherent ⇒ Σ V⁺ < 1 ⇒ Prop 6.4(b); ties by Prop 6.4(c).
  - Remark 6.11 notes the second proof from Paper 1 Cor. 6.2 (first part of clause 8) and Thm 6.1(b) (second part).
  - No circularity. Prop 6.10 uses clause 2 of the case theorems and Prop 6.9, exactly as Prop 6.9 already did in v3.
- **Lemma 5.16 `lem:LD` is new as a numbered statement.** v3 asserted it inline in the proof of `lem:EXk` ("every cover point over cl D is a limit of points of ℓ_θ(D) (this holds for a.e. θ; Appendix)"). It was given its own statement so that a visible import marker could be attached. Its wording follows v3's sentence, and v3's sources (RA301c §1 LD⁺, RLD301) prove the stronger form with an arbitrary countable D′.
- **Lemma 4.24, (SG).** v3 wrote "strict monotonicity of the sorted credit between eligible fd pairs on one carrier". Paper 2 reads "eligible" as "pairs of models based on one finite set that satisfy the hypotheses of (SG)". That is what G295b §5.2 proves; still, please confirm this reading.
- **Prop 3.7.** v3 `rem:usc` said the upper semicontinuity holds "under the rooted law on the closed cover". That phrase was added to the statement, and `rem:usc` was dropped.
- **Def 4.4.** v3 cited "Lemma DL: RRT303 §3.1, RDL303 §2" for density of the lifted roots. Paper 2 points to Prop 4.5(c) (the density holds by construction, K̃_θ = cl ℓ_θ(D_ρ)), which is the same fact.
- **Dropped from v3, not needed for Theorem 1.1 / Theorem 5.2:**
  - the sentence in v3 `def:package`'s gloss "Under (Q1) and (FR), distinct members of FG_j are never Guidance-comparable at j, so (BP_ff) never conflicts with (G⁺_fd)". Its proof is `round288/F288-report.md` §3.2 Prop. 3.1, line 245. It might belong in Paper 1;
  - "fixed by sort_x" in v3 `lem:sort`: not in Paper 1 Lemma 3.5 and not used by Paper 2;
  - the closing "In words" summary paragraph;
  - the proof of Theorem A;
  - the changes record.
- **Plain-English sentences added** after Defs 2.1, 2.4, 2.6, 2.8, 2.10, 2.11, 2.12, 3.2, 4.4, 4.7, 4.10, 4.13, 4.16, 4.25. They explain definitions only and assert nothing new. Two of them restate facts proved elsewhere: Def 4.4's "each fixed world receives two codes with probability 0" is Prop 4.5(a), and Def 2.12's "the strong form of (BP) implies (BP)" is immediate.
- **Scores.** Def 2.12 is followed by: "Scores are part of the construction only. The axioms of [Paper 1], and (SG) and (SM), do not imply that a ranking is given by scores, and the results of [Paper 1] use no score."
- The table of where each clause is proved (Table 1) is kept. Its "not claimed" entries became "—", with a caption line.

---

## 5. Points to watch

- P25 (strict joint bound, case (II)) has only one check, but the remark is not used.
- Several sources listed under P8, P10, P11 and P14 are flagged "unrefereed" in their own reports (e.g. G295b Lemmas RG, LC, SL, Props R′, IP). v3 records their later checks; those check counts are carried over in the table above.
- Paper 2 cites Paper 1 by hard-coded numbers (see the header).

---

## 6. Update for the revised Paper 1 (30 November 2026)

`witness-draft1.tex` is the version before this update. Every change in `witness.tex` is set in red (`\chg{}`); no mathematics changed.

**Citation changes in witness.tex** (old Paper 1 number → new):
- Def. 3.3 (sorting, in the framework recap): now split into Def. 3.3 (ignoring a world, monotonicity, 𝓑_j) and Def. 3.4 (sorting of representatives and models). Def 4.8 (sorted credits) "sorts [Def. 3.3]" → [Def. 3.4].
- Lemma 3.5 (face members) → Lemma 3.6, at four places: §3.1 bullet "[Lemmas 2.5, 3.5]" → "[Lemmas 2.5, 3.6]"; Lemma 4.24 (FA) step; the n = 1 paragraph after Prop 5.5; Thm 6.7 (one-witness branch).
- Remark 4.1 ((SG), (SM)) → Paper 2's own Def 2.10 `def:SGSM`, in the framework recap. Thm 1.1(a), Def 2.11(i) and the sentence after Thm 1.1 now also point to Def 2.10.
- Thm 6.1 (old content: incoherent models dominated / ties / U_L ⊆ 𝓒):
  - after Thm 1.1 → Cor. 6.2;
  - in Cor 1.2 → Cor. 6.2;
  - in the proof of Cor 1.2, "Thm 6.1(c)" → Cor. 6.2 (U_L ⊆ 𝓒 since L satisfies (T));
  - in §1.3 (last paragraph) → Thm 6.1 and Cor. 6.2;
  - in the paragraph after Def 5.1 (twice) → Thm 6.1 and Cor. 6.2, and "the results of [Paper 1]";
  - in Remark 6.11, "parts (a) and (b) of Thm 6.1" → second sentence of Cor. 6.2 (first part of clause 8) and Thm 6.1(b) (second part);
  - in Remark 6.12 → Thm 6.1 and Cor. 6.2;
  - in Table 1 (five entries "[6.1]") → "[6.1, 6.2]", and in its caption → "Theorem 6.1, Corollary 6.2".
- Cor. 6.2 (old: class identity) → Cor. 6.4 ("The following corollary is the second half of …").
- New citations: [Def. 2.1] for the sign reversal τ_k (framework recap, and the "(FL) implies (FR)" paragraph); [Lemma 3.5(b)] for "(SM) implies (JS)" after Def 2.10; [Cor. 6.2] in the recap.
- Unchanged and checked against the .aux: Def. 2.1, 2.2, 2.3, 2.4, 2.6, 2.7, 2.8, 3.1, Lemma 3.2, Section 4, Def. 5.1, Lemma 5.2, Def. 5.3, Section 6.

**Other changes in witness.tex:**
- Introduction: the summary of Paper 1 now says that, under the six axioms, (Prot) and (Cl), dominance of every incoherent model is equivalent to (T), so a ranking satisfying all of them has U_L ⊆ 𝓒; and Paper 2's contribution is phrased as meeting all these hypotheses, (T) included, for every coherent target.
- Wording that summarised "the theorem of [Paper 1]" now reads "the results of [Paper 1]" (Remark 1.3(iii), the gloss after Def 2.12, the paragraph after Def 5.1); §1.3's equality paragraph now names (T) as the further fact Paper 1 needs; the sentence after Cor 1.2 says that Paper 1 Cor. 6.2 needs the six axioms, (Prot), (Cl) and (T).
- Paper 1's class 𝔄 → 𝔄_μ; Paper 2's 𝔄₊ → 𝔄⁺_μ (Cor 1.2, its proof, Def 2.11 gloss, recap).
- Paper 1 now calls the D_N, N ∈ 𝒢, "candidates": every "candidate model(s)" in Paper 2 → "candidate(s)" (16 places).
- New Def 2.2 `def:admmeasure` "Admissible reference measure" ((Q1), (Q4), (Q5), (FL), (Q5_F)), split out of Def 2.1, with a sentence saying that these are the conditions imposed in this paper and that Paper 1 Cor. 6.4 refers to them.
- New Def 2.10 `def:SGSM` "Strict Guidance; sorting monotonicity": states (SG) and (SM) formally, in the wording of Paper 1's former Remark 4.1, with one plain-English sentence each and "(SM) implies (JS)".
- Notation checks for Paper 1's new symbols:
  - **τ_k (sign reversal).** Paper 2's "reflection ρ_k" → "sign reversal τ_k". To avoid τ with subscripts or superscripts, the threshold τ_0 in Lemma 3.1 → τ̄, and the finite-face slice statuses τ^±(A) (before Lemma 4.17; used in Lemmas 4.17(e), 5.22, 7.3(c)) → χ^±(A). The distance τ(P) = d(P, u) in Defs 3.2–3.3, Lemma 3.4 and Prop 3.5 (and the real variable τ in Lemma 3.1) is kept: it always carries an argument, not a world subscript. Flag this if a rename is wanted too.
  - **ρ̂ = sort_x ρ.** Paper 2 never writes ρ̂. Its hats denote lifts to the Cantor space; a sentence in Def 4.4 now says so.
  - **O (positive orthant).** Paper 1's O is local to the proof of its Lemma 7.1, and Paper 2 never refers to it. Paper 2 uses O for open sets of worlds (Def 3.2's O_p(θ); Lemmas 5.14, 5.18, 5.26). No change.
- Preamble: `xcolor` and `\chg`; the `axiom` environment from Paper 1, for Def 2.10.

**Paper 2's own numbering changed in Section 2** (Prop 2.2→2.3, Def 2.3→2.4, Prop 2.4→2.5, Def 2.5→2.6, Prop 2.6→2.7, Def 2.7→2.8, Prop 2.8→2.9, Def 2.9→2.11, Def 2.10→2.12; new Defs 2.2, 2.10). Sections 3–8 are unchanged. The tables above have been updated.
