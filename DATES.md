# How to check the dates

## Posts and comments on LinkedIn

LinkedIn builds the time of creation into its identifiers. Shift the 19-digit number of a post or a comment right by 22 bits, and the result is the time in milliseconds since 1 January 1970 UTC. In a shell with Python it is one line.

```sh
python3 -c "import datetime as d; print(d.datetime.fromtimestamp((7483915072998858752 >> 22) / 1000, d.timezone.utc))"
```

The identifiers of all comments, except those of the removed thread 16, are in [data/threads.json](data/threads.json). The identifiers of his posts are in [data/his-posts.json](data/his-posts.json).

The number proves when a post or a comment was created. It does not prove that the text was not changed later. LinkedIn marks an edited text, and [PUBLIC-THREADS.md](PUBLIC-THREADS.md) repeats this mark. On 30 December 2026 I opened all 46 posts to which the README, the chronology and the tables link. Three of them have this mark, his posts of 1 July at 15:00, of 4 July and of 22 July, and the places where I use them say so.

The times of the direct messages were read from the page of the conversation. Most of them can be compared with the clock in the screenshots.

## My texts

The dates of my texts do not rest on my site alone. Medium keeps the time of publication and of the last change in the source of the page. OSF keeps the date and the checksum of each file. Zenodo keeps the time when a record was created.

