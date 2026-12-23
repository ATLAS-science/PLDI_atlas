# PLDI (SIGPLAN Compiler Construction) Authors Atlas

**Open the atlas: https://atlas-science.github.io/PLDI_atlas/**

A map of the people of **PLDI, the ACM SIGPLAN Conference on Programming Language Design and Implementation**.
A *programming language* is the language in which people tell a computer what to do. A *compiler* is the program that
translates it into the steps of the machine. PLDI is about both: how to make languages clear and safe, and how to make
the translated programs fast and correct.

- Every circle is a person who took part in PLDI.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's PLDI papers and co-authors.
Type a name or a word of a title in the search box.

## One series, several names

| Years | Name |
|---|---|
| 1979, 1982, 1984, 1986 | SIGPLAN Symposium on Compiler Construction |
| 1987 | Symposium on Interpreters and Interpretive Techniques |
| since 1988 | Conference on Programming Language Design and Implementation (PLDI) |

ACM counts all of them as one series (PLDI 2022 was the 43rd by its count, which starts in 1979), so this is one atlas.
The European conference CC (Compiler Construction) is another series and is not shown here.

## What is inside

The meetings of 1979-2026. The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

- **Papers**. Until 2022 they are printed in the proceedings, since 2023 in a journal, Proceedings of the ACM on
  Programming Languages (PACMPL), issue "PLDI". Both are shown in the same way.
- **Journal papers** presented at the conference: papers of the journal TOPLAS, and papers of the "SIGPLAN Track"
  (chosen papers of the conferences OOPSLA, POPL and ICFP).
- **Posters**: the works of the Student Research Competition, 2022-2026.
- **Programmes**: sessions with the works in them, keynotes, invited talks, tutorials, panels and session chairs
  for 1994-1996, 2000, 2002-2006 and 2009-2026; only the tutorials for 2007.
  For 2005, 2006, 2009, 2010 and 2013 the names and chairs of the sessions are known, but which paper belongs to which
  session was worked out from the order and the titles of the papers. The files of these years say so.
- **Workshops** with organizers of their own are atlases of their own: see [WORKSHOPS.md](WORKSHOPS.md).

## Where the data come from

- [dblp](https://dblp.org/db/conf/pldi/), the computer science bibliography (dump of 2026-12-23, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles. Six people whom dblp
  lists under two ids are joined by hand (`data/people.yaml`).
- [Crossref](https://www.crossref.org/): every year was compared with it on 2026-12-23. dblp lacked one paper of 2025
  and one author of a paper of 1986; both are added (`data/sources/extra-pldi.tsv`).
- The programmes: the pages of the conference, its announcements on mailing lists, and the session records of the ACM
  proceedings. Each file in `data/programs/` names its source.

## What is missing

- The sessions and chairs of 1979-1993, 1997-1999, 2001, 2007 and 2008.
- The chairs of 2021 and the last sessions of 2026.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/PLDI_atlas/issues).
