# HAVA Violations

> **Educational guide. Not legal advice.** This page explains a federal law in plain language. It is not written by a lawyer, and it is not a substitute for one. The claims below are the legal position a complainant raises. A state commission, a court, or the U.S. Department of Justice decides whether a violation occurred. Where a fact could not be confirmed against a primary source, it is marked **[VERIFY: …]**. Nothing here claims anything about anyone's intent. Facts and dates only.

**Jump to:** [What HAVA is](#what-hava-is) · [Why it exists](#why-it-exists) · [What Title III requires](#what-title-iii-requires) · [The core principle](#the-core-principle) · [What a HAVA Violation Looks Like](#what-a-hava-violation-looks-like) · [Ashland County, Wisconsin](#ashland-county-wisconsin-el-26-62-a-hava-complaint-in-practice) · [Next: Resources](Resources)

**Words used on this page**
- **HAVA** = Help America Vote Act of 2002.
- **CVR** = cast vote record. It is the per-ballot electronic record of how a tabulator read each ballot.
- **Tabulator** = the machine that scans and counts paper ballots (for example, an ES&S DS200).
- **EMS** = election management system. It is the software that programs the tabulators and reads their results back.
- **Audit trail** = the records that let someone check how the system counted.

---

## What HAVA is

The Help America Vote Act of 2002 is a federal election law. President George W. Bush signed it on October 29, 2002. It is Public Law 107-252, 116 Stat. 1666. The Department of Justice says it is "codified at 52 U.S.C. 20901 to 21145." ([DOJ](https://www.justice.gov/crt/help-america-vote-act-2002); [GovInfo](https://www.govinfo.gov/app/details/PLAW-107publ252/))

HAVA has several parts, called titles. **Title III** sets the minimum standards for voting systems. Title III is codified starting at **52 U.S.C. § 21081**, and it continues in the sections after it. Everything on this page starts from § 21081.

*A note on citations:* "52 U.S.C. § 21081 and following" is the right anchor for Title III. The whole act runs from § 20901 to § 21145, and it includes other parts, such as funding (Title I), the Election Assistance Commission (Title II), and enforcement (Title IV).

## Why it exists

Congress passed HAVA after the 2000 election. The Election Assistance Commission says HAVA "addresses improvements to voting systems and voter access that were identified following the 2000 election." It "created new mandatory minimum standards for states to follow in several key areas of election administration." ([EAC](https://www.eac.gov/about/help_america_vote_act.aspx); [EAC 20th anniversary](https://www.eac.gov/news/2022/10/27/eac-recognizes-20th-anniversary-help-america-vote-act-hava))

In plain terms, it sets a **minimum standard** for the voting systems used in federal elections. The goal is that every vote is counted as cast, and that someone can check.

HAVA also leaves the "how" to the states. Section 21085 says: "The specific choices on the methods of complying with the requirements of this subchapter shall be left to the discretion of the State." ([52 U.S.C. § 21085](https://www.law.cornell.edu/uscode/text/52/21085)) That means a state can pick its equipment and procedures. It cannot pick a system that fails the Title III floor.

## What Title III requires

Three federal rules matter most for cast vote records.

**1. Audit capacity: 52 U.S.C. § 21081(a)(2).** Verified word for word against [Cornell LII](https://www.law.cornell.edu/uscode/text/52/21081) and [uscode.house.gov](https://uscode.house.gov/us/usc/119-154/t52/s21081/):

> (A) *In general.* The voting system shall produce a record with an audit capacity for such system.
>
> (B) *Manual audit capacity.* (i) The voting system shall produce a permanent paper record with a manual audit capacity for such system.

Two separate rules sit under (a)(2). **(A)** is the general rule: a record with an audit capacity. **(B)(i)** is the paper-record rule: a permanent paper record with a manual audit capacity. Cite the one you mean. The cast vote record argument rests mainly on **(A)**. A complainant in Wisconsin made exactly that point: the paper record in (B) does not replace the system's own audit record in (A). (See the case study below.)

**2. The definition of "voting system": 52 U.S.C. § 21081(b).** Verified word for word against the same two sources:

> (b) *Voting system defined.* In this section, the term "voting system" means—
> (1) the total combination of mechanical, electromechanical, or electronic equipment (including the software, firmware, and documentation required to program, control, and support the equipment) that is used—
> (A) to define ballots;
> (B) to cast and count votes;
> (C) to report or display election results; and
> (D) to maintain and produce any audit trail information; and
> (2) the practices and associated documentation used—
> (A) to identify system components and versions of such components;
> (B) to test the system during its development and maintenance;
> (C) to maintain records of system errors and defects;
> (D) to determine specific system changes to be made to a system after the initial qualification of the system; and
> (E) to make available any materials to the voter (such as notices, instructions, forms, or paper ballots).

So the "voting system" is not just the machine. It includes the **software and documentation** needed to run and support it. And it expressly includes the equipment and software used **"to maintain and produce any audit trail information"**: that is **§ 21081(b)(1)(D)**. Reporting results is **§ 21081(b)(1)(C)**.

**3. The 22-month retention rule: 52 U.S.C. § 20701.** It says every officer of election "shall retain and preserve, for a period of twenty-two months from the date of any general, special, or primary election" for federal office, "all records and papers which come into his possession relating to any application, registration, payment of poll tax, or other act requisite to voting in such election." ([Cornell LII](https://www.law.cornell.edu/uscode/text/52/20701))

> **Important:** § 20701 is **not part of HAVA.** It is part of the **Civil Rights Act of 1960** (Pub. L. 86-449, title III, § 301). It was formerly classified at 42 U.S.C. § 1974. It still applies to election records. Whether a particular electronic record counts as a record "relating to … other act requisite to voting" is a question a complainant argues and a decision-maker decides. The federal voluntary voting system guidelines (VVSG 1.0 Vol. I § 2.1.10) read the rule broadly for voting systems: "all voting systems shall provide for maintaining the integrity of voting and audit data during an election and for a period of at least 22 months thereafter." The same section says the retention law "does not require that election officials generate any specific type or classification of election record. However, if a record is generated," it must be kept for 22 months. ([EAC, VVSG 1.0 Vol. I](https://www.eac.gov/sites/default/files/eac_assets/1/28/VVSG.1.0_Volume_1.PDF), § 2.1.10, p. 28.) **The VVSG are voluntary** unless a state adopts them.
>
> The newer VVSG 2.0 goes further. Requirement **1.1.5-A** says the system must create "a cast vote record that can be tabulated and audited." Requirement **2.1-D** says all systems must "maintain the integrity of election management, voting, and audit data, including cast vote records (CVRs), during an election and for a period of at least 22 months afterward." ([EAC, VVSG 2.0](https://www.eac.gov/sites/default/files/TestingCertification/Voluntary_Voting_System_Guidelines_Version_2_0.pdf).) These are also voluntary standards. The EAC pages for the ES&S, Dominion and Hart versions listed on the [Resources](Resources#tabulator-and-equipment-compliance) page show testing to VVSG 1.0 (2005).

## The core principle

> ### If your county clerk cannot access or produce the cast vote record, that is a HAVA violation, period.
>
> HAVA requires a voting system that produces a record with an audit capacity (§ 21081(a)(2)(A)). The cast vote record is that audit record. If the county says it has no CVR, or cannot open or generate one, **that statement itself is the violation.** It means the system, as the county deployed it, fails the federal floor.

This is the legal position this guide takes, and the position a complainant raises. It is not a ruling. A state commission, a court, or the Department of Justice decides each case, and respondents may argue otherwise. (In Ashland County, Wisconsin, the clerk's sworn response argues that paper ballots and printed results tapes are enough. See below.)

---

## What a HAVA Violation Looks Like

A HAVA violation is **not** about one clerk having a bad day. It is a **pattern**: the voting system, *as the county deployed it*, cannot do what federal law requires.

**Ashland County, Wisconsin (complaint EL 26-62)** is a working example. The county used ES&S DS200 tabulators. The county clerk wrote that the county "does not have the use of an EVS reporting system" and was "unable to read the sticks that were used or to generate any reports." According to the clerk's own sworn response, the tabulator drives are programmed by the vendor, ES&S, and are returned to ES&S to be cleared and reprogrammed. The same response says neither the county nor the municipalities have the equipment to read the drives. The full facts, and what is and is not verified, are in the [Ashland County section below](#ashland-county-wisconsin-el-26-62-a-hava-complaint-in-practice). The case is still open.

### The four-question test

Any voter can ask these four questions about their own county. Each one maps to one violation.

**Question 1. Can your county clerk open the cast vote record on equipment she controls?**
- **If no, that is violation one: no audit capacity.** 52 U.S.C. § 21081(a)(2)(A).
- *What a "we can't open it" or "we have no CVR" answer shows:* the system produced, or was supposed to produce, an audit record that no official can read. A record nobody in the county can examine is not an audit capacity in practice.
- *Evidence to gather:* the clerk's written answer (email or letter, with dates); your written request for the CVR and its date; the make and model of the tabulators and the EMS (ask for the voting system certificate and the county's list of equipment); any statement about who programs the tabulator media.
- *The other side's usual answer:* paper ballots and printed results tapes already show the same totals. The complainant's response: the paper record is a separate requirement, (a)(2)(B), and it does not show what the tabulator did with each ballot.

**Question 2. Can she produce the CVR herself, or does a private vendor in another state have to generate it for her?**
- **If a vendor must, that is violation two: the system is not maintaining and producing the audit trail.** 52 U.S.C. § 21081(b)(1)(D) ("to maintain and produce any audit trail information").
- *What it shows:* the county depends on an outside party for a record the definition of "voting system" says the system itself must maintain and produce. The definition includes the software and documentation "required to program, control, and support the equipment."
- *Evidence:* the county's contract or service agreement with the vendor; who programs and reads the tabulator media; whether the county owns the EMS software licence; the clerk's answer to "who has the data right now?" Note: HAVA does not say in so many words that the county must do this in-house. That is the complainant's reading of (b)(1)(D).

**Question 3. Is she using only part of the certified voting system, missing the software that makes results readable?**
- **If yes, that is violation three: not the certified system.** Cite 52 U.S.C. § 21081(b)(1)(C) ("to report or display election results"), **plus your state's certification law.**
- *Read this carefully.* The federal statute has **no clause called "certified configuration."** The reporting-software point rests on § 21081(b)(1)(C), because the "voting system" is defined to include the software used to report results. The "certified" part comes from **state law**. For example, Wisconsin law says no "automatic tabulating equipment, or related equipment and materials to be used in an electronic voting system may be utilized in this state unless it is certified by the commission" (Wis. Stat. § 5.91), and defines "voting system" to track the federal definition (Wis. Stat. § 5.02(24w)). Check your own state's rule. Federal (EAC) certificates also state that a certificate is not "a determination that a voting system, when fielded, will be operated in a manner that meets all HAVA requirements."
- *Evidence:* your state's certified-systems list; the certificate for the version your county says it uses; the county's list of installed software; the clerk's answer to "do you have the election management software for this system?"

**Question 4. Were electronic election records sent out of state and erased before the 22-month retention period under 52 U.S.C. § 20701 expired?**
- **If yes, that is violation four: failure to preserve.** 52 U.S.C. § 20701, and your state's retention law.
- *What it shows:* the record needed for an audit was gone, or can no longer be checked, inside the retention window.
- *Evidence:* the election date and the date the media was cleared or returned (count 22 months from the election); who held the media and where; shipping or return records; any written retention policy; the clerk's written answer to "where is the data from this election now?" Report dates only. Do not guess why anything happened.
- *Check the state rule too.* Some states let tabulator media be cleared early if data is first copied to another medium. In Ashland County, the respondent argues the state copy rule does not apply to the county. That is a contested point.

> **The key point.** If your county clerk says the county doesn't have a cast vote record, that statement itself is the violation. HAVA requires the CVR for audit capability. Being unable to produce it means the system fails the federal floor.

### Where the Secretary of State fits

The test above is about the county. Complaints also name the state's chief election official, because HAVA routes voter complaints through the state.
- **State complaint process: 52 U.S.C. § 21112.** A state that takes HAVA funds must keep "State-based administrative complaint procedures" under which "any person who believes that there is a violation of any provision of subchapter III … may file a complaint" (§ 21112(a)(2)(B)). The complaint must be "in writing and notarized, and signed and sworn" (§ 21112(a)(2)(C)). The state must decide within 90 days (§ 21112(a)(2)(H)) unless the complainant agrees to longer. ([§ 21112](https://www.law.cornell.edu/uscode/text/52/21112))
- **Federal enforcement: 52 U.S.C. § 21111.** The Attorney General "may bring a civil action against any State or jurisdiction" for "declaratory and injunctive relief" to carry out the requirements of § 21081 and the sections after it. ([§ 21111](https://www.law.cornell.edu/uscode/text/52/21111))
- **A "failure to enforce" claim** says the state's chief election official knew of the missing record and did not act under the state's complaint process or state law. State what was reported, to whom, and when. Do not state why.

Ready-to-copy complaint language for four allegations (audit capacity; audit trail; non-compliant system; state enforcement) is on the [Resources](Resources#copy-paste-violations) page.

---

## Ashland County, Wisconsin (EL 26-62): a HAVA complaint in practice

> **Here's what a HAVA complaint looks like in practice and what the record shows so far. Follow this process in your own state.**

**The case is OPEN.** There is no decision yet. The clerk **denies all four counts**. Do not describe this case as a win, a ruling, or an order. What follows is the public record so far.

### The law behind the process

The complaint was filed under **Wis. Stat. § 5.061**, Wisconsin's HAVA complaint process. That statute says: "Whenever any person believes that a violation of Title III of P.L. 107-252 has occurred, is occurring, or is proposed to occur with respect to an election for national office in this state, that person may file a written, verified complaint with the commission." ([Wis. Stat. § 5.061](https://docs.legis.wisconsin.gov/document/statutes/5.061)) Section 5.061 is Wisconsin's version of the state complaint process that federal law requires in **52 U.S.C. § 21112**. Every state has a version of this process. The [Resources](Resources#file-in-your-state) page lists them.

### The evidentiary anchor: the clerk's sworn response

The most useful document is the respondent's **sworn written response**, sworn by the clerk before a notary on **November 2, 2026** and posted by the Commission on November 3. In it, the clerk says, in her own words:

> "Neither the municipalities nor Ashland County have the equipment to read the flash drives." (¶ 5)
>
> "After the applicable statutory time frame for retaining the flash drives, the flash drives are returned to ES&S to clear and reprogram for the next election." (¶ 12)
>
> "Respondent informed Complainant that Ashland County does not own the equipment to read the flash drives and thus does not have the capability to produce such records." (¶ 13)
>
> "At the time that Complainant made his public records request, the flash drives from the August 11, 2026 primary election were already in the possession of ES&S to clear and reprogram for the November 3, 2026 general election." (¶ 18)

The documents call the media **USB flash drives**. The response also says the county kept paper ballots, printed results tapes, and a hand-entered tally spreadsheet, and argues these show the same information. The response is posted with the case file: [EL 26-62, Peter Bernegger v. Heather Schutte](https://elections.wi.gov/resources/5061-complaint-help-america-vote-act-violation/el-26-62-peter-bernegger-v-heather-schutte), item "03 - Response".

Earlier, in emails on October 8 and 9, 2026, the clerk wrote: "Ashland County would need to use an EVS reporting system. Ashland County does not have the use of an EVS reporting system, therefore we are unable to read the sticks that were used or to generate any reports."

**Why this matters as evidence.** These are the respondent's own sworn statements. They show that the county and its municipalities cannot read the flash drives from their own tabulators, and that the drives go back to the vendor, ES&S, to be cleared. A complainant in another state can point to a written answer of this kind. Whether that is a HAVA violation is for the Commission to decide.

### The record so far

| Item | What the record shows |
|---|---|
| Parties | Complainant: Peter Bernegger. Respondent: Heather W. Schutte, Ashland County Clerk (official capacity). |
| Law cited | 52 U.S.C. § 21081(a)(2)(A), (b)(1)(C), (b)(1)(D); § 21112; § 20701; Wis. Stat. §§ 5.061, 5.02(24w), 5.91, 7.23(1)(g), 5.84(2) and others. |
| Election at issue | August 11, 2026 partisan primary. The complaint also says the violation is proposed to occur again at the November 3, 2026 general election. |
| Equipment | ES&S DS200 tabulators in eight of the county's sixteen municipalities (sworn response, ¶ 3). |
| Records request | Sept. 29, 2026: ballot images, cast vote records, and spreadsheet files. |

### Step-by-step timeline

1. **Sept. 29, 2026.** The complainant sent a written records request to the Ashland County Clerk.
2. **Oct. 8–9, 2026.** The clerk answered in writing that the county did not have the use of an "EVS reporting system."
3. **Oct. 16, 2026.** The verified HAVA complaint was filed with the Wisconsin Elections Commission (dated Oct. 16; the case page is dated that day).
4. **Oct. 19, 2026.** The Commission sent the clerk a notice letter and a deadline to respond.
5. **Nov. 2, 2026.** The clerk swore her written response before a notary. It was posted on Nov. 3. The complainant's reply was also posted Nov. 3.
6. **Nov. 18, 2026.** The Commission consolidated this complaint with a companion complaint (EL 26-61, Sawyer County).
7. **Nov. 20, 2026.** The Commission told the parties the matters were referred to the Division of Hearings and Appeals (DHA) for a contested-case hearing.
8. **Nov. 25, 2026.** A prehearing conference was held. The DHA scheduling order is dated that day (filed Nov. 27).
9. **Dec. 8–11, 2026.** A contested-case hearing was **scheduled** for the week of December 8, 2026, in Milwaukee. As of Dec. 10, 2026, the case page lists no document showing that the hearing took place.
10. **Dec. 15, 2026.** Post-hearing briefs are due.
11. **Jan. 4, 2027.** The proposed hearing decision is due.
12. **Jan. 13, 2027.** The Commission has until this date to take action on the proposed decision.

**Complainant's public account of the hearing.** On December 10, 2026, the complainant, Peter Bernegger, posted on X: "I won my HAVA complaint filed against the Clerk of Ashland County WI at an evidentiary hearing this week." ([post on X](https://x.com/PeterBernegger/status/2131119447738048881)) This is the complainant's own public account of the hearing outcome. It is his summary, not a written Commission order. As of December 10, 2026, the complainant publicly claims victory. The case remains open, and no written decision has been posted. The post lists three violations: no record with an audit capacity, missing results-reporting software, and failure to preserve and transfer the audit record. These correspond to Count One, Count Two and Count Four below. The post also lists a fourth count, recurrence at the November 3, 2026 election, which corresponds to Count Three below. The post says the clerk has to do four things: purchase an EMS, purchase software to read the records, keep all election records in the county, and send a written retention policy to municipal clerks. These four items are not the same as the relief requested in the complaint. Part V asked that the county have the use of the EMS and reporting software, not that it buy them. Part V did not ask that all records stay in the county, and it did not ask for a written retention policy for municipal clerks.

### The four counts in the complaint

| Count | Allegation | Cited |
|---|---|---|
| One | The voting system "does not produce a record with an audit capacity." | § 21081(a)(2)(A); (b)(1)(D) |
| Two | The county "lacks the software required to report or display election results from its own tabulator media." ElectionWare (the EMS) is the reporting component. The complaint calls this "a component of the certified configuration" under state certification law. | § 21081(b)(1)(C); Wis. Stat. §§ 5.02(24w), 5.91, 7.60(1) |
| Three | The violation "is proposed to occur again" at the Nov. 3, 2026 general election. | § 21081(a)(2)(A), (a)(5); Wis. Stat. §§ 5.061(1), 7.08(6) |
| Four | Failure to preserve and transfer the audit record. | § 21081(a)(2)(A); HAVA § 305 (now § 21085); Wis. Stat. §§ 7.23(1)(g), 7.24, 5.84(2); 52 U.S.C. § 20701 |

*Numbering note:* earlier summaries listed the counts in a different order. The filed complaint numbers them as shown above: recurrence is Count Three and preservation is Count Four.

### The clerk's defense

The clerk's sworn response denies every count. It says the electronic records "are not in Ashland County's possession, control or custody"; paper ballots, printed results tapes and a hand-entered tally spreadsheet were kept; and the response argues those records are enough. On the preservation count, it says the state copy rule is not the county's duty. These are the respondent's statements. The administrative law judge and the Commission will weigh them.

### Relief requested (what the complaint asks for)

This is **relief requested**, not relief ordered. Part V of the complaint asks the Commission to:
- find that a Title III violation occurred, and is proposed to occur again in the November 3, 2026 general election;
- issue a preservation order for the tabulator drives and election data;
- require a verified written answer saying who programmed the media, where each drive is, and whether it was cleared;
- order production of a complete electronic copy of the data on each drive, including cast vote records in a spreadsheet-readable format;
- order that, before the November 3, 2026 election, the county and its municipalities have the use of the EMS and reporting software, or equivalent means approved by the Commission, to read their tabulator media;
- require the county, its municipalities and the vendor to report on the system's configuration and confirm that it matches the configuration the Commission certified;
- grant such other relief as the Commission deems appropriate.

The complaint asked that the county have the **use** of the EMS and reporting software. It did not ask in those words that the county "buy" software, and it did not ask for a written retention policy for municipal clerks.

### What a voter can take from this

- Put your request to the clerk **in writing**, and keep the written answers with dates.
- File a **written, sworn and notarized** HAVA complaint with your state, using the [state links](Resources#file-in-your-state).
- Ask for a **hearing** if your state's process allows it.
- Report to the DOJ portal too. See [File Federally](Resources#file-federally).
- Watch the calendar. Deadlines matter.

### Why it matters

Certified hardware without the software needed to read its data means the system as deployed cannot read or produce its own audit record. That is the pattern to look for in any county. It does not depend on the brand of machine. The [Tabulator and Equipment Compliance](Resources#tabulator-and-equipment-compliance) section on the Resources page shows which parts of each major system create the cast vote records and what a county needs to read them.

---

**Next: [Resources](Resources)** (file in your state, file federally, copy-paste complaint language, equipment map, sources).

---

*Educational and informational only. Not legal advice. These pages report documented facts and dates and make no claim about anyone's intent. Where this guide says "violation," it states the legal position a complainant raises. Decisions belong to the agencies and courts.*

**Related:** [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) · [Resources](Resources)
