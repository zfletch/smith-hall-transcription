# William Smith & Theophilus D. Hall
## A Copious and Critical English–Latin Dictionary (1871)

Open Contents.html to browse the preliminaries, dictionary and Index of Proper Names by section, letter or printed page. Keep the HTML files together. Smith-Hall-1871.html also works on its own, without a network connection. Use the browser’s Find command for words or quotations. A search for a Latin word may require its printed diacritics.

The edition comprises twelve preliminary pages, 964 dictionary pages and 46 pages of the American index. Its 27,123 main articles, 1,742 subentries and 8,451 proper-name entries follow print order. A heading shared by several words can belong to one article. The dictionary has no X section. The index includes X. Page 622 is part of the long entry QUESTION (noun).

### Files

- Smith-Hall-1871.html gives the continuous reading text and preserves the typesetting distinctions represented in the digital edition.
- Smith-Hall-1871.txt is a UTF-8 text derivative. Blank lines separate records. Form feeds set off the separate index half-title. Plain text loses typographical distinctions.
- book.jsonl contains 37,383 UTF-8 JSON objects in reading order. The objects include twelve front pages, the dictionary and index entries, fifty letter dividers, two section titles, the unnumbered index half-title and two closing lines.
- emendations.jsonl records 288 editorial corrections to printed readings in 273 entries. The before and after fields preserve the readings, including any recorded markup. Each reason explains the editorial decision. The optional reference field gives a supporting URL or citation. The additional_references array lists further sources when present. Use section and page together. A record without a section field belongs to the dictionary.
- RIGHTS.md and LICENSE.upstream describe provenance and terms of reuse. SHA256SUMS covers the accompanying files.

### Record format

Each line of book.jsonl has an order starting at 1, a unique id that also serves as the HTML anchor, a section, role, page, pdf_page, text and html. The html field holds the complete element as it appears in the reading file. Text is Unicode, including combining marks. Layout whitespace may differ between text and HTML. The printed page numbers for the two alphabetical sections overlap. Use section and page together. An unnumbered page has a null page. The one-based pdf_page refers to the UCLA copy at https://archive.org/details/copiouscriticale00smit. For example, dictionary page 899 is PDF page 919. An entry that runs across a page break is kept together under its starting page.

The dictionary has article, subentry, section_heading, title and closing_line roles. The index has proper_name, index_heading, half_title, title and closing_line roles. The unnumbered half-title on PDF page 985 and the heading on index page 709 both read INDEX OF PROPER NAMES. Preliminary pages use front_page. To make a search index, select article, subentry or proper_name and index headword and aliases. Keep homographs distinct by id. Read text or html for the printed form, including ditto dashes and shared heads. An optional parent_id identifies an explicitly recorded family relationship. Another 88 phrase subentries have expanded lookup headings without an explicit parent assignment. The source_ids field traces dictionary content to Murzintcev’s public-domain transcription. Additions supplied entirely from the printed pages can have an empty list. The index uses line_ids instead.

Dictionary spans use zero-based Unicode code-point offsets in text, inclusive at start and exclusive at end. Preserve the original Unicode sequence when using these positions. The spans cover recorded typography, senses and references. They describe the available structured markup. Some labels and directions remain only in the text. A reference’s lookup_target gives the search expression. A target_id is supplied when that lookup has one destination. Of 42,046 marked references, 41,686 have one destination, 53 have several possibilities and 307 have no matching lookup. The printed words remain in each case.

### Editorial method

The American Book Company impression at UCLA bears the Harper & Brothers copyright date 1871. The text starts from Nikita Murzintcev’s public-domain edition, credited to Distributed Proofreaders. Direct AI comparison used photographed printed pages, with additional witnesses including the London impression available at https://doi.org/10.26181/22299304. The American index was checked separately. This is a reading transcription. It reflows columns, follows continuations and omits repeated page furniture. Original spelling, authorial brackets and questions, quotations and quantity marks belong to the text. Clear Latin and Greek printing errors are corrected in the reading and documented separately. Private working annotations are excluded from the reading files. The scans and editorial decisions remain the evidence for individual readings.

AI-assisted proofreading covered all 1,022 pages of the text. The index half-title and its blank verso were also checked against the scan. There has been no complete human proofread. Transcription, interpretation or formatting errors may remain.
