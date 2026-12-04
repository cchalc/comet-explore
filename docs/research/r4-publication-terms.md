# R4: Publication terms and TPC fair-use naming

> **Not legal advice; the owner decides.** This note gathers public facts for the E5
> go/no-go (#24). It does not make the decision. Ticket: #8. Parent map: #4.

## Summary

1. **Databricks terms.** The current Acceptable Use Policy (AUP) expressly permits benchmarking
   Databricks Services and publishing the results, except for Beta Services. Any disclosure must
   include all information needed to replicate the benchmark. The current Service Specific Terms
   and Master Cloud Services Agreement (MCSA) contain no benchmark clause. A 2023 version of the
   Service Specific Terms did contain one; I could only see it in a third-party-hosted copy, so
   it is unverified. Neither the AUP nor the current terms constrain naming.
2. **TPC naming.** TPC Policies Revision 6.20 §8.1.4 requires the prefix "Derived from" before
   every instance of the benchmark name in public material. It forbids any Primary or Optional
   Metric in derived work. §8.1.5 makes a specific disclaimer mandatory for all derived work. The
   TPC-H and TPC-DS disclaimer wording is recorded below. An older 2019 Quick Reference gives
   different wording, so the owner should confirm which text TPC treats as controlling.
3. **Vendoring TPC kits.** The TPC EULA v2.2 governs the TPC-provided software (dbgen, qgen and
   the TPC-DS equivalents). It restricts publishing performance results produced with that
   software, and it has redistribution conditions that include a mandatory legend. Copying TPC
   query text into a public repo is a separate question under §8.1.2, which grants copy rights
   only where the primary purpose is disseminating TPC material. I did not find a clear answer
   for query text.
4. **Employer disclosure.** The FTC Endorsement Guides require a material connection to be
   disclosed clearly and conspicuously where it might affect the weight of an endorsement. The
   Guides' Example 8 is about employees promoting their employer's product online. Whether a
   technical article is an "endorsement" in "advertising" is not settled by the sources I read.

## Sources

Access date for every source: 2026-12-03.

Verification levels: **[V]** checked byte-for-byte against the downloaded or extracted source
text. **[W]** quoted from a WebFetch result, which is a model summary, so the wording must be
checked against the page before publication. **[S]** search snippet only, not opened.

| ID | Source | URL | Version or date shown | Level |
| :-- | :-- | :-- | :-- | :-- |
| S1 | Databricks Acceptable Use Policy | https://www.databricks.com/legal/acceptable-use-policy | Last modified March 20, 2026 | V |
| S2 | Databricks Service Specific Terms | https://www.databricks.com/legal/service-specific-terms | Last Updated July 14, 2026 | V (no benchmark term found) |
| S3 | Databricks Master Cloud Services Agreement | https://www.databricks.com/legal/mcsa | Last Updated February 20, 2026 | V (no benchmark term found) |
| S4 | TPC Policies, Revision 6.20, §8 (PDF pp. 57-59 of 86) | https://www.tpc.org/TPC_Documents_Current_Versions/pdf/Policies_v6.20.0.pdf | Revision 6.20 | V |
| S5 | TPC End User License Agreement v2.2 | https://www.tpc.org/TPC_Documents_Current_Versions/txt/EULA_v2.2.0.txt | Version 2.2, no date in text | V |
| S6 | TPC Terms of Service, "Fair Use of TPC Benchmarks" | https://www.tpc.org/information/terms_of_service5.asp | Last Updated March 6, 2025 | W |
| S7 | TPC Fair Use Quick Reference | https://www.tpc.org/TPC_Documents_Current_Versions/pdf/Fair_Use_Quick_Reference_v1.0.0.pdf | v1.0.0 (PDF metadata 2019-06-05) | V |
| S8 | 16 CFR 255.1 and 255.5 (FTC Endorsement Guides), via Cornell LII | https://www.law.cornell.edu/cfr/text/16/255.5 and https://www.law.cornell.edu/cfr/text/16/255.1 | Edition date not shown | W |
| S9 | DuckDB documentation, benchmarks guide | https://duckdb.org/docs/2.0/guides/performance/benchmarks.html | Docs version 2.0 | W |
| S10 | Apache DataFusion benchmarks repository | https://github.com/apache/datafusion-benchmarks | No licence or date shown on the page | W |
| S11 | ClickHouse TPC-H disclaimer | (search result only) | Unknown | S |
| S12 | Older Databricks Service Specific Terms (April 14, 2023), third-party-hosted copy | (search result only; not linked, host not verified) | Dated April 14, 2023 | S |

The ClickHouse project's own README was not opened. The Spark project's disclaimer was not
checked.

## 1. Databricks terms

### 1.1 Acceptable Use Policy (S1), current

Verbatim [V]:

> You may perform benchmark tests (“Benchmark”) of the Databricks Services. Except with respect to
> Beta Services, you may disclose the results of the Benchmark. If you disclose, or cause the
> results of any Benchmark to be disclosed, you will include in such disclosure (i) all information
> necessary to replicate such Benchmark, and (ii) agree that we may perform and disclose the
> results of Benchmarks of your products or services included in such disclosure, irrespective of
> any restrictions on Benchmarks in the terms governing your products or services.

Other AUP clauses that bear on this work [V]:

- Restriction on substitutes: "develop or offer a service, product, feature, functionality, or
  interface that substitutes for, replicates, replaces or circumvents any Databricks Services, or
  portion thereof, including through reverse engineering, intermediation, or use of outputs of
  Databricks Services;"
- AI outputs: "except as expressly authorized under the Agreement, (a) use outputs of Databricks AI
  services to create or improve AI systems"

### 1.2 Service Specific Terms and MCSA, current

- Service Specific Terms (S2, Last Updated July 14, 2026) [V]: no benchmark clause. Its sections
  are General Terms (definitions, SLAs) and Artificial Intelligence in Databricks Services
  (GenAI indemnity, IP, AI commitments).
- MCSA (S3, Last Updated February 20, 2026) [V]: no benchmark, performance-testing or publication
  clause. The closest is the Confidentiality section, which covers "the terms of the Agreement"
  (per WebFetch of §11.7 [W]). That governs a customer's own contract, not a public article.

### 1.3 Older Service Specific Terms, April 14, 2023 (S12) [S]

A search result from a third-party-hosted copy quotes the 2023 Service Specific Terms as saying:
"You may perform benchmarks or comparative tests or evaluations … of the Platform Services and
may disclose the results … other than for Beta Services." It adds the same replication
requirement and reciprocal right now in the AUP. I did not verify this copy against
databricks.com. Whether it binds the publishing account depends on the version incorporated into
that account's signed agreement, which is not public.

### 1.4 Implications (facts, not a ruling)

- **Methodology.** Any disclosed Databricks benchmark must include "all information necessary to
  replicate" it. That points to publishing configuration, versions, data, and code. A repo link
  alone may not be enough on its face; "all information necessary" is not defined in the AUP.
- **Beta.** The disclosure right excludes Beta Services. Which features in the comparison are
  Beta needs checking per feature before any disclosure.
- **Naming.** No Databricks term restricts naming a product, or a comparison, in published
  results. The TPC rules below are the naming constraint.
- **Reciprocity.** By disclosing, the author accepts that Databricks may benchmark and publish
  results for the author's own products included in the disclosure.
- **Reverse engineering.** On its face the restriction above targets building a substitute
  service, not benchmarking. Code that reproduces Databricks internals to build a substitute would
  be the concern. This is a point to watch if the repo starts to replicate fallback or execution
  internals.

## 2. TPC Fair Use Policy and kits

### 2.1 Derived-work naming (S4 §8.1.4) [V]

> If a party wishes to use the TPC Benchmark Standard name in public material to describe work
> that is derived from TPC material, the prefix “Derived from” must appear before all instances of
> the TPC Benchmark Standard name, e.g. “Derived from TPC-DS Query 82”. The derived work must be a
> subset or clearly be different from the TPC Benchmark Standard. If the derived work is judged to
> be too similar to the TPC Benchmark Standard, it will be subject to the TPC Fair Use rules
> (Policies § 8.2) For this reason, parties wishing to use the TPC Benchmark Standard name in
> relation to derived work must secure the TPC’s written permission.
>
> The use of any Primary Metric or Optional Metric of a TPC Benchmark Standard in a work that is
> derived from TPC material is not allowed.

Note: the sentence on written permission follows the "too similar" condition, but it is written as
a general requirement. Read it as ambiguous and ask TPC.

### 2.2 Mandatory disclaimer (S4 §8.1.5) [V]

> All work derived from TPC Benchmark Standards must have the following disclaimer:
>
> This workload is derived from the <TPC Benchmark Standard name> Benchmark and is not comparable
> to published <TPC Benchmark Standard name> Benchmark results, as this implementation does not
> comply with all requirements of the <TPC Benchmark Standard name> Benchmark.

The TPC's example for TPC-E is: "This workload is derived from the TPC-E Benchmark and is not
comparable to published TPC-E Benchmark results, as this implementation does not comply with all
requirements of the TPC-E Benchmark".

### 2.3 Fair-use rules for claims (S4 §8.2) [V]

- Preamble: "When TPC Benchmark Results are used in Public Information, the use is expected to
  adhere to basic standards of fidelity, candor, and due diligence..." Those standards are
  described as fidelity, candor, due diligence and legibility.
- §8.2.1.1 to 8.2.1.3: claims must be truthful, must include "sufficient qualifications and
  context to be unambiguous and verifiable", and must be verifiable "using publicly available
  information".
- §8.2.1.4: claims referencing a TPC result must include an "as of" date and the TPC URL for that
  result. These rules are written for TPC Benchmark Results. Their application to derived work
  is unclear.
- §8.2.1.6 [V]: the disallowed comparisons include "Non-TPC Benchmark result(s) published without
  TPC Price/Performance metrics in a comparison or claim related to Price or Price/Performance."
  §8.2.1.7 [V]: "Any implementations that are expressly declared as non-comparable in the Policies,
  the Benchmark Class … or the Benchmark Standards cannot be publicly compared."
- §8.2.1.8.2: "Claims that combine TPC-related information with information that does not come
  from a TPC Benchmark Result must clearly identify which information is not from a TPC Benchmark
  Result."
- §8.3.2 and 8.3.3 (for non-TPC benchmark standards): "All deviations from the TPC Benchmark
  Standard in question must be explicitly noted." and "Results based on a non-TPC Benchmark must
  be clearly identified as not being comparable to an official TPC Benchmark Result."

Preamble line on dissemination (§8.2): "if you want to use the TPC name, you are requested to
follow this policy. Otherwise, do not mention or imply the TPC."

### 2.4 The 2019 Quick Reference gives different wording (S7) [V]

The Quick Reference v1.0.0 (2019) gives the derived-work naming example "Performance of Query
derived from TPC-DS Query 14". Its disclaimer template is:

> “The <name of derived work> is derived from the <TPC Benchmark name> and as such is not
> comparable to published <TPC Benchmark name> results, as the <name of derived work> results do
> not comply with the <TPC Benchmark name> Specification.”

This differs from Revision 6.20 §8.1.5. I did not find a statement in either source saying which
controls. Rev 6.20 is the later and more formal text, so I treat it as the working reference, and
the owner should confirm with TPC before publishing.

### 2.5 TPC EULA for dbgen, qgen and the TPC-DS tools (S5, S4 §8.1.3) [V]

Policies §8.1.3: "All parties wishing to use TPC-Provided Software must adhere to the TPC Copyright
policies (Policies § 8.1.1) and the terms and conditions of the End User License Agreement
(EULA)." The cross-reference to §8.1.1 looks like a typo, since §8.1.1 is the trademark clause.

Public disclosure, EULA §4c [V]:

> c. Public Disclosure: You may not publicly disclose any performance results produced while using
> the Software except in the following circumstances: (1) as part of a TPC Benchmark Result. …
> (2) as part of an academic or research effort that does not imply or state a marketing position
> (3) any other use of the Software, provided that any performance results must be clearly
> identified as not being comparable to TPC Benchmark Results unless specifically authorized by TPC.

Redistribution, EULA §9 [V]:

> 9. Limited Grants of Sublicense. You may distribute the Software as provided or as modified as
> permitted under clause 4 b. of this Agreement, provided You comply with all of the terms of this
> Agreement and the following conditions:
>
> a. If You distribute any portion of the Software in its original form You may do so only under
> this Agreement by including a complete copy of this Agreement with Your distribution, and if You
> distribute the Software in modified form, You may only do so under a license that at a minimum
> provides all of the protections and conditions of use contained within this Agreement;
>
> b. You must include on each copy of the Software that You distribute the following legend in all
> caps, at the top of the label and license, and in a font not less than 12 point and no less
> prominent than any other printing: "THE TPC SOFTWARE IS AVAILABLE WITHOUT CHARGE FROM TPC.";
>
> c. You must retain all copyright, patent, trademark, and attribution notices that are present in
> the Software; and
>
> d. You may not charge a fee for the distribution of this Software, including any modifications
> permitted under clause 4.b.

The EULA also says "You may only use the Software on computer systems under Your direct control."
[V, partly by grep]. It says the Software is licensed "restricted, non-exclusive, revocable" [W].

Notes for vendoring:

- §4c(3) is the clause that reaches results produced with the TPC software. Whether data
  generation or query generation counts as "performance results produced while using the Software"
  is a question for the owner and possibly counsel. The safe path is to label any timed result as
  not comparable under §4c(3) and §8.1.5.
- The EULA is written for the Software, not for query text. Whether the query text in a public repo
  is covered by the copy rules (§8.1.2) is open. §8.1.2 grants copy rights only where "the primary
  purpose is disseminating TPC material" and requires the TPC notice. A repo that runs the queries
  is probably not that purpose, so I did not find support for vendoring the text freely.
- Option that avoids vendoring: a script that asks the user to fetch the TPC kits under the EULA,
  then generates data and queries locally. Nothing from the kits is committed.

### 2.6 How other projects word it (S9, S10, S11) [W/S]

- **DuckDB (S9, docs 2.0) [W].** "Note that the benchmark results presented in this guide do not
  constitute official TPC or LDBC benchmark results." It says the guide "merely use[s] the datasets
  of and some queries provided by the TPC-H and the LDBC BI benchmark frameworks," and that it
  "omit[s] other parts of the workloads such as updates." It does not use the "Derived from"
  prefix.
- **Apache DataFusion (S10) [W].** The README quotes the naming rule as "you will see the term
  'derived from TPC-H' or 'derived from TPC-DS'." It also says "Only members of the TPC consortium
  are allowed to publish TPC benchmark results," and "Any comparison between official TPC Results
  with non-TPC workloads is prohibited by the TPC." It says the project runs individual queries and
  records timings, not a full TPC benchmark. The exact disclaimer sentence was not captured.
- **ClickHouse (S11) [S].** A search result gives "The ClickHouse benchmark is derived from the
  TPC-H Benchmark and as such is not comparable to published TPC-H Benchmark results." Not verified
  against the project's README.
- **Apache Spark.** Not checked. This is a gap.

## 3. Disclosure wording for an employee-author

### 3.1 FTC Endorsement Guides (S8) [W]

- §255.5(a): "When there exists a connection between the endorser and the seller of the advertised
  product that might materially affect the weight or credibility of the endorsement, and that
  connection is not reasonably expected by the audience, such connection must be disclosed clearly
  and conspicuously."
- §255.5(a): "A disclosure of a material connection does not require the complete details of the
  connection, but it must clearly communicate the nature of the connection sufficiently for
  consumers to evaluate its significance."
- §255.5 Example 8 (online community; employee posting about the employer's product): "Knowledge of
  this poster's employment likely would affect the weight or credibility of the endorsements."
  "Therefore, the poster should clearly and conspicuously disclose their relationship to the
  manufacturer." It adds that the same disclosure requirement applies to employees' own reviews on
  review platforms.
- §255.1(a): "Endorsements must reflect the honest opinions, findings, beliefs, or experience of
  the endorser."
- §255.1(d): "Advertisers are subject to liability for misleading or unsubstantiated statements
  made through endorsements." This includes "failing to disclose unexpected material connections
  between themselves and their endorsers."

Applicability is uncertain. The Guides cover endorsements in advertising. A technical article about
an open-source engine may not be advertising. Example 8 is the closest analogue, and it is about
promoting the employer's product. Whether this article counts is a legal question for the owner.

### 3.2 Disclosure options (options, not decisions)

- **Option A, short, at the top:** "Disclosure: the author is employed by Databricks, which sells
  products compared in this article. The results are the author's own tests on public software and
  are not official Databricks benchmark results."
- **Option B, in the methodology section:** name the employer, the Databricks product and version
  compared, the Comet version, the hardware, the data-generation method, and the repo link. Add
  that the author does not speak for Databricks. This also covers the AUP replication requirement
  if Databricks numbers are published.
- A and B can be combined.

## 4. Proposed naming and disclaimer (options, not decisions)

- **Naming options.**
  - N1: "Derived from TPC-H Query 1" for query-level titles, matching the §8.1.4 example form.
  - N2: "a workload derived from TPC-H". Put "Derived from" before every instance of the name.
    Avoid "TPC-H-derived" as a bare compound, since the policy text does not use it.
  - N3: Avoid "TPC-H benchmark", "TPC-H score", "QphH", and any Primary or Optional Metric.
    Report per-query wall-clock times instead.
- **Disclaimer option D1 (the Revision 6.20 §8.1.5 text, with TPC-H filled in):** "This workload is
  derived from the TPC-H Benchmark and is not comparable to published TPC-H Benchmark results, as
  this implementation does not comply with all requirements of the TPC-H Benchmark." The same
  template works for TPC-DS.
- **Disclaimer option D2 (the 2019 Quick Reference template):** the wording in §2.4. Use only if
  TPC confirms it, since it differs from D1.
- **Deviations.** Also list the deviations from the spec (for example, no updates in the workload,
  Parquet data, and only some queries), following §8.3.2. This is a good-practice addition, not
  a stated requirement for derived work.

## 5. Open points for the owner at E5 (#24)

1. **Which Databricks terms bind the publishing account?** Current AUP (March 20, 2026) permits
   disclosure with replication information. The 2023 Service Specific Terms had a similar clause,
   which may or may not apply. The owner should confirm the account's signed version.
2. **Publish Databricks numbers at all?** If yes, the AUP requires enough information to replicate.
   Any Beta feature must be excluded from disclosure.
3. **Derived or too similar?** §8.1.4 says a derived work too similar to the standard goes under
   Fair Use rules and needs written TPC permission. The owner should decide whether the workload
   is clearly different. If not, ask TPC.
4. **Which disclaimer text?** Rev 6.20 §8.1.5 (recommended here) or the 2019 Quick Reference
   wording. Confirm with TPC.
5. **Vendoring query text.** Does a public repo that contains TPC query text fall under §8.1.2
   copy rights? The default recommendation here is to fetch at run time, not to commit text.
6. **EULA §4c(3).** Decide whether any timed result counts as produced "while using the Software".
   The conservative choice is to label all timed results as not comparable.
7. **Employer disclosure.** Choose Option A, B, or both, and decide where the disclosure sits.
   Whether the FTC Guides apply to a technical article is a question for counsel.
8. **Reverse-engineering scope.** Keep the repo's work to benchmarking and public behaviour, not
   replicating Databricks internals, given the AUP restriction in §1.1.
9. **Not checked.** Spark's disclaimer. Apache Comet's own licence and trademark rules. Internal
   Databricks policy on employee publications (out of scope under the public-only rule).

## Confidence and caveats

- The governing clauses in §1.1, §2.1, §2.2, §2.5, and §2.4 were checked against the downloaded or
  extracted source text [V].
- The FTC, DuckDB and DataFusion quotes are from WebFetch summaries [W]. Check them against the
  pages before publishing.
- The ClickHouse and 2023 Databricks SST quotes are from search snippets only [S].
- This note does not interpret the TPC policies for a specific workload. That is for the owner
  and TPC.
