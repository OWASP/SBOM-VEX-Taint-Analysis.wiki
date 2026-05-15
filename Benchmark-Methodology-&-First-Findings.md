<html><head></head><body><h1>Benchmark Methodology &amp; First Findings</h1>
<h2>What We Are Building</h2>
<p>A publicly available, expert-validated VEX ground truth database — the first of its kind. Each record pairs an open source project + CVE with a human-verified VEX verdict and a full reasoning chain showing how that verdict was reached.</p>
check:
https://github.com/OWASP/SBOM-VEX-Taint-Analysis/tree/main/human-vex
<p>This database serves two purposes:</p>
<ul>
<li>Evaluating the accuracy of automated VEX generation pipelines</li>
<li>Demonstrating where SBOM-only analysis is insufficient</li>
</ul>
<hr>
<h2>Why Reasoning Chains, Not Just Verdicts</h2>
<p>Existing tools (Endor Labs, Coana) produce a binary reachable/not-reachable output. We capture the full evidence chain — every signal, its source, whether it was determined statically or through semantic reasoning, and its confidence level.</p>
<p>This matters because:</p>
<ul>
<li>It shows <em>where</em> a pipeline fails, not just <em>that</em> it fails</li>
<li>It distinguishes deterministic findings from probabilistic ones</li>
<li>It makes disagreement between reviewers precise and resolvable</li>
</ul>
<hr>
<h2>Annotation Structure</h2>
<p>Each benchmark record has two layers:</p>
<p><strong>Layer 1 — CycloneDX VEX</strong> — the signed, standard output: state, justification, detail.</p>
<p><strong>Layer 2 — Benchmark Annotation</strong> — the full reasoning chain:</p>
<ul>
<li><code>scope_signal</code> — what the build system declares</li>
<li><code>runtime_signal</code> — what is actually present in the deployed artifact</li>
<li><code>code_path_signal</code> — whether the vulnerable function is reachable</li>
<li><code>context_signal</code> — whether the vulnerable feature is enabled and exposed</li>
<li><code>red_herrings</code> — signals that point toward the wrong verdict</li>
<li><code>inter_rater</code> — independent reviewer agreement/disagreement</li>
</ul>
<hr>
<h2>First Case Study: Spring Framework — aalto-xml DoS</h2>
<h3>The Vulnerability</h3>
<p>A DoS vulnerability in <code>com.fasterxml:aalto-xml</code> triggered by malformed XML input. CVSS 7.5 (Network / Low complexity / No privileges / No user interaction / Availability: High).</p>
<h3>Why This Is a Good Benchmark Case</h3>
<p>It contains two sequential red herrings before the decisive finding, making it a hard case that tests pipeline depth.</p>
<h3>Evidence Chain</h3>
<p><strong>Step 1 — Scope signal (deterministic, high confidence)</strong>
<code>spring-web.gradle</code> declares aalto-xml as <code>optional</code> — not transitively inherited by consumers.
→ Initial signal: <code>not_affected</code>. <strong>This is the first red herring.</strong></p>
<p><strong>Step 2 — Runtime signal (deterministic, high confidence)</strong>
<code>DefaultDocumentLoader.java</code> uses <code>DocumentBuilderFactory.newInstance()</code> — standard JAXP, not aalto-xml. Spring's internal XML loading for bean definitions does not use aalto-xml at all.
→ Reinforces <code>not_affected</code>. <strong>This is the second red herring.</strong></p>
<p><strong>Step 3 — Code path signal (deterministic, high confidence) — decisive finding</strong>
A repository-wide source search reveals <code>XmlEventDecoder.java</code>:</p>
<pre><code class="language-java">private static final boolean AALTO_PRESENT = 
    ClassUtils.isPresent("com.fasterxml.aalto.AsyncXMLStreamReader", 
    XmlEventDecoder.class.getClassLoader());

boolean useAalto = AALTO_PRESENT;
</code></pre>
<p>Spring WebFlux's <code>XmlEventDecoder</code> explicitly detects aalto-xml at runtime and actively selects it as the preferred parser when present. This is not passive classpath presence — it is deliberate runtime selection.
→ Verdict flips to <strong><code>affected</code></strong>.</p>
<p><strong>Step 4 — Context signal (semantic reasoning, medium confidence)</strong>
Exploitability requires: aalto-xml on the runtime classpath + Spring WebFlux with XML codec active + untrusted XML accepted from network. All three are realistic and co-occur in XML REST APIs. CVSS Low complexity confirms no special configuration needed.</p>
<h3>Verdict</h3>

Field | Value
-- | --
CycloneDX state | affected
Justification | vulnerable_code_in_execute_path
Overall confidence | High
HITL required | Yes (CVSS 7.5 ≥ threshold 7.0)
Analysis method | Hybrid (deterministic + semantic)

</body></html>