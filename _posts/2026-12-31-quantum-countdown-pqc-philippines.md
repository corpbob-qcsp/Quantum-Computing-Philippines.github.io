---
layout: post
title: "The Quantum Countdown: A Year-End Reminder for the Philippines"
date: 2026-12-31 12:00:00 +0800
author: rj
image: assets/images/2026-12-31-quantum-countdown/hero.png
card_image: assets/images/2026-12-31-quantum-countdown/card.png
description: "NIST has moved up the retirement of widely used cryptography. What that means for the Philippines, and what to do in 2027."
excerpt: "NIST has moved up the retirement of widely used cryptography. What that means for the Philippines, and what to do in 2027."
categories: Cryptography
comments: false
---

<style>
/* keep the drop cap on the opening paragraph, not on the feature label */
article.article-post::first-letter { float: none; font-size: inherit; line-height: inherit; vertical-align: baseline; margin: 0; }
article.article-post > p:first-of-type::first-letter { float: left; font-size: 5em; line-height: 1; margin: 0 0.2em 0 0; }
</style>
<div class="text-muted mb-4"><em>Year-End Feature · December 31, 2026</em></div>

As Filipinos prepared for New Year's Eve, the U.S. National Institute of Standards and Technology (NIST) moved up the retirement of the cryptography that protects much of what we do online. It gave two reasons: continued progress toward a quantum computer that can break that cryptography, and recent cryptanalytic advances disclosed by U.S. frontier artificial intelligence (AI) laboratories <a href="#ref-1">[1]</a>.

In a notice dated December 30, NIST deprecated elliptic curves smaller than 384 bits, including the widely used P-256 and Ed25519, and set December 31, 2027 as the last day for their general use. RSA and the larger curves will be deprecated after 2028, and NIST plans to disallow them generally after 2032 <a href="#ref-1">[1]</a>. Five U.S. agencies issued a joint statement with the same date, urging a faster move to post-quantum cryptography (PQC), which is designed to withstand attacks by quantum computers <a href="#ref-2">[2]</a>.

These are American rules, but the problem behind them reaches us too. Data breaches hit Philippine organizations in 2026, government agencies among them <a href="#ref-3">[3]</a>, <a href="#ref-4">[4]</a>, and information such as a birth date or a medical history can stay sensitive long after the encryption protecting it is retired.

## Philippine breaches in 2026

Viettel's threat intelligence reports counted 255 data breach cases and about 335 million leaked records in the Philippines in the first half of the year <a href="#ref-3">[3]</a>, followed by 83 incidents and more than 85.9 million records in the third quarter. Government accounted for 41% of the third-quarter incidents. The same vendor tracked more than 28.3 million compromised credentials in nine months, compared with 9.74 million in all of 2025 <a href="#ref-4">[4]</a>. One vendor's count isn't a national total, and a leaked record isn't the same as a person affected; even so, its credential count for nine months was nearly three times the figure for all of last year.

In November, data attributed to more than 20 government agencies and institutions appeared on hacker forums <a href="#ref-5">[5]</a>. Separately, the National Privacy Commission (NPC) issued show cause orders to 11 agencies over full breach reports it had not received. By December 10 it had withdrawn six of those orders, and it apologized to the Department of Information and Communications Technology (DICT), whose report was already on file when the order went out. Five agencies still owed full reports on that date, and the Commission's assessment of the incidents continued despite the withdrawals <a href="#ref-6">[6]</a>.

Two espionage cases involved organizations whose information can stay sensitive for years. In October, CrowdStrike reported that VAPOR PANDA, a China-linked group using an agentic AI framework called ARTEX, had compromised telecommunications providers in the United States, Belgium, and the Philippines <a href="#ref-7">[7]</a>. The local providers weren't named, and the coverage didn't say whether subscriber data was exposed <a href="#ref-8">[8]</a>.

In December, researchers at Apiiro described a China-linked operation in which the Philippine Coast Guard received more commands than any other identified victim: 3,696 over a year. The operators were looking for files that included West Philippine Sea deployment records, although Apiiro couldn't determine which documents they obtained. It assessed, without claiming proof, that the operation was run from mainland China <a href="#ref-9">[9]</a>.

