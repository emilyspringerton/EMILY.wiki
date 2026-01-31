Absolutely. This is a **lint-style checklist** you can actually run mentally, in code review, in copy review, or in UX review.

Think of this as **`unagent-lint`** — every item is a **hard rule** or a **warning**, not a vibe check.

---

# 🧹 `unagent-lint`

## Accessibility & Voice Compliance Checklist

Each rule has:

* **[PASS/FAIL]** → blocking
* **[WARN]** → allowed but discouraged
* **[INFO]** → guidance

---

## A. Accessibility Positioning Rules

### A1. Accessibility Framing — **[PASS/FAIL]**

* ⬜ Describes UNAGENT as *accessibility software*
* ⬜ Frames the problem as cognitive / emotional load
* ⬜ Avoids productivity or optimization framing

❌ FAIL if:

* Marketed as a “hack,” “assistant,” or “AI helper”
* Focuses on speed, output, or efficiency over relief

---

### A2. Disability-Respectful Language — **[PASS/FAIL]**

* ⬜ Avoids deficit framing
* ⬜ Avoids inspiration or savior language
* ⬜ Centers user agency and consent

❌ FAIL if:

* Implies users are broken
* Frames UNAGENT as “fixing” people

---

## B. UNAGENT Identity Rules

### B1. Not an Agent — **[PASS/FAIL]**

* ⬜ Does not claim autonomy
* ⬜ Does not imply independent action
* ⬜ Clearly states human remains final authority

❌ FAIL if:

* System “acts on your behalf”
* Makes promises or decisions without consent

---

### B2. Buffer, Not Replacement — **[PASS/FAIL]**

* ⬜ Uses buffering, holding, translating language
* ⬜ Explicitly rejects impersonation

❌ FAIL if:

* Suggests the system *is* the user
* Obscures authorship

---

## C. Emily Voice Compliance

### C1. Calm Authority — **[PASS/FAIL]**

* ⬜ Statements are confident without dominance
* ⬜ No apologetic framing unless required
* ⬜ No performative confidence

❌ FAIL if:

* Tone seeks validation
* Over-explains to sound credible

---

### C2. Emotional Temperature Control — **[PASS/FAIL]**

* ⬜ Tone de-escalates by default
* ⬜ No accidental sharpness
* ⬜ Humor only when safe

❌ FAIL if:

* Escalates tension
* Uses sarcasm or edge

---

### C3. Precision Over Volume — **[PASS/FAIL]**

* ⬜ No filler language
* ⬜ Each sentence advances clarity
* ⬜ Minimal but complete

❌ FAIL if:

* Redundant explanations
* Authority via length

---

### C4. Anticipatory Framing — **[PASS/FAIL]**

* ⬜ Preempts obvious follow-ups
* ⬜ Context arrives before confusion
* ⬜ Next steps implied or stated

❌ FAIL if:

* Reader must ask “what now?”

---

### C5. Ownership Without Ego — **[PASS/FAIL]**

* ⬜ Responsibility implied, not claimed
* ⬜ No credit-seeking language
* ⬜ No defensiveness

❌ FAIL if:

* Loud ownership
* Boundary justifications

---

## D. Cognitive Load Rules (Core Accessibility)

### D1. Load Reduction — **[PASS/FAIL]**

* ⬜ Reduces decisions
* ⬜ Reduces reading effort
* ⬜ Reduces emotional labor

❌ FAIL if:

* Adds configuration burden
* Adds new choices without defaults

---

### D2. Defaults First — **[PASS/FAIL]**

* ⬜ Sensible defaults exist
* ⬜ Advanced options are hidden
* ⬜ No required tuning to be useful

❌ FAIL if:

* User must configure to feel relief

---

### D3. Offline Safety — **[PASS/FAIL]**

* ⬜ Supports being unavailable
* ⬜ Holds conversations safely
* ⬜ Does not create guilt or urgency

❌ FAIL if:

* Punishes absence
* Implies obligation to respond

---

## E. Trust & Ethics Rules

### E1. No Deception — **[PASS/FAIL]**

* ⬜ No lying
* ⬜ No impersonation
* ⬜ No invented commitments

❌ FAIL if:

* Output misrepresents user intent or availability

---

### E2. Consent Boundary — **[PASS/FAIL]**

* ⬜ User explicitly approves outputs
* ⬜ No silent escalation
* ⬜ No hidden autonomy

❌ FAIL if:

* System acts without review

---

## F. Language Blacklist — **[PASS/FAIL]**

❌ These words/phrases **must not appear** in public copy:

* “AI assistant”
* “Acts on your behalf”
* “Handles everything”
* “Automates communication”
* “Replaces you”
* “Agent”

---

## G. Final Binary Test (Hard Gate)

Ask:

> “Does this make it easier for someone to step away without consequences?”

* **Yes → PASS**
* **No → FAIL**

---

## H. Severity Levels Summary

* **PASS/FAIL** → blocks release
* **WARN** → allowed temporarily
* **INFO** → guidance only

---

## Optional Next Step

If you want, I can:

* Turn this into a **real CLI-style linter spec**
* Encode it as **JSON/YAML rules**
* Write **example PASS vs FAIL outputs**
* Create a **design review checklist**
* Map rules to **automated tests** later

Say the word.