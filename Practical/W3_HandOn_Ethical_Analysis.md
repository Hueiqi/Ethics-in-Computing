# W3 Hand-On Exercise: AI-Assisted Ethical Decision Lab

## Objective
Use Copilot CLI to analyze ethical implications, map to ACM Code of Ethics, compare ethical theories, and reflect on human responsibility.

---

## Scenario
A university implements an AI system to monitor students’ online learning activity (e.g., login time, time spent on materials, quiz attempts).
The system flags "low-engagement" students and automatically sends warnings to lecturers.
Students are not clearly informed about how the system works.

---

## Part 1: AI Ethical Analysis (15 min)

### Run Copilot CLI
copilot chat "Analyze the ethical implications of this scenario"

copilot chat "Identify stakeholders, risks, and potential harms"

### Fill in:
- Stakeholders:
  - Students (all year levels, including vulnerable students)
  - Lecturers and teaching assistants
  - University administration (registrar, IT, academic integrity office)
  - System developers and vendors
  - Student support services (counseling, disability services)
  - Data protection / legal/compliance officers
  - Parents/guardians (for minors)

- Ethical Issues:
  - Lack of informed consent and transparency about monitoring and automated decisions
  - Privacy invasion and potential over-collection or misuse of sensitive behavioral data
  - False positives/negatives in engagement detection leading to unfair treatment
  - Chilling effects on student autonomy and academic freedom
  - Bias and unequal impacts across demographic groups (access, neurodiversity, caregiving responsibilities)
  - Accountability and unclear responsibility for harms caused by automated warnings
  - Data security and retention practices (who can access historical engagement records?)
  - Potential mission creep (surveillance used beyond intended educational support)

- Potential Harms:
  - Unwarranted disciplinary action, biased intervention, or stigma for flagged students
  - Reduced trust in institution and lowered participation
  - Emotional distress, increased anxiety, or reputational harm for students
  - Disproportionate impact on students with disabilities, different learning styles, or limited connectivity
  - Misuse of data for non-educational purposes (e.g., employment screening)
  - Legal and regulatory violations (data protection laws)

---

## Part 2: ACM Code Mapping (15 min)

copilot chat "Map the ethical issues to ACM Code of Ethics principles"

| Ethical Issue | ACM Principle | Explanation |
|--------------|--------------|------------|
| Lack of informed consent / transparency | 1.6 Respect privacy; 1.1 Contribute to society and human well-being | Transparency and respect for privacy require informing subjects about data collection and automated processing; systems should support well-being rather than undermine it. |
| Privacy invasion & data misuse | 1.6 Respect privacy; 1.7 Honor confidentiality | Collecting and storing behavioral data obliges professionals to protect privacy and keep confidential information secure. |
| False positives / unfair treatment | 1.2 Avoid harm; 2.5 Give proper credit and acknowledgement of limitations | Designers must minimize harm by validating systems and acknowledging limitations, ensuring decisions do not unjustly harm individuals. |
| Bias & unequal impacts | 1.4 Be fair and take action not to discriminate | Systems should be designed and tested to avoid discriminatory outcomes and monitored for disparate impacts. |
| Accountability & responsibility gaps | 2.3 Accept and provide professional review; 2.9 Design and document systems | Professionals must accept responsibility for their systems and provide documentation and review mechanisms. |
| Chilling effects / autonomy loss | 1.1 Contribute to society and human well-being; 1.3 Be honest and trustworthy | Systems should enhance educational experiences without undermining autonomy or trust. |
| Data security & retention | 1.7 Honor confidentiality; 2.7 Respect intellectual property (applies to safe handling) | Protecting stored data and limiting retention aligns with the duty to safeguard confidential information. |

Reflection:
- Did Copilot miss any principle?
  - Possible omissions: explicit discussion of 1.5 Respect the privacy of others in collaborative contexts, and 3.7 Support colleagues and students (organizational governance). Also procedural principles (e.g., due process) aren't spelled out in ACM but are relevant.
- Do you agree?
  - Yes — the mapping covers the central obligations (avoid harm, respect privacy, fairness, accountability). It's important to emphasize procedural safeguards (human review, appeals) beyond technical fixes.

---

## Part 3: Ethical Theory Comparison (15 min)

copilot chat "Evaluate using utilitarianism and deontology"

| Theory | Recommended Action | Reason |
|--------|------------------|--------|
| Utilitarianism | Implement the system only with transparency, opt-in/opt-out where feasible, strong accuracy validation, targeted interventions, and safeguards (human-in-the-loop, audit logs, redress). Consider a pilot program with impact evaluation before wide deployment. | Maximizes overall well-being by balancing benefits (earlier support for at-risk students) against harms (privacy loss, anxiety, false positives). Restrictions and safeguards increase net benefit. |
| Deontology | Do not deploy automated monitoring and automatic warnings without informed consent, clear policies, and respect for students' rights. Ensure duties to respect autonomy and privacy are upheld; require human approval before any punitive or formal action. | Deontological rules prioritize rights and duties (consent, respect, non-maleficence) regardless of aggregate outcomes. Violating a student's right to privacy is impermissible even if it might produce greater aggregate benefit. |

---

## Part 4: Challenge the AI (10 min)

copilot chat "What are limitations of your ethical analysis?"

Write:
- What Copilot did well:
  - Identified primary stakeholders, a broad range of risks, and clear potential harms.
  - Linked practical mitigation steps (human oversight, transparency) and suggested relevant ACM principles.
  - Presented a balanced view via multiple ethical theories.

- What Copilot missed:
  - Concrete operational details (specific metrics, threshold tuning, how audits are run) and implementation costs.
  - Local legal/regulatory specifics (jurisdictional data-protection rules, FERPA/GDPR differences).
  - Deeper investigation into socio-technical contexts (power dynamics between students and institution, cultural differences).
  - Specific techniques to mitigate bias (dataset provenance, fairness metrics, differential privacy).

- Bias detected:
  - Tendency to focus on technical fixes and high-level governance rather than lived student experiences.
  - Risk of assuming that interventions labeled "support" are always welcomed — may reflect institutional bias toward efficiency over student autonomy.

---

## Part 5: Human Responsibility (10 min)

Answer:
- Should universities rely on AI monitoring?
  - Not without strict safeguards. AI can be a tool for early identification and support, but reliance must be limited: require transparency, informed consent (or clear policy with opt-outs where appropriate), human oversight, appeal mechanisms, robust fairness testing, and regular impact assessments. Prefer voluntary, supportive interventions rather than automated punitive actions.

- Who is responsible if harm occurs?
  - Shared responsibility across: the university (policy and deployment decisions), the developers/vendors (design, testing, documentation), the administrators/operators (configuration and use), and governing bodies (oversight and compliance). Ultimately the institution deploying the system bears primary legal and ethical responsibility to affected students.

- Should AI be explainable?
  - Yes. Explainability supports accountability, contestability, and trust. Students and staff should be able to understand why a flag was raised and access an accessible explanation plus a process for review and correction.

---

## Deliverable
- Completed worksheet (this file)
- 1-slide summary:
  - Biggest risk: Students wrongly flagged (false positives) leading to stigma, unjustified intervention, and erosion of trust.
  - Key ACM principle: 1.6 Respect privacy and 1.2 Avoid harm (ensure systems protect privacy and do not cause unjust harm).
  - Final decision: Do not deploy system-wide automatic monitoring that triggers punitive actions. Instead, run a carefully governed pilot focused on support, with informed consent/transparency, strong privacy protections, human-in-the-loop review, bias/audit testing, and clear redress mechanisms. 