## Why stolen data and quantum computing belong together

None of the reports above attributes an incident to a quantum computer, and PQC wouldn't have stopped a login with a stolen password, which Viettel's country manager described as "one of the cheapest ways into a company's network" <a href="#ref-4">[4]</a>.

The link is time. "Adversaries are already collecting encrypted information to decrypt once the capabilities become available," the U.S. National Security Agency said in a December 2 release <a href="#ref-10">[10]</a>. This is known as *harvest now, decrypt later*, and an intruder inside a telecommunications network would be well placed to do it. You can change a stolen password tomorrow morning; you can't do the same with a birth date, a medical history, or a fingerprint.

Cryptographer Michele Mosca offers a simple test: if X + Y \> Z, then worry <a href="#ref-11">[11]</a>. X is how long the data must stay secret, Y is how long the migration will take, and Z is how long the current cryptography will hold. Suppose a hospital must protect a record for 15 years and needs five years to migrate. It needs cryptography that will hold for 20 years, and NIST's planned cutoff for RSA is only six years away.

Digital signatures have a different problem. Someone who breaks a signature scheme can forge certificates, software updates, and signed documents from that day onward, so the systems that depend on signatures have to be migrated before the break happens.

## Progress in post-quantum cryptography

The replacements are ready for use. In August 2024, NIST published ML-KEM (FIPS 203) for establishing keys, along with ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) for digital signatures <a href="#ref-12">[12]</a>, <a href="#ref-13">[13]</a>. It is still standardizing two more: the Falcon signature scheme, and HQC, a key-encapsulation mechanism selected in 2025 <a href="#ref-13">[13]</a>.

The estimated cost of breaking the old algorithms, meanwhile, has fallen. In 2019, Craig Gidney and a co-author estimated that factoring a 2048-bit RSA integer would take 20 million noisy qubits. His 2025 estimate is fewer than a million, running for less than a week, and it keeps the same assumptions about the hardware; the savings came from better algorithms and error correction <a href="#ref-14">[14]</a>. This is an estimate and not a demonstration, but the target is smaller than it used to be.

AI is now part of the picture as well. On December 2, U.S. agencies disclosed that American AI companies had made discoveries affecting some of the cryptography in use, although they saw no immediate and widespread threat <a href="#ref-15">[15]</a>. The announcement followed a false rumor that an AI laboratory had cracked RSA-2048. Bobby O. Corpus, Jr., president of the Quantum Computing Society of the Philippines (QCSP), and David Earl Robles, MBA, a QCSP member and cryptography engineer based in Germany, explained to Filipino readers what had happened: Anthropic had disclosed a quantum algorithm against lattice-based cryptography, the family behind ML-KEM and ML-DSA, and it was far too expensive to run <a href="#ref-5">[5]</a>. NIST reviewed that research and said it remained confident in its PQC standards <a href="#ref-16">[16]</a>.

In the same commentary, Corpus and Robles point out that the fix already exists, that NIST has standardized it, and that it ships today in ordinary browsers and in OpenSSL. They recommend building *crypto agility*, which means being able to swap an algorithm through a configuration change instead of a rebuild that takes years <a href="#ref-5">[5]</a>.

The December 30 joint statement sets an order of priority. It names DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable, and says they should be mitigated immediately. Elliptic curves such as P-256 and Ed25519 come next <a href="#ref-2">[2]</a>.

## Where the Philippines stands

QCSP has measured part of the local picture. On November 28 and 30, the society tested 114 internet-facing endpoints of 68 Philippine organizations to see whether they would negotiate hybrid post-quantum key exchange, which combines a classical and a post-quantum algorithm and stays secure as long as one of them holds <a href="#ref-17">[17]</a>.

