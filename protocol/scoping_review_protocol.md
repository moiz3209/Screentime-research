# Scoping Review Protocol (PRISMA-ScR)

## 1\. Working Title

Handheld Smart-Device Use Versus Abstinence, Non-Ownership, and Bans in children and youth Aged 0–15 Years: A Scoping Review of Developmental, Cognitive, Mental Health, and Physical Health Outcomes

## 2\. Review Objectives \& Questions

This scoping review will be conducted in accordance with the JBI methodology for scoping reviews and reported following the PRISMA Extension for Scoping Reviews (PRISMA-ScR) checklist.

* **Primary Question:** What is the extent, range, and nature of empirical evidence comparing handheld smart-device use against abstinence, non-ownership, delayed acquisition, or formal bans in children and adolescents aged 0–15 years across developmental, neurocognitive/academic, mental health, sleep, and physical health outcomes?
* **Secondary Questions:**

  1. How is the evidence distributed across three developmental bands: **Early Childhood (0–5 years)**, **Middle Childhood (6–11 years)**, and **Early Adolescence (12–15 years)**?
  2. How do findings and study designs differ between **Stream 1 (Naturalistic Observational Exposures: non-ownership, zero-use, or delayed acquisition vs. habitual use)** and **Stream 2 (Induced Interventions \& Policies: total abstinence/detox trials, home screen-free rules, Tier 1 classroom-only limits, and Tier 2 bell-to-bell school bans)**?
  3. How consistently do primary studies isolate handheld smart devices (smartphones, tablets, handheld gaming consoles) from laptops and televisions, and where do the major evidence gaps lie for future systematic reviews or meta-analyses?

## 3\. Eligibility Criteria (PCC Framework)

* **Population (P):** General-population infants, children, and adolescents aged **0–15 years** (study sample mean/median age 0.0–15.9 years), stratified into:

  * *Early Childhood:* 0–5 years
  * *Middle Childhood:* 6–11 years
  * *Early Adolescence:* 12–15 years
  * *Exclusions:* Older adolescents and adults (≥16 years) and clinical cohorts restricted to severe baseline neurological or psychiatric disorders.
* **Concept (C):**

  * *Target Devices:* Portable handheld smart devices—specifically smartphones, tablets, and handheld gaming consoles. Laptops, desktop computers, and televisions are excluded where studies distinguish device types.
  * *Required Exposure/Intervention Contrast:* Studies must include a clear **abstinence, non-ownership, zero-use, delayed acquisition, or ban/restriction** group compared against habitual use, earlier acquisition, or permissive/no-ban settings across either:

    * **Stream 1 (Observational):** Non-owners vs. owners, zero/minimal handheld exposure vs. exposed, or delayed vs. early age of acquisition.
    * **Stream 2 (Intervention/Policy):** Home/family 24-hour or evening abstinence programmes, digital detox trials, Tier 1 (classroom-only "off-and-away") school limits, or Tier 2 (strict bell-to-bell locked pouch/locker or statutory) school bans.
  * *Strict Scope Boundary:* Generic correlational studies comparing only "high vs. low" daily screen-time duration without a zero-use, non-ownership, abstinence, or ban comparator will be **excluded** to maintain focus and methodological feasibility.
  * *Outcomes Mapped:*

    * **Early Childhood (0–5):** Language/speech development, motor milestones, early cognitive/executive function, socio-emotional development, and sleep.
    * **Middle Childhood (6–11) \& Early Adolescence (12–15):** Neurocognition and academic function (executive function, attention, working memory, standardised test scores/GPA); mental health and psychosocial well-being (e.g., SDQ, PHQ-A, GAD-7, WEMWBS, PedsQL); 24-hour movement behaviours (MVPA, sedentary time, nightly sleep duration/latency); and adiposity (BMI z-score/overweight risk).
    * **All Age Bands:** Unintended or adverse effects of restriction/abstinence (e.g., compensatory evening screen displacement, separation anxiety, parent–child conflict).
* **Context (C):** Home/family, early childhood care, school, and jurisdictional/policy settings globally. No geographic or language restrictions will be applied.
* **Types of Evidence Sources:** Randomised controlled trials (RCTs), cluster-RCTs, quasi-experimental policy evaluations (Difference-in-Differences, interrupted time series, controlled before-and-after), and longitudinal or analytical observational cohorts (n ≥ 30). Cross-sectional surveys lacking a non-use/ban comparison, opinion pieces, editorials, and conference abstracts without full data will be excluded.

## 4\. Information Sources \& Search Strategy

Systematic searches will be conducted natively across five electronic databases spanning biomedical, psychological, and educational literature:

1. **PubMed / MEDLINE**
2. **Embase**
3. **Cochrane CENTRAL**
4. **PsycInfo**
5. **ERIC**

Electronic searches will be supplemented by backward/forward citation chasing of included studies and targeted grey-literature searches for government/ministry evaluations of school bans. No language filters or rigid study-design filters will be applied.

## 5\. Study Selection (Screening)

* All retrieved citations will be imported into **Rayyan** for automated and manual deduplication.
* Two human reviewers will pilot the eligibility criteria on a calibration subset of 25–50 titles/abstracts to verify consistent application of the zero-use/abstinence boundary and developmental bands.
* Following calibration, both reviewers will independently screen all titles/abstracts and full-text articles in **Blind Mode**. Disagreements will be resolved through consensus discussion or adjudication by a third reviewer.
* The selection process and full-text exclusion reasons will be documented in a **PRISMA-ScR flow diagram**.

## 6\. Data Charting (Extraction)

A standardised charting form (Excel/CSV) will be piloted on 3–5 included studies and used to extract:

* Study metadata (author, year, country, study design, sample size, age band and mean/median age, % female, SES indicators).
* Exposure/intervention details (Stream 1 vs. Stream 2, specific restriction tier or non-ownership definition, device types isolated, enforcement fidelity/verification, comparator, follow-up duration).
* Outcome domains, measurement instruments (objective vs. parent/youth self-report), direction of effect, and any reported unintended/adverse effects.
* All extracted data will undergo 100% human line-by-line verification against source PDFs. Consistent with PRISMA-ScR guidance, formal Risk of Bias appraisal and GRADE certainty ratings will not be performed; however, key methodological indicators (study design, objective vs. self-report ascertainment, enforcement fidelity) will be charted descriptively.

## 7\. Data Synthesis \& Presentation

Findings will be summarised using descriptive statistics (counts, proportions) and structured narrative synthesis stratified by **Developmental Band (0–5, 6–11, 12–15)**, **Evidence Stream (Observational vs. Intervention/Policy)**, and **Outcome Domain**. Reproducible scripts in **R** (version-controlled on GitHub) will be used to generate the PRISMA-ScR flow diagram, descriptive summary charts, and an **Evidence Gap Map** visualising where strong evidence exists versus where primary research is lacking.

## 8\. AI Usage \& Transparency Statement (PRISMA-trAIce)

Large language models are used strictly as methodological tutors, for Boolean syntax translation, R script drafting/debugging, and language polishing. All database searches, dual blinded screening decisions, full-text eligibility judgements, and data charting verifications are performed exclusively by human reviewers.

