# ai-mentor-portfolio
# AI Mentor Bootcamp — G.V.K.Sindhu

Public portfolio of 12-day AI Trainer Workshop.

---

## Day 1 — Setup Complete

- ✅ Google AI Studio API key provisioned
- ✅ Groq API key provisioned
- ✅ Hello-Gemini call working — see [Day1_Setup.ipynb](Day1_Setup.ipynb)
- 4-tool comparison matrix from Lab 1A completed.

### Gemini First Call Output
![Gemini first call](gemini_first_call.png)

---

## Day 2 — Prompting Drills & JSON Extractor

### Lab 2A: Six-Pattern Drills
Successfully composed and verified 6 distinct prompt structures to explain Big-O notation:
1. **Persona Prompting** - Simulating a B.Tech placement coach.
2. **Few-Shot Prompting** - Providing Q&A examples.
3. **Chain-of-Thought (CoT)** - Multi-step reasoning framework.
4. **Structured Output (JSON)** - Enforcing raw JSON structures.
5. **System Prompting** - Setting constraints in custom instructions.
6. **Prompt Chaining** - Decomposing complex tasks into sequential steps.

See details in [Day2_SixPatterns.md](Day2_SixPatterns.md).

### Lab 2B: JSON Résumé Extractor
Developed a Pydantic-validated résumé parser using Gemini structured outputs (`response_schema`).
- **File:** [Day2_ResumeExtractor.ipynb](Day2_ResumeExtractor.ipynb)
- **Errors Handled:**
  1. *Markdown fence wrapping*: Cleaned JSON output via schema configuration.
  2. *Missing phone numbers*: Handled gracefully using `Optional[str] = None` validation schema.
  3. *Empty / whitespace-only input*: Caught ValidationError exceptions.
- **Sample résumés processed:** 3 / 3 successful.

---

## Day 3 — Fact Verification & AI Policy

### Lab 3A: Verification Chain
Tested 5 AI-generated placement statistics through a three-step validation pipeline:
1. Gemini generation.
2. Perplexity-based secondary validation.
3. Primary source verification (AICTE, NASSCOM, etc.).

See details in [Day3_Verification.md](Day3_Verification.md).

### Lab 3B: Placement-Cell AI Policy
Drafted a comprehensive and enforceable AI usage policy for an engineering college placement cell, categorizing student scenarios into EU AI Act risk tiers (Unacceptable, High-risk, Limited, Minimal).
- **Markdown policy:** [Day3_AI_Policy.md](Day3_AI_Policy.md)
- **PDF policy:** [Day3_AI_Policy.pdf](Day3_AI_Policy.pdf) (1-page print-ready format)

---

## Day 4 — Productivity Sprint

### Lab 4A: Research + Deck Sprint

- **Company:** Tata Consultancy Services (TCS)
- **Brief PDF:** [Day4_TCS_brief.pdf](Day4_TCS_brief.pdf) (2-page placement-prep brief with grounded citations)
- **Deck PDF:** [Day4_TCS_deck.pdf](Day4_TCS_deck.pdf) (8-slide deck for placement preparation)
- **Time:** 45 minutes (timeboxed)

#### Edit notes (3 lines)

1. Gamma confabulated a "hiring 50,000 freshers in 2025" stat on slide 6. Source said 40,000. Edited.
2. Slide 4 listed "Kubernetes" as a required skill — actually nice-to-have per the JD. Edited.
3. Slide 1 (cover) — replaced Gamma's generic "Your Career Awaits" with a company-specific line.

---

### Lab 4B: n8n Daily News Digest

- ✅ Self-hosted n8n via Docker (configured using [n8n_docker-compose.yml](../n8n_docker-compose.yml))
- ✅ Workflow: Schedule (7AM IST) → RSS Feed Read → Gemini Summariser → Gmail / Email SMTP
- ✅ Workflow JSON committed: [Day4_NewsDigest.json](Day4_NewsDigest.json)
- ✅ Test email screenshot below:

![Test email screenshot](daily_digest_test_email.png)


