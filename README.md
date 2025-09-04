Case Study — Lesson Onboarding & Flow Redesign (Concept)
Problem

New users were abandoning the first-run experience because they couldn’t tell how many steps were left or what would happen after entering their email. This caused hesitation, backtracking, and drop-off before reaching the first practice activity. 

Process

Discovery (same day): gathered quick feedback from recent users and stakeholders to surface confusion points (“how many steps?”, “what comes next?”). 

Current-state mapping: sketched the existing flow to locate dead ends and vague CTAs. 

Principles defined: reduce cognitive load with visible progress, clear primary action, and reassuring microcopy.

Wireframing (low-fi): created annotated wireframes to communicate structure and intent before visuals or code. (See Artifacts.) 

Rapid prototyping: built a tiny static HTML prototype to click through the core path (Onboarding → Lesson → Practice) and validate pacing/copy with reviewers.

Review & iterate: walked PM/Eng through the prototype; noted copy tweaks and button placement adjustments. 

Artifacts

Annotated wireframes (PNGs):

Onboarding — Step 1 (progress bar, helper copy, primary “Continue” with safe “Back”).

Lesson screen (dual header: title + progress; isolated “Start Practice” CTA; sticky nav). 

Clickable prototype (static HTML):

Onboarding/index.html — email field, step indicator, Back/Continue. 

Lesson/lesson.html — KPIs (lesson, step, time, status), key concepts, Start Practice CTA. 

Practice/practice.html — simple interaction stub (Play/Repeat + answer choices) for flow testing. 

One-page case write-up summarizing problem, approach, and rationale. 

Outcome

Clarity at first glance: a visible step indicator and microcopy reduce ambiguity, aiming to lower onboarding abandonment by ~20% (team target for the A/B). 

Stronger wayfinding: dual header on the lesson page (identity + progress) and an isolated primary CTA make the next action obvious. 

Story-ready artifacts: screens and copy can be lifted directly into user stories and acceptance criteria; dev can implement without waiting for high-fi visuals. 

Lessons

Progress + microcopy dramatically cut cognitive load in multi-step flows. 

Annotated wireframes keep reviews focused on behavior and intent, not colors—faster alignment with PM/Eng. 

Tiny static prototypes (link-only navigation) are enough to validate IA and pacing before investing in hi-fi design or engineering.
