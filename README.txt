README.txt — Final Capstone: Architect the 2030 Organization
Cornerstone Relief International (CRI)

WHAT THIS IS
A complete AI-native architecture for a 600-person relief organization
with a 9-person HQ IT team: six governing documents, a board-facing
executive summary, a signed architectural decision memo, and the
reference configs each document was built from.

HOW TO READ THIS REPO
Start with REPORT.docx (one page, board-level summary), then
architecture.docx (the full ten-organ design). The five remaining
plain-text documents each go deeper on one slice of the architecture:

- ai-strategy.txt        what CRI uses AI for, and what it runs
- automation-plan.txt    the autonomy ladder: observe/recommend/
                          approve/act, every action gated and audited
- security-plan.txt      traditional controls + the OWASP LLM ->
                          MITRE ATLAS threat map + trust boundaries
- cost-analysis.txt      real VRAM sizing, the self-host-vs-API
                          crossover (computed via estate_cost.py),
                          spend caps
- governance.txt         the ten-row control set, every row with a
                          named owner, anchored to NIST AI RMF / EU AI
                          Act / ISO 42001

decision-memo.docx (Hard tier) makes the one five-year architectural
call this design rests on: API vs. self-host for the case-note
assistant specifically, with a real measurement, a commitment, and a
named condition under which the recommendation reverses.

agent-log.txt records what was delegated to AI, what was verified live
rather than assumed, and which decisions were the architect's alone.

REFERENCE CONFIGS (starter files, adapted-from in the documents above)
- inference-platform.yaml   the GenAI inference lane sketch
- autonomy-ladder.yaml      the governed-autonomy policy reference
- governance-checklist.txt  the ten-row control set template
- estate_cost.py            the cost model (run: python estate_cost.py)

HOW TO REPRODUCE THE COST NUMBERS CITED IN cost-analysis.txt
   python estate_cost.py

This prints the same self-host-vs-API comparison
(500M tokens/month workload) that cost-analysis.txt and
decision-memo.docx both cite directly.

CONTEXT
CRI's mandate followed three incidents: a near-miss $240,000 deepfake
wire-transfer attempt, a ransomware scare on the donor database, and a
staffer pasting confidential beneficiary case notes into a public
chatbot. Every document in this repo traces back to at least one of
these three incidents by name.