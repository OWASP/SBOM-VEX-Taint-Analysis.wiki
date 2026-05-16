<h2>What We Are Building</h2>
<p>A publicly available, expert-validated VEX ground truth database — the first of its kind. Each record pairs an open source project + CVE with a human-verified VEX verdict and a full reasoning chain showing how that verdict was reached.</p>
<p>This database serves two purposes:</p>
<ul>
<li>Evaluating the accuracy of automated VEX generation pipelines</li>
<li>Demonstrating where SBOM-only analysis is insufficient</li>
</ul>
<hr>
<h2>Agent Architecture</h2>
<p>The pipeline uses a single <code>DependencyReachabilityAgent</code> built in AutoGen Studio, backed by one compound tool that runs all analysis steps deterministically in sequence.</p>

<img width="1301" height="900" alt="Screenshot 2026-05-16 at 13 40 52" src="https://github.com/user-attachments/assets/a22c5ebe-0fb7-4a3a-852f-4a008c791c45" />


<pre><code>User input (component_purl, repo, search_terms, cvss_score)
        ↓
DependencyReachabilityAgent
        ↓
analyse_component_reachability tool (single call)
        ↓
  Step 1: Ecosystem match check      → early exit if mismatch
  Step 2: Build file search          → early exit if not declared
  Step 3: Scope keyword inspection   → flags optional/test scope
  Step 4: Source code invocation search
        ↓
Full evidence chain JSON output
</code></pre>
<p><strong>Key design decisions:</strong></p>
<ul>
<li><strong>One tool call</strong> — all 4 steps run inside a single Python function. No multi-tool chaining required from the model, avoiding reliability issues with smaller local models.</li>
<li><strong>Deterministic pipeline</strong> — all 4 steps use GitHub API calls and string matching. No LLM inference inside the tool itself.</li>
<li><strong>Early exit</strong> — ecosystem mismatch and absent build declarations short-circuit immediately, keeping cost and latency low for clear-cut cases.</li>
<li><strong>LLM role is argument extraction only</strong> — the model reads the user prompt and calls the tool with the correct arguments. The analysis logic is in code, not in the model.</li>
<li><strong>HITL gate</strong> — <code>hitl_required: true</code> is set automatically when CVSS ≥ 7.0.</li>
</ul>
<p><strong>Stack:</strong></p>
<ul>
<li>AutoGen Studio v0.4</li>
<li>GPT-4o (reasoning/tool calling)</li>
<li>GitHub REST API + Code Search API (public repos, token required for search)</li>
</ul>
<hr>
<h2>Reasoning Chain Structure</h2>
<p>Each evidence chain record captures:</p>
<pre><code class="language-json">{
  "evidence_chain": [
    {
      "step": 1,
      "tool": "check_ecosystem_match",
      "source": "GitHub API /contents/",
      "evidence": "component_ecosystem=npm, repo_ecosystem=maven",
      "interpretation": "Ecosystem mismatch - component cannot be present",
      "deterministic": true,
      "confidence": "high",
      "verdict_signal": "not_affected"
    }
  ],
  "red_herrings": [],
  "final_verdict": "not_affected",
  "final_justification": "component_not_present",
  "hitl_required": false,
  "analysis_method": "deterministic"
}
</code></pre>
<hr>
<h2>Standard Prompt Format</h2>
<pre><code>Analyse component pkg:ECOSYSTEM/GROUP/ARTIFACT CVSS X.X
against repository OWNER/REPO
component_name: ARTIFACT
search_terms: ClassName1, ClassName2, ClassName3
</code></pre>
<p><code>search_terms</code> are class names specific to the vulnerable component — identified manually per CVE before running the agent.</p>
<hr>
<h2>First Validated Benchmark Results</h2>
<h3>Case 1 — Spring Framework / aalto-xml DoS</h3>

Field | Value
-- | --
Project | spring-framework
Component | pkg:maven/com.fasterxml/aalto-xml
CVE | aalto-xml DoS
CVSS | 7.5 (Network / Low / None / None / High)
Final verdict | affected
Justification | vulnerable_code_in_execute_path
HITL required | Yes
Analysis method | Deterministic
Difficulty | Hard

</body></html>