| Endpoints tested                  | Negotiated hybrid key exchange | Share |
|-----------------------------------|:------------------------------:|:-----:|
| Public websites                   |            53 of 66            |  80%  |
| Login portals                     |            28 of 48            |  58%  |
| Government login portals (subset) |            4 of 12             |  33%  |
| Behind a managed edge platform    |            70 of 70            | 100%  |
| All other endpoints               |            11 of 44            |  25%  |

*Source: QCSP white paper <a href="#ref-17">[17]</a>. The sample was purposive, so the rates describe these endpoints and not the whole country.*

Every endpoint behind a managed edge platform passed, compared with a quarter of the rest, so much of the readiness in this sample comes from the provider and not from the organization itself. Login portals also trailed public websites, and those are the pages where people type their passwords. No endpoint used a post-quantum certificate, but the authors note that this is true of browser-trusted certificates everywhere <a href="#ref-17">[17]</a>.

On December 14, the Department of Energy (DOE) advised energy stakeholders to inventory their cryptography, record it in a Cryptographic Bill of Materials, and prepare for a proposed migration period in 2027–2028. The advisory isn't mandatory, and it cites NIST's earlier milestones of 2030 and 2035 <a href="#ref-18">[18]</a>, which NIST has since replaced <a href="#ref-1">[1]</a>. NIST's new date for the smaller elliptic curves, December 31, 2027, falls inside the DOE's proposed window.

NIST's schedule has no legal force here. However, QCSP expects similar requirements to reach Philippine organizations through international partners, contracts, and compliance audits <a href="#ref-19">[19]</a>.

## What to do in 2027

1.  Take care of the basics. Use phishing-resistant multifactor authentication, patch internet-facing systems, and revoke leaked credentials. PQC can't protect an account that an intruder already controls.

2.  Assign one person to own the migration.

3.  List where you use RSA, Diffie-Hellman, and elliptic curves, including certificates, VPNs, applications, firmware, backups, and vendor products.

4.  Migrate the data that must stay secret the longest first, together with your root keys.

5.  Turn on hybrid key exchange, starting with login pages and APIs. Endpoints limited to TLS 1.2 can't support it and need an upgrade <a href="#ref-17">[17]</a>.

6.  Ask suppliers for their PQC roadmap, and write replaceable algorithms into your contracts.

7.  Stop collecting personal data you don't need, and you'll have less to protect.

A record that must stay secret until 2040 has to outlast NIST's planned cutoff for RSA by about eight years <a href="#ref-1">[1]</a>. If RSA still protects that record today, it already fails Mosca's test <a href="#ref-11">[11]</a>. The standards for replacing RSA have been available since 2024 <a href="#ref-12">[12]</a>.

Manigong Bagong Taon!

## References

<style>
.article-post a[id^="ref-"] { scroll-margin-top: 90px; }
.pqc-refs { font-size: 0.85rem; overflow-wrap: anywhere; }
</style>
<div class="pqc-refs" markdown="1">

<a id="ref-1"></a>\[1\] National Institute of Standards and Technology, "Accelerating Cryptographic Algorithm Transition Timelines," *NIST Computer Security Resource Center*, Dec. 30, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition>

<a id="ref-2"></a>\[2\] Office of the Director of National Intelligence et al., "USG Follow-Up Joint Statement on Post Quantum Cryptography," *NIST*, Dec. 30, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography>

<a id="ref-3"></a>\[3\] B. Rilloraza, "Over 335M records breached as cyber attacks rise in the Philippines in H1 2026," *Technobaboy*, Aug. 29, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://www.technobaboy.com/2026/08/29/over-335m-records-breached-as-cyber-attacks-rise-in-the-philippines-in-h1-2026/>

<a id="ref-4"></a>\[4\] J. G. Amor, "PH cyber threats intensify in Q3," *The Manila Times*, Nov. 22, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://www.manilatimes.net/2026/11/22/business/sunday-business-it/ph-cyber-threats-intensify-in-q3/2475428>

<a id="ref-5"></a>\[5\] E. Robles and B. Corpus, "What a turbulent week in cryptography means for the Philippines," *Back End News*, Dec. 4, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://backendnews.net/what-a-turbulent-week-in-cryptography-means-for-the-philippines/>

