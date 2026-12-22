# Working on the Smith–Hall transcription

This repository holds the digital edition of William Smith and Theophilus D. Hall’s *A Copious and Critical English–Latin Dictionary*. Use [the ordered records](edition/book.jsonl) for data work and [the HTML reader](edition/Smith-Hall-1871.html) to examine typography. Start with [the file and field guide](edition/README.md) before editing. The original research workspace contains the scans, OCR files, intermediate extractions, page receipts and full build scripts. This repository distributes the text, its emendation register and instructions for validating a copy.

## Source editions and their roles

### Smith and Hall in print

The date **1871** comes from the Harper & Brothers [copyright page](https://archive.org/details/copiouscriticale00smit/page/n9/mode/1up). The [title page](https://archive.org/details/copiouscriticale00smit/page/n8/mode/1up) of the principal UCLA copy names American Book Company and gives no year. Cite it as an undated American impression of the 1871 work. A catalog date by itself cannot identify the setting of a damaged character.

| Copy or digital presentation | Use in this edition |
| --- | --- |
| [UCLA Law Library, American Book Company](https://archive.org/details/copiouscriticale00smit) · [Repository PDF](sources/copiouscriticale00smit.pdf) · [Archive PDF](https://archive.org/download/copiouscriticale00smit/copiouscriticale00smit.pdf) · [DjVu word boxes](https://archive.org/download/copiouscriticale00smit/copiouscriticale00smit_djvu.xml) | Base copy for text, entry boundaries, order, preliminary matter and the American index. All `pdf_page` values point here. |
| [London, John Murray, 1870, La Trobe University](https://doi.org/10.26181/22299304) · [library record](https://opal.latrobe.edu.au/articles/book/A_copious_and_critical_English-Latin_dictionary_by_William_Smith_and_Theophilus_D_Hall/22299304) · [PDF](https://ndownloader.figshare.com/files/39664057) | British comparison for the main dictionary and faint letters, punctuation and quantity marks. The title leaf is a replacement. The book ends after the dictionary and printer’s colophon. PDF pages [950](https://ndownloader.figshare.com/files/39664057#page=950) and [951](https://ndownloader.figshare.com/files/39664057#page=951) show two views of p. 930. |
| [University of Virginia, Harper & Brothers, New York, 1894](https://archive.org/details/ACopiousAndCriticalEnglishLatinDictionary) · [title](https://archive.org/details/ACopiousAndCriticalEnglishLatinDictionary/page/n7/mode/1up) | Confirmed the order of all 1,010 numbered pages and supplied alternative impressions of damaged type. |
| [UC San Diego, Scripps copy, American Book Company](https://archive.org/details/B-001-002-126) · [Bedrosian presentation](https://archive.org/details/smith-hall-1871-copious-english-latin-dictionary) | Two digital presentations of one physical copy. Count them once when weighing independent evidence. The first skips index p. 719. The [second preserves it](https://archive.org/details/smith-hall-1871-copious-english-latin-dictionary/page/n989/mode/1up). |
| [Mills College, American Book Company](https://archive.org/details/copiouscriticale0000will) · [title image](https://archive.org/download/copiouscriticale0000will/page/leaf5.jpg) | Selected punctuation and line comparisons, including THEFT on [p. 850](https://archive.org/download/copiouscriticale0000will/page/leaf866.jpg). |
| [Digital Library of India, Hyderabad, item 2015.88364](https://archive.org/details/in.ernet.dli.2015.88364) · [p. xi](https://archive.org/download/in.ernet.dli.2015.88364/page/n18_w3345.jpg) | A clearer American copy confirmed the last digit of 293 in the abbreviation list under Vulc. Gall. |

### Earlier printings of the index

The American supplement uses the same page sequence and line setting as the proper names in J. E. Riddle and T. K. Arnold’s *A Copious and Critical English–Latin Lexicon*, revised for America by Charles Anthon. The earlier book explains why Smith and Hall’s pagination returns from 964 to 709.

- [Harper, 1864, University of Toronto](https://archive.org/details/copiouscriticale00ridduoft) · [American preface](https://archive.org/details/copiouscriticale00ridduoft/page/n10/mode/1up) · [first](https://archive.org/details/copiouscriticale00ridduoft/page/n726/mode/1up) and [last](https://archive.org/details/copiouscriticale00ridduoft/page/n771/mode/1up) index pages. Each of the 46 index pages matched its Smith–Hall counterpart in both directions.
- [1849 American printing](https://archive.org/details/copiouscriticale00ridd_1) · [p. 728](https://archive.org/details/copiouscriticale00ridd_1/page/n745/mode/1up). Clearer impressions settled readings such as the genitive *-arum* in Iresiæ.

### Electronic transcriptions

| Source | Role |
| --- | --- |
| [Distributed Proofreaders project](https://www.pgdp.net/c/project.php?id=projectID5775aeccac0c7) · [public project list](https://www.pgdp.net/c/list_etexts.php?x=s&offset=1400&per_page=100#projectID5775aeccac0c7) | Source credited by Murzintcev. The extraction began with his public files. The project page can require a login. |
| [Nikita Murzintcev’s edition](https://latin-dict.github.io/dictionaries/SmithHall1871.html) · [release v0.2](https://github.com/latin-dict/SmithHall1871/releases/tag/v0.2) · [pinned commit](https://github.com/latin-dict/SmithHall1871/tree/e138445626b6a21f028978d9ddb09fa6aa7c777b) | The [StarDict archive](https://github.com/latin-dict/SmithHall1871/releases/download/v0.2/SmithHall1871-stardict.zip) supplied stable lookup order. The [SLOB archive](https://github.com/latin-dict/SmithHall1871/releases/download/v0.2/SmithHall1871-slob.zip) supplied reading order and printed-page links. Both encode one transcription. |
| [Murzintcev v0.1](https://github.com/latin-dict/SmithHall1871/releases/tag/v0.1) · [Logos archive](https://github.com/latin-dict/SmithHall1871/releases/download/v0.1/SmithHall1871-logos.zip) | The earlier DOCX supplied paragraph sequence, group boundaries and typography for comparison. |
| [Daniel Persigehl’s Verba JSONL](https://github.com/daniel-persigehl/verba/blob/53080fe167bc0e7886a21c3cdf34b1dbd4dcb055/source/smithhall_schema.jsonl) · [attribution](https://github.com/daniel-persigehl/verba/blob/53080fe167bc0e7886a21c3cdf34b1dbd4dcb055/ATTRIBUTION.md) · [license](https://github.com/daniel-persigehl/verba/blob/53080fe167bc0e7886a21c3cdf34b1dbd4dcb055/LICENSE) | This derivative of the earlier [XDXF](https://github.com/latin-dict/SmithHall1871/releases/download/v0.1/SmithHall1871-xdxf.zip) helped identify possible headings. Each accepted boundary required photographic evidence. Verba supplies no independent textual vote. |
| [Fergus Walsh’s Riddle–Arnold index](https://github.com/FergusJPWalsh/riddle-arnold/tree/26da0948fb88d19faf64c0868249990e80a9aa16) · [TSV](https://github.com/FergusJPWalsh/riddle-arnold/blob/26da0948fb88d19faf64c0868249990e80a9aa16/riddle-arnold-proper-names.tsv) · [CC BY-SA 4.0 terms](https://github.com/FergusJPWalsh/riddle-arnold/blob/26da0948fb88d19faf64c0868249990e80a9aa16/LICENSE.md) | Separate comparison of proper-name boundaries. The readings here come from the printed index and scan OCR. Keep the Walsh table and its derived comparison data outside this distribution. |

The [HathiTrust holdings](https://catalog.hathitrust.org/Record/007158014), [additional Archive listing](https://archive.org/details/copiouscriticale0000smit) and [searchable copy listing](https://archive.org/details/eng-lat-smith-hall) were catalog leads. They carry no independent weight in the page totals. The Winge/Latinitium edition supplied no text or markup.

### Other textual checks

When an apparent error concerned a quotation, the cited author, the dictionary’s own parallel passages and a historical lexicon helped distinguish an abbreviated quotation from a copying error. Examples include [Lewis and Short via Perseus](https://atlas.perseus.tufts.edu/dictionaries/entry/urn:cite2:scaife-viewer:dictionary-entries.atlas_v1:lat.ls.perseus-eng2-n13495/), [Lewis and Short via Alatius](https://www.alatius.com/ls/index.php?l=insere), [Cicero, *Ad Quintum fratrem* 1.1.37](https://beta.perseus.tufts.edu/urn%3Acts%3AlatinLit%3Aphi0474.phi058.perseus-lat2/section%3A1.1.37/), [Cicero, *De oratore* 3](https://www.intratext.com/IXT/LAT0144/_P51.HTM), [Virgil, *Aeneid* 4](https://www.thelatinlibrary.com/vergil/aen4.shtml) and [Quintilian, *Institutio oratoria* 6](https://www.thelatinlibrary.com/quintilian/quintilian.institutio6.shtml). Quantity checks included [abhorreo](https://alatius.com/ls/index.php?l=abhorreo), [valeo](https://alatius.com/ls/index.php?l=valeo), [dirimo](https://alatius.com/ls/index.php?l=dirimo) and [subigo](https://alatius.com/ls/index.php?l=subigo). The `reference` fields in [the emendation register](edition/emendations.jsonl) link to evidence for individual readings.

## How the edition was made

1. **Decode the source.** StarDict and SLOB were decoded separately. All 30,251 payloads agreed in their internal markup and lookup labels after matching, including duplicate occurrences. A payload could be a sense fragment, a divider, or several articles. Source IDs preserve that history. For example, the numeric fragment beginning “when the ref. is to what is g.’d” belongs to GRANT (verb), I.6, on [p. 349](https://archive.org/details/copiouscriticale00smit/page/n368/mode/1up).
2. **Map each page.** The project reconciled PDF order, scan metadata, printed numbers and image coordinates. Archive OCR word boxes were sorted into columns and compared with independent Apple Vision OCR of the same images. Matching distinctive words in both directions across copies identified page order. Folding case, accents and ligatures was limited to finding candidates. The reading retains Unicode distinctions.
3. **Recover whole entries.** Direct examination of photographed columns traced continuations across pages, reassigned 1,095 displaced passages, and recovered 1,295 separately searchable headings that shared source records. Dashes repeating the preceding word remain in the text. Expanded search labels distinguish the intended English compounds. Preserve a definition shared by several printed heads as a unit.
4. **Check the printed text.** AI-assisted image comparison covered 12 preliminary pages, 964 dictionary pages and 46 index pages. The review included the index half-title and blank verso. The index was transcribed directly from its printed pages and OCR. Pairs of adjacent words anchored the comparison of OCR streams across the volume. Photographs and parallel passages helped settle discrepancies involving quotations, abbreviations, vowel quantities, Greek accents and breathings, senses, typography and cross-references. Agreement between OCR streams can mask shared errors. There has been no complete human proofread.
5. **Verify the edition.** The continuous HTML and plain text were checked against all 37,383 ordered records. The emendation register documents 288 corrections to the printed text in 273 entries. For example, under BELOW the dictionary prints *mei sub terræ ibit imago*. The text reads *mei sub terras ibit imago*, following [Virgil, *Aeneid* 4.654](https://www.thelatinlibrary.com/vergil/aen4.shtml).

### How to locate a passage

Use `section` with `page`. Each article stays together under its opening page. For example, dictionary p. 622 lies within QUESTION and starts no new article. For an entry spanning multiple pages, the emendation register identifies the page and column of the affected passage. Subtract one from the UCLA `pdf_page` to get the Internet Archive reader number after `n`.

| Section | Printed sequence | UCLA PDF pages |
| --- | --- | --- |
| Front matter | Title, copyright, preface, abbreviations | 9–20 |
| Dictionary | 1–964 | 21–984, printed page + 20 |
| Index half-title and blank verso | Unnumbered | 985–986, only the title enters the text |
| Index of Proper Names | 709–754 | 987–1032, printed page + 278 |

### Editing and data integrity

- Preserve historical English, abbreviations, authorial questions, brackets, Latin and Greek. Correct a transcription error to match the type. For a clear Latin or Greek printing error, give the defensible reading in the text and preserve the printed form, correction, page, column and evidence in [the emendation register](edition/emendations.jsonl). A difference from modern usage alone is insufficient. Escalate a genuinely unreadable passage for physical comparison before adopting a reading. Keep working doubts outside the reader.
- Preserve record IDs, homographs, aliases, parent links, print sequence and `source_ids`. The E and F dividers preserve their two upstream IDs directly as `id`. Other inherited IDs occur in `source_ids`. Only `article`, `subentry` and `proper_name` are lexical roles. Search `headword` and `aliases`, then display `text` or `html`.
- Give every emendation a `reason`. Use `reference` for the main supporting source when available and `additional_references` for any further citations. Preserve separate register rows for distinct changes in one passage. A shared explanation can cover several related changes.
- Keep the stored Unicode sequence. Span offsets are zero-based code points with an exclusive end. Recalculate them after editing.
- The 37,383 records include 27,123 articles, 1,742 subentries and 8,451 proper names. The dictionary contains 58,346 marked senses and 42,046 cross-references. Of the references, 41,686 have one destination, 53 have multiple candidates and 307 have no matching key. Preserve the printed directions without inventing links.
- Compare every record’s HTML with the corresponding element in the continuous reader. Check every contents link, both closing lines and the final proper name Zwickau. The plain text joins records with two newlines, wraps the index half-title in form feeds and ends with one newline. The JSON, text, HTML and ZIP must agree after every correction.

## Validate a checkout

Run these commands at the repository root on macOS. They check the distributed files and ZIP integrity, then the separately packed contents. The ZIP adds the root license and its own checksum list. These tests verify the release files. Repeating the photographic collation requires the source materials and editorial records described above.

```sh
(cd edition && shasum -a 256 -c SHA256SUMS)
unzip -t edition/Smith-Hall-1871.zip
python3 - <<'PY'
from collections import Counter
from hashlib import sha256
from pathlib import Path
from zipfile import ZipFile
import json

folder = Path("edition")
with ZipFile(folder / "Smith-Hall-1871.zip") as z:
    names = set(z.namelist())
    assert len(names) == len(z.namelist())
    expected_files = {
        "Contents.html", "Smith-Hall-1871.html", "Smith-Hall-1871.txt",
        "book.jsonl", "emendations.jsonl", "README.md", "RIGHTS.md",
        "LICENSE", "LICENSE.upstream", "SHA256SUMS",
    }
    assert names == expected_files
    manifest = dict(line.split("  ", 1)[::-1] for line in z.read("SHA256SUMS").decode().splitlines())
    assert set(manifest) == names - {"SHA256SUMS"}
    for name, expected in manifest.items():
        source = Path(name) if name == "LICENSE" else folder / name
        data = z.read(name)
        assert sha256(data).hexdigest() == expected and data == source.read_bytes(), name

ids, sources, targets = set(), set(), set()
roles = Counter()
marks = Counter()
with (folder / "book.jsonl").open(encoding="utf-8") as f:
    for i, line in enumerate(f, 1):
        r = json.loads(line)
        assert r["order"] == i and r["id"] not in ids
        ids.add(r["id"])
        roles[r["role"]] += 1
        sources.update(r.get("source_ids", []))
        for s in r.get("spans", []):
            assert 0 <= s["start"] < s["end"] <= len(r["text"])
            marks[s["kind"]] += 1
            if "target_id" in s:
                targets.add(s["target_id"])
assert len(ids) == 37383 and targets <= ids
assert marks["sense"] == 58346 and marks["cross_reference"] == 42046
assert [roles[k] for k in ("article", "subentry", "proper_name")] == [27123, 1742, 8451]
assert {f"sh1871-{n:06d}" for n in range(1, 30252)} == sources | {"sh1871-010297", "sh1871-011452"}
assert {"sh1871-010297", "sh1871-011452"} <= ids
with (folder / "emendations.jsonl").open(encoding="utf-8") as f:
    notes = [json.loads(line) for line in f]
assert len(notes) == 288 and len({n["id"] for n in notes}) == 273
assert all(n["id"] in ids and n["before"] != n["after"] and n["reason"].strip() for n in notes)
print("Verified", len(ids), "records and", len(notes), "emendations")
PY
```

## Reuse

Keep the [CC BY 4.0 license](LICENSE), [source credits and rights statement](edition/RIGHTS.md) and [original upstream notice](edition/LICENSE.upstream) together. The historical text remains public domain. The project’s CC BY 4.0 license does not cover the [UCLA facsimile](edition/RIGHTS.md#internet-archive-facsimile). Git LFS stores the unmodified Internet Archive PDF at `sources/copiouscriticale00smit.pdf`. If a clone contains only the LFS pointer, run `git lfs pull --include="sources/copiouscriticale00smit.pdf"` with Git LFS installed. Check the file against the size and SHA-256 in the rights statement. Keep the PDF, private review documents, application code and working OCR caches outside the portable dictionary ZIP.
