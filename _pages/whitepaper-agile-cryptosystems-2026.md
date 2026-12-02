---
title: "Towards Stronger and More Agile Cryptosystems"
subtitle: "QCSP White Paper · 28 November 2026 · Public edition"
permalink: "/whitepaper-agile-cryptosystems-2026.html"
---

<style>
.wp-hero { display: flex; gap: 1.6rem; align-items: flex-start; margin: 0.5rem 0 1.5rem; }
.wp-cover { flex: 0 0 210px; }
.wp-cover img { width: 100%; border: 1px solid #ddd; border-radius: 4px; box-shadow: 0 2px 8px rgba(0,0,0,0.12); }
.wp-info { flex: 1; min-width: 0; }
.wp-info p { margin-bottom: 0.7rem; }
.wp-actions { display: flex; flex-wrap: wrap; gap: 0.6rem; margin-top: 1rem; }
.wp-stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.8rem; margin: 1.5rem 0; }
.wp-stat { border: 1px solid #ece8f2; border-top: 4px solid #6534a0; border-radius: 6px; padding: 0.9rem 0.6rem; text-align: center; background: #fff; }
.wp-stat .num { font-size: 1.8rem; font-weight: 800; line-height: 1.1; color: #6534a0; }
.wp-stat .lbl { font-size: 0.85rem; color: #555; margin-top: 0.3rem; }
.wp-stat .ci { font-size: 0.72rem; color: #888; margin-top: 0.2rem; }
@media (max-width: 767px) {
  .wp-hero { flex-direction: column; align-items: center; }
  .wp-cover { flex: none; width: 200px; }
  .wp-stats { grid-template-columns: repeat(2, 1fr); }
}
</style>

<div class="wp-hero">
  <div class="wp-cover">
    <a href="{{site.baseurl}}/assets/papers/QCSP-Whitepaper-Towards-Stronger-and-More-Agile-Cryptosystems-2026-public.pdf"><img src="{{site.baseurl}}/assets/images/whitepaper-agile-cryptosystems-2026/cover.jpg" alt="Cover of the QCSP white paper Towards Stronger and More Agile Cryptosystems"></a>
  </div>
  <div class="wp-info">
    <p><strong>Hybrid post-quantum TLS key-exchange adoption on Philippine internet-facing web endpoints: a passive measurement of 114 public and login endpoints.</strong></p>
    <p>By <a href="{{site.baseurl}}/people/earl-robles.html">Earl Robles</a> and <a href="{{site.baseurl}}/people/bobby-corpus.html">Bobby Corpus</a>, Quantum Computing Society of the Philippines (QCSP).</p>
    <p class="text-muted small">15 pages &middot; PDF, 275 KB &middot; Public edition. Earl Robles contributed in a personal capacity. The report does not represent the views of any author's employer and uses only public measurements and published standards.</p>
    <div class="wp-actions">
      <a class="btn btn-dark" href="{{site.baseurl}}/assets/papers/QCSP-Whitepaper-Towards-Stronger-and-More-Agile-Cryptosystems-2026-public.pdf" download>Download the PDF</a>
      <a class="btn btn-outline-dark" href="{{site.baseurl}}/publications.html">All publications</a>
    </div>
  </div>
</div>

### Summary

Today's public-key cryptography can fail in two ways. The familiar one is a cryptographically relevant quantum computer. The less discussed one is a new classical algorithm for factoring or discrete logarithms, found by researchers or, increasingly plausibly, with the help of AI systems. Either way, encrypted traffic recorded today could be decrypted later (*harvest now, decrypt later*).

The defence against both is already standardized and widely deployed: **hybrid post-quantum key exchange** (X25519MLKEM768). It stays secure as long as either its classical half or its post-quantum half holds.

QCSP measured whether **114 internet-facing web endpoints of 68 Philippine organizations** negotiate it: 48 login portals, where customers and citizens authenticate and transact, and 66 public websites. Each measurement is a completed, browser-equivalent TLS handshake, run on 28 November 2026 and repeated on 30 November 2026.

<div class="wp-stats">
  <div class="wp-stat"><div class="num">80%</div><div class="lbl">of public websites negotiated hybrid PQ key exchange</div><div class="ci">53 of 66 &middot; 95% CI 69&ndash;88%</div></div>
  <div class="wp-stat"><div class="num">58%</div><div class="lbl">of login portals negotiated hybrid PQ key exchange</div><div class="ci">28 of 48 &middot; 95% CI 44&ndash;71%</div></div>
  <div class="wp-stat"><div class="num">4 of 12</div><div class="lbl">government login portals negotiated hybrid PQ key exchange</div><div class="ci">95% CI 14&ndash;61%</div></div>
  <div class="wp-stat"><div class="num">100%</div><div class="lbl">of endpoints behind a managed edge platform negotiated it</div><div class="ci">vs 25% of others</div></div>
</div>

### Key Findings

1. **Delivery architecture is the strongest correlate.** Every endpoint served through a detected managed edge platform (CDN or edge security service) negotiated hybrid key exchange (70 of 70), compared with 11 of 44 (25%) of the others. The headline percentages largely reflect edge-platform adoption, not organizations' own cryptographic maturity.
2. **The login gap follows the same pattern.** Public websites negotiated hybrid key exchange more often than login portals. 70% of public websites but only 50% of login portals were served through a detected edge platform.
3. **Nine organizations negotiated hybrid key exchange on their public website but not on at least one login portal;** only one showed the reverse.
4. **Government login portals were the lowest group:** 4 of 12, and 3 negotiate only TLS 1.2, which cannot carry hybrid key exchange.
5. **Results were stable.** None of 108 hostnames changed status between the two measurement dates.
6. **No post-quantum certificates, anywhere yet.** All endpoints authenticate with RSA or ECDSA. This reflects the global state of browser-trusted PKI, not a Philippine deficiency, but it is the next migration every organization must plan.

### What to Do

For most organizations the first step is a configuration change or a library upgrade, not a multi-year programme. The paper recommends that organizations:

- enable hybrid key exchange on login and API endpoints first;
- retire TLS 1.2-only endpoints;
- build a cryptographic inventory and design for algorithm agility;
- prepare a "broken algorithm" playbook, and write cryptographic requirements into procurement; and
- measure continuously, and inventory managed edge services and origin connections separately.

It also makes recommendations for regulators and sector bodies, and closes with **four questions for boards and executives to ask their CIO or CISO**.

### Check Your Own Endpoint

Any administrator with OpenSSL 3.5 or later can run the same check in seconds:

```
openssl s_client -connect example.com:443 -groups X25519MLKEM768 </dev/null
```

If the output contains `Negotiated TLS1.3 group: X25519MLKEM768`, the endpoint supports hybrid post-quantum key exchange. If the handshake fails, it does not.

### What This Paper Does Not Measure

The paper measures one specific, observable capability of tested web endpoints. It is **not** an assessment of any organization's overall post-quantum readiness, and it does not cover mobile apps, APIs, VPNs, email, or internal systems. The sample is purposive, not random, so the rates describe this sample and do not estimate national prevalence. Please read the Scope and Limitations sections of the PDF before citing the figures.

### Public and Full Editions

In the public edition, all organizations (government and private) are anonymized and reported by sector, and individual hostnames are withheld. A full, non-redacted edition that names each organization is available on request. Organizations may also request their own detailed results or submit corrections. Please [contact QCSP]({{site.baseurl}}/contact.html).

### How to Cite

Robles, E. and Corpus, B. (2026). *Towards Stronger and More Agile Cryptosystems: Hybrid post-quantum TLS key-exchange adoption on Philippine internet-facing web endpoints.* QCSP White Paper, public edition, 28 November 2026. Quantum Computing Society of the Philippines.

### Related

- [QCSP Webinar on Post-Quantum Cryptography and Migration Readiness]({{site.baseurl}}/workshop-pqc-webinar-2026.html)
- [All QCSP publications]({{site.baseurl}}/publications.html)