<a id="ref-6"></a>\[6\] National Privacy Commission, "NPC Provides Update on the Assessment of Reported Personal Data Breaches Involving Government Agencies," *National Privacy Commission*, Dec. 10, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://privacy.gov.ph/npc-provides-update-on-the-assessment-of-reported-personal-data-breaches-involving-government-agencies/>

<a id="ref-7"></a>\[7\] CrowdStrike Counter Adversary Operations, "VAPOR PANDA Uses AI-Driven ARTEX to Scale a Global Espionage Campaign," *CrowdStrike Blog*, Oct. 29, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/>

<a id="ref-8"></a>\[8\] Newsbytes.PH, "China-linked hackers breach PH telcos in AI-driven espionage campaign," *Newsbytes.PH*, Dec. 12, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://newsbytes.ph/2026/12/12/china-linked-hackers-breach-ph-telcos-in-ai-driven-espionage-campaign/>

<a id="ref-9"></a>\[9\] Y. T. Chua, "Philippine Coast Guard prime target of China-linked cyberespionage ops," *Philstar.com*, Dec. 14, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://www.philstar.com/headlines/2026/12/14/2576788/philippine-coast-guard-prime-target-china-linked-cyberespionage-ops>

<a id="ref-10"></a>\[10\] National Security Agency, "NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems," *National Security Agency*, Dec. 2, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>

<a id="ref-11"></a>\[11\] M. Mosca, "Cybersecurity in an era with quantum computers: will we be ready?" *SecTor 2016 presentation*, Oct. 19, 2016. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://archives.sector.ca/presentations16/Mosca%20SecTor2016.pdf>

<a id="ref-12"></a>\[12\] D. Moody, R. Perlner, A. Regenscheid, A. Robinson, and D. Cooper, "Transition to Post-Quantum Cryptography Standards," *NIST IR 8547*, Oct. 27, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://csrc.nist.gov/pubs/ir/8547/final>

<a id="ref-13"></a>\[13\] National Institute of Standards and Technology, "Post-Quantum Cryptography," *NIST Computer Security Resource Center*, Dec. 14, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://csrc.nist.gov/projects/post-quantum-cryptography>

<a id="ref-14"></a>\[14\] C. Gidney, "How to factor 2048 bit RSA integers with less than a million noisy qubits," *arXiv:2505.15917*, May 21, 2025. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://arxiv.org/abs/2505.15917>

<a id="ref-15"></a>\[15\] Office of the National Cyber Director, National Security Agency, and Cybersecurity and Infrastructure Security Agency, "Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities," *CISA*, Dec. 2, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities>

<a id="ref-16"></a>\[16\] National Institute of Standards and Technology, "NIST Statement on Implications of Recent Research on Cryptographic Security," *NIST*, Dec. 3, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security>

<a id="ref-17"></a>\[17\] E. Robles and B. Corpus, "Towards Stronger and More Agile Cryptosystems: Hybrid post-quantum TLS key-exchange adoption on Philippine internet-facing web endpoints," *QCSP White Paper*, Nov. 28, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://www.qcsp.ph/whitepaper-agile-cryptosystems-2026.html>

<a id="ref-18"></a>\[18\] Department of Energy, "Advisory on the Preparation for the Adoption of Post-Quantum Cryptography in the Energy Sector," *Department of Energy, Philippines*, Dec. 14, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://d24qbtp4vooyzi.cloudfront.net/api/media/file/Advisory%20on%20the%20Preparation%20for%20the%20Adoption%20of%20Post-Quantum%20Cryptography%20in%20the%20Energy%20Sector.pdf?prefix=dev%2Fmedia>

<a id="ref-19"></a>\[19\] R. R. Reyes, "QCSP urges PHL firms, government to prepare for quantum-era cyber threats," *BusinessMirror*, Dec. 26, 2026. Accessed: Dec. 31, 2026. \[Online\]. Available: <https://businessmirror.com.ph/2026/12/26/qcsp-urges-phl-firms-government-to-prepare-for-quantum-era-cyber-threats/>

</div>
