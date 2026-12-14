# Decryption & Key Recovery: Count Willem Lodewijk of Nassau (5 April 1594)

**Archive Shelfmark:** Koninklijk Huisarchief (KHA), The Hague, **A23-311, scan 027**  
**Benchmark ID:** `casimir1618` (previously listed as `Not solved` in [`dbourdeau/cyphersolver`](https://github.com/dbourdeau/cyphersolver))  
**Author & Date:** Count Willem Lodewijk of Nassau-Dillenburg, Leeuwarden, **5 April 1594** (six weeks before the Siege of Groningen, May–July 1594)  
**Language:** 16th-century mixed Dutch / Low-German chancery idiom

---

## Key Structural Finding

Prior automated and manual attacks failed because they treated all 27 non-word signs as plaintext letters. In reality, **7 of the 29 transcribed signs (`S04, S08, S11, S17, S25, S26, S27` — 37 occurrences total) are word-boundary nulls / dividers** (`37/37 = 100.0%` occur strictly between or at the edges of words).

Once the 7 dividers are separated, the remaining 22 signs form a **strict 1-to-1 20-letter substitution alphabet (`u = v`)** plus **2 nomenclator word signs** shared with sheet 028 (`S28` = *Staten*, `S32` = *soldaat* / doubled `S32 S32` = *soldaten*).

---

## Independent Verification (One Command, Zero Dependencies)

Requires Python 3 standard library only:

```bash
python verify.py
```

`verify.py` reads the verbatim transcription (`data/cipher_027_v2.txt`) and sign catalog (`data/signs_027.md`), outputs the complete 29-sign key table and stacked symbol-by-symbol alignment for all 9 runs, and scores the 218 decoded letters against a bundled 1586–1642 Dutch Revolt 4-gram model (DBNL: D.V. Coornhert 1586 + P.C. Hooft 1642):

| Control Test (Zero Free Parameters) | Real Key Score | Control Mean ± SD | `z`-Score | Controls Beaten |
| :--- | ---: | ---: | ---: | ---: |
| **500 order-shuffled ciphertexts** (bundled 4-gram model) | `-11.1229` | `-13.4993 ± 0.2068` | **`+11.49σ`** | **500 / 500 (`p < 0.002`)** |
| **500 random key permutations** (fixed null positions, 4-gram) | `-11.1229` | `-15.3754 ± 0.5975` | **`+7.12σ`** | **500 / 500 (`p < 0.002`)** |
| Full 5-gram DBNL model (unpruned 3M chars) | `-13.4989` | `-15.9370 ± 0.1815` | **`+13.43σ`** | **500 / 500 (`p < 0.002`)** |

---

## Complete Decrypted Text (All 9 Runs)

*(Clear manuscript framing text from `data/cipher_027_v2.txt` in `[brackets]`; **bold** = newly decrypted cipher plaintext.)*

| Run | 1594 Dutch / Low-German | English Translation |
| :---: | :--- | :--- |
| **1** | `[dat ghij bis]` **den lezten iunii u behelpen kont** `[welcken ons]` | `[that you]` **can make do until the last day of June**, `[which for us]` |
| **2** | `[dicwiel mes det]` **vochtigen we[d]ers halven dat velt nit so seer vroe sal konnen gebruiken** `[ock der heeren]` | `[because of]` **the wet weather, [one] will not be able to take the field so very early**, `[and also the Lords]` |
| **3** | `[ock der heeren]` **[Staten] kriegsvolck voor maio nit** `[verdick is]` | `[also the Lords]` **States' army will not** `[be ready]` **before May.** |
| **4** | `[mij dat]` **deser [soldaten] ons bericht** `[als soldt]` | `[...me that]` **one of these [soldiers] reports to us** `[as if...]` |
| **5** | `[ghij ...]` **versterckung van [soldaten]** `[begeeren daervan]` | `[you ... desire]` **reinforcement of [soldiers]** `[concerning which]` |
| **6** | `[welcke wij seer]` **swaerlick solden weten abur te brengen** `[ende hebben]` | `[which we]` **would with great difficulty know how to bring over / raise**, `[and have]` |
| **7** | `[ditmael thelue]` **nit wagen derven** `[sonder]` | `[at this time]` **not dared to risk** `[the same, but rather]` |
| **8** | `[sonder]` **wtgestelt bis gi ons** `[beter antwoording]` | `[instead]` **postponed [it] until you** `[give]` **us** `[a better answer]` |
| **9** | `[geeft]` **woe ende wes weges** `[dat ons andtwoordt]` | `[give]` **how and by what means** `[that our answer...]` |

### Minor Source Transcription Artifacts Exposed by Plaintext
- **Run 2 (`we[a]ers` → `weders`):** `cipher_027_v2.txt` transcribed `S21` (`a`) where the manuscript clearly reads its visually similar partner `S01` (`d`), the exact doubtful pair noted in `data/recheck_027.md`.
- **Run 3 (`vooor` → `voor`):** Tripled `S16` (`o`) for *voor* ("before").

---

## Complete 29-Sign Key Table

- **Plaintext Letters (20 signs, `u = v`):**  
  `S21=a`, `S12=b`, `S18=c`, `S01=d`, `S02=e`, `S19=g`, `S13=h`, `S09=i`, `S15=k`, `S05=l`, `S29=m`, `S03=n`, `S16=o`, `S14=p`, `S22=r`, `S23=s`, `S07=t`, `S10=u/v`, `S20=w`, `S06=z`
- **Nomenclator Word Signs (2 signs):**  
  `S28` = **`Staten`** *(double concentric circle)* · `S32` = **`soldaat`** *(barred circle; doubled `S32 S32` = `soldaten`)*
- **Word-Boundary Nulls / Dividers (7 signs, 37 occurrences):**  
  `S04` (19×), `S11` (7×), `S08` (3×), `S26` (3×), `S17` (2×), `S27` (2×), `S25` (1×)

---

## Repository Contents

- `index.html` — Interactive/static GitHub Pages audit view
- `verify.py` — Standalone zero-dependency verification & Monte Carlo significance script
- `data/cipher_027_v2.txt` — Verbatim symbol transcription of scan 027 (all 9 runs)
- `data/signs_027.md` — Manuscript glyph descriptions for `S01`–`S32`
- `data/recheck_027.md` — Paleographic recheck notes on doubtful glyph pairs
- `data/dutch_1594_ngrams.json` — Compact 1586–1642 Dutch Revolt 3/4-gram counts (DBNL: Coornhert 1586 + Hooft 1642)