| Text | Where the date can be checked |
| --- | --- |
| Coherence as a New Semantic Force of Adaptation | [Medium](https://medium.com/@MxBv/coherence-as-a-new-semantic-force-of-adaptation-98aac8d1e88a), published 8 November 2025, 02:03:58, no later change |
| Structural Drift as a Fundamental Law of Adaptive Behavior | [Medium](https://medium.com/@MxBv/structural-drift-as-a-fundamental-law-of-adaptive-behavior-45df913a6fa9), published 23 November 2025, 13:14:43, no later change |
| ONTOΣ IV | [Medium](https://medium.com/@MxBv/onto%CF%82-iv-intentionality-without-ownership-28cae69bf3a4), published 8 January 2026, 15:52:02, last change the same day at 23:48:07 |
| Extremes as a Test of Regimes, Identity, and Navigational Cybernetics of Order 2.5 | [Medium](https://medium.com/@MxBv/extremes-as-a-test-of-regimes-identity-and-navigational-cybernetics-of-order-2-5-e50bb944abc8), published 8 February 2026, 14:18:25, no later change |
| ONTOΣ VI | [Medium](https://medium.com/@MxBv/onto%CF%82-vi-phase-mechanics-a82ea940aac4), published 9 February 2026, 15:22:47, no later change |
| ONTOΣ VI.I | [Medium](https://medium.com/@MxBv/drift-is-not-an-error-b971c236aacd), published 16 February 2026, 16:00:13, last change the same day at 23:41:11 |
| ONTOΣ VII | [Medium](https://medium.com/@MxBv/onto%CF%82-vii-from-formal-verification-to-admissibility-architecture-993ae89f2f36), published 17 February 2026, 15:43:16, no later change |
| Why Causality Is Not Enough | [Medium](https://medium.com/@MxBv/why-causality-is-not-enough-bc172bc0710e), published 17 February 2026, 16:09:22, no later change |
| Transaction-Level Admissibility Stops Bad Actions | [Medium](https://medium.com/@MxBv/transaction-level-admissibility-stops-bad-actions-bac0c8703e42), published 28 February 2026, 15:33:06, no later change |
| Navigational Cybernetics 2.5, v2.1, the source of the axioms | [OSF](https://osf.io/nhtc5/), file NC25v21.pdf of 12 March 2026, 22:58:18, the only version, SHA-256 `1f774f1354f6d52e447c8d4f54c205d0de283075094dd4ce091897a31a0820f6` |
| The Boundary That Comes to You | [Medium](https://medium.com/@MxBv/the-boundary-that-comes-to-you-on-structural-implosion-as-the-fourth-extremum-mode-445719d38f7f), published 16 March 2026, 15:13:49, last change the same day at 15:21:08 |
| UTAM Part II, Will as Formal Operator | [Zenodo](https://zenodo.org/records/19646174), record created 20 April 2026, 09:00:29 |
| Admissibility as a Formal Object | [OSF](https://osf.io/kj3sd/), file of 3 May 2026, 00:18:50, the only version |
| Where NC2.5 Sits | [OSF](https://osf.io/d7v5g/), file of 4 May 2026, 23:28:59, the only version |

## His documents on Zenodo

Three dates belong to such a document. The date that he gives stands on the title page, in the text or in the record. The time inside the file comes from the clock of the computer that wrote it. The time of the upload is set by Zenodo, and an author cannot choose it. A text can be older than its file, because a file can be written anew from a text that existed before. Times are UTC.

An author can exchange the files of a published record within 30 days ([Zenodo](https://help.zenodo.org/docs/deposit/manage-files/)), so the time of the record alone does not show when a file came there. Zenodo keeps two times for each file too, when it was stored and when it was last changed. The column Uploaded gives the first of them. For every open document in this table the second lies in the same minute, except ECA, where it is two minutes later. So I take the file that I read for the file of that day. For a closed record only the time of the record can be seen.

Of the 110 records two were created before our first contact, AGL on 30 May and GUD on 19 June.

| Document | Date he gives | The file | Uploaded |
| --- | --- | --- | --- |
| [Architectural Intelligence (ArI)](https://zenodo.org/records/21849627) | 8 August 2026, in the record | made 31 January 2026, 06:35 | 8 August 2026, 10:28 |
| [Intelligence From Architecture (IFA)](https://zenodo.org/records/22136069) | 12 February 2026, in the record | made 2 February 2026, 22:48 | 28 August 2026, 02:35 |
| [COHERENCE](https://zenodo.org/records/23148814) | 9 February 2026, in the record | made 8 February 2026, 11:37 | 5 October 2026, 01:39 |
| [Authority-Governed Learning (AGL)](https://zenodo.org/records/20467588) | March 2026, on the title page | made 19 May 2026, 00:01, last changed 30 May 2026, 17:30 | 30 May 2026, 21:06 |
| [Coherence and Admissibility](https://zenodo.org/records/21511327) | 1 May 2026, on the title page | made 30 June 2026, 22:22 | 23 July 2026, 13:50 |
| [Tau-Governed Rescue Drone Swarm](https://zenodo.org/records/22984121) | 6 May 2026, on the title page | made 21 August 2026, 17:54 | 26 September 2026, 23:38 |
| [Enterprise Constitutional Architecture (ECA)](https://zenodo.org/records/21511437) | 23 May 2026, in the record | made 7 July 2026, 20:32 | 23 July 2026, 13:59 |
| [Governance Under Degradation (GUD)](https://zenodo.org/records/20767138) | 14 June 2026, in its revision history | made 15 June 2026, 13:46 | 19 June 2026, 21:44 |
| [Recursive Continuity-Preserving Emergence (RCPE)](https://zenodo.org/records/22135698) | 1 July 2026, on the title page | made 28 August 2026, 01:38 | 31 August 2026, 17:41 |
| [The Mathematics of Identity Drift](https://zenodo.org/records/21511082) | 23 July 2026, in the record | no time of making, last changed 17 July 2026, 18:04 | 23 July 2026, 13:35 |
| [Identity Through Invariance](https://zenodo.org/records/21511239) | 18 July 2026, in the record | closed to readers | record created 23 July 2026, 13:41 |
| [Coherence, Cognitive Metabolism, and Invariant-Driven Continuity](https://zenodo.org/records/21917754) | August 2026, on the title page | made 13 August 2026, 11:37 | 13 August 2026, 11:43 |
| [Statement of Academic Precedence](https://zenodo.org/records/21918846) | August 2026, on the title page | made 13 August 2026, 12:47 | 13 August 2026, 12:50 |
| [Cognitive Metabolism](https://zenodo.org/records/22258691) | 2 September 2026, in the record | no time of making, last changed 2 September 2026, 16:42 | 2 September 2026, 16:48 |
| [Cognitive Metabolism, Structural Irreversibility](https://zenodo.org/records/22259520) | July 2026, on the title page | made 2 September 2026, 17:45 | 2 September 2026, 17:49 |
| [System Drift Observatory](https://zenodo.org/records/22984058) | 18 September 2026, in the record | made 18 September 2026, 10:40 | 26 September 2026, 23:26 |
| [Constitutional Epistemology](https://zenodo.org/records/23932741) | 3 November 2026, in the record | made 31 October 2026, 18:50 | 3 November 2026, 22:30 |
| [Governance of Constitutional Change](https://zenodo.org/records/24296133) | 17 November 2026, in the record | made 26 August 2026, 02:32, last changed 17 November 2026, 02:10 | 17 November 2026, 02:13 |
| [The dossier, revision 8.0](https://zenodo.org/records/24973956) | 8 December 2026, on the title page | made 8 December 2026, 12:29 | 8 December 2026, 12:39 |
| [GUD-1.1, Continuity-Preserving Intervention](https://zenodo.org/records/25462253) | 20 December 2026, in the record | made 20 December 2026, 20:19 | 20 December 2026, 20:22 |

One more book I read from SSRN. It is [Security From Architecture](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7319459), abstract 7319459, 192 pages. The file was made on 7 February 2026. He gives 9 February 2026 as the date of the book on Amazon, 14 February 2026 as the date of the paper on SSRN (thread 10), and in his dossier 21 August 2026 as the day when SSRN distributed it. On the page of SSRN these two are the date written and the date posted. None of these dates shows that this very file was public before 2 July. The size and the SHA-256 of the file that I read are in the list named below.

On Zenodo the time of the upload can be read in the field `created` of the file, the time of its last change in `updated`, and the checksum next to them. In a shell it is one line.

```sh
curl -s https://zenodo.org/api/records/20767138/files
```

I read the documents in the viewer of Zenodo on 30 December 2026. Page numbers count the pages of the file. The list of all 110 records, with the dates and the checksums, is in [data/his-documents.json](data/his-documents.json).

## What I went through

| Where | What I read | From when it is |
| --- | --- | --- |
| His page on LinkedIn | All 84 posts that it shows before our first contact, and the 296 after it | 7 January to 30 December 2026 |
| [dev.to](https://dev.to/michal_harcej) | All 28 articles before our contact | 8 October 2025 to 21 June 2026 |
| [Medium](https://medium.com/@michalharcej) | The one article before our contact | 28 October 2025 |
| [LessWrong](https://www.lesswrong.com/posts/MDCgNLuw6iC4Fhhbb/coherence-not-consciousness-a-new-foundation-for-trustworthy) | "Coherence, Not Consciousness" | 17 December 2025 |
| [Zenodo](https://zenodo.org/search?q=Harcej) | All 76 open documents that he or Kamilla Harcej put there | Nine of the files were made before our contact, from 31 January to 30 June 2026 |
| [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7319459) | "Security From Architecture", 192 pages | The file was made on 7 February 2026 |

I searched these texts for the words of the tables and read the places where the words stand. In the texts before our contact the word burden means the burden of compliance in three articles on dev.to, and the burden of proof, an evidentiary burden and a microbial burden in three of the nine files. As something that a system accumulates I did not find it there. In "Security From Architecture" the words burden, irreversible and trajectory do not occur.

To see what I might have missed I also went by his own list. Section 3 of the new revision of his dossier lists his texts by date and says of each what it established. Its first 48 entries are from before 2 July. The dossier is about another dispute, so the list need not be complete for this one. The words accumulate, irreversible, trajectory, burden and viability do not occur anywhere in its 68 pages.

I could not see these texts.

* His posts and articles on LinkedIn from 2025. His page shows me no post older than 7 January 2026 and only ten of his articles, all of them recent.
* The 34 closed records on Zenodo. Six of them carry a date before our contact. Two of the six are about the attention economy of computation, so his debt of attention may stand there earlier than in the texts that I could read.
* Books that are not on Zenodo, such as "The AI Reality" and "Intelligence Without Collapse", and three more papers that his dossier names on SSRN, with dates of September and October.
* His own sites, which did not answer on 30 December.

| Closed record with an early date | Date in the record | Record created |
| --- | --- | --- |
| [Resonant Coherence as a Unified Law of Physics and Information](https://zenodo.org/records/22135430) | 10 December 2025 | 28 August 2026 |
| [Tau Transform](https://zenodo.org/records/22236036) | 10 January 2026 | 1 September 2026 |
| [Attention Economy of Computation (AEC)](https://zenodo.org/records/22135087) | 26 May 2026 | 28 August 2026 |
| [Attention Economy of Computation (AEoC)](https://zenodo.org/records/22238216) | 1 June 2026 | 1 September 2026 |
| [Governed Prompt Architecture (GPA)](https://zenodo.org/records/22264348) | 22 June 2026 | 3 September 2026 |
| [Coherence-Driven Emergentism (CDE) - A Formal Theory of Meaning Through Coherence-Preserving State Evolution](https://zenodo.org/records/21511571) | 23 June 2026 | 23 July 2026 |

## How often the words occur in his posts

I counted in how many of his LinkedIn posts of 2026 each word appears. His page shows 380 posts from 7 January on, 84 of them before our first contact on 2 July and 296 after it. The share in brackets is the share of the posts of that period.

| Word | Before, of 84 | After, of 296 | First after | Last |
| --- | --- | --- | --- | --- |
| burden | 0 | 10 (3%) | 15 July | 21 October |
| debt | 0 | 7 (2%) | 12 July | 19 July |
| identity drift | 0 | 12 (4%) | 17 July | 30 November |
| continuity science | 0 | 23 (8%) | 17 July | 19 December |
| predicate | 0 | 6 (2%) | 5 July | 7 December |
| viability | 0 | 1 | 17 October | 17 October |
| long-horizon | 0 | 0 | | |
| identity | 3 (4%) | 91 (31%) | 3 July | 30 December |
| continuity | 10 (12%) | 74 (25%) | 3 July | 30 December |
| accumulate and its forms | 2 (2%) | 20 (7%) | 12 July | 25 December |
| trajectory | 1 (1%) | 5 (2%) | 19 July | 25 December |
| irreversible and its forms | 1 (1%) | 3 (1%) | 15 July | 22 July |
| admissible and its forms | 26 (31%) | 81 (27%) | 4 July | 30 December |
| drift | 23 (27%) | 56 (19%) | 3 July | 30 December |

In two of the 380 posts he names me or NC2.5, those of 15 and 17 July.

The count covers posts only, and a word is not yet an object. What the words stand for is in [SIDE-BY-SIDE.md](SIDE-BY-SIDE.md). One more post is known to me, of 31 January. It opens under a link that he gave himself (thread 10), but his page does not show it, so other posts may be missing in the same way. The numbers of all 380 posts are in [data/his-posts.json](data/his-posts.json) with the way to open them, so that anyone can repeat the count or choose other lines for the tables.
