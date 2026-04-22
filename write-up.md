# Write-up: Design Rationale for The Daily Reflection Tree

**Candidate submission for DT Fellowship Assignment**

---

## Why These Questions

The core design challenge is not writing questions that *classify* people — it's writing questions that make people *pause*. The first question in each axis does something specific: it gives the employee an escape route they can honestly take.

**"If today were a weather report..."** is the opening question not because weather is clever, but because it sidesteps the defensiveness of "how was your day?" (which invites social performance) or "rate today 1–10" (which invites avoidance). Weather is already metaphorical — it primes the employee to think symbolically about their experience, which makes the deeper questions that follow feel like natural extensions rather than interrogation.

The axis questions were designed around a specific failure mode: **false granularity**. Most reflection tools fail because their options are either so vague they can mean anything ("I felt positive") or so specific they only fit one kind of workplace. The options here are designed to be *concretely distinct but broadly applicable* — a developer and a sales rep should both recognize themselves in the choices.

**Locus questions** are designed to surface agency without implying blame. The key insight from Rotter's work is that locus of control isn't a fixed trait — it's context-sensitive and mood-sensitive. The same person who took full ownership on Monday may feel entirely at the mercy of circumstance on Thursday. The questions ask "what was your first instinct?" not "are you an internal or external locus person?" — because instincts are observable, while traits are contested.

**Orientation questions** are designed to make entitlement visible to the person holding it, without triggering defensiveness. Campbell et al.'s research on psychological entitlement shows that entitlement is almost entirely invisible to the person experiencing it — they genuinely believe they deserve more. The question "you were watching the ledger today — what was underneath that?" uses the *ledger* framing because it's concrete and slightly distancing. It lets the employee recognize a behavior without immediately having to defend a self-concept.

**Radius questions** are designed to activate Batson's perspective-taking, not Maslow's self-transcendence, as the mechanism. Self-transcendence is a state, not a practice. Perspective-taking is a skill — and it can be cued. "Whose experience comes to mind?" is a directed question that routes the employee toward a specific person or group. The act of naming them begins the radius expansion even before the subsequent question deepens it.

---

## How I Designed the Branching

The primary trade-off in branch design is **depth vs. coverage**. A deeper tree captures more nuance but risks losing coherence — the employee forgets what axis they're on. A shallower tree is easier to follow but may not generate enough signal to produce a meaningful summary.

I settled on **two questions per axis branch** (one routing question, one deepening question) with a single reflection. This creates a rhythm: open → observe → reflect → bridge. Each axis takes roughly 90 seconds to traverse, keeping the total session under five minutes.

The key branching decision for Axis 1 is the opening question's routing. "Sunny/Unpredictable" routes to the high-agency branch — not because unpredictable days are agentic, but because choosing the word "unpredictable" signals that the employee is narrating their day rather than just experiencing it. That narration is itself a form of agency. This is a subtle but defensible design choice.

For Axis 2, I added a three-way split (giving / receiving / tracking) rather than the two-way split suggested in the brief. This is because "receiving" and "tracking" are psychologically distinct: receiving is often situationally necessary (everyone has days when they need help), while tracking is an orientation. Treating them as the same would conflate legitimate need with entitlement, which would be both inaccurate and unfair.

For Axis 3, the routing from "a specific colleague who had a harder time than me" and "the people we're ultimately serving" to the same branch (A3_Q2_OTHER) is intentional compression. Both indicate an already-widened radius — the distinction between them (team vs. mission) is philosophically interesting but wouldn't generate meaningfully different follow-up questions at this tree's resolution.

---

## Psychological Sources

**Rotter, J.B. (1966):** The original locus of control paper established the internal-external spectrum as a measurable personality dimension, but crucially showed it varies by domain. I designed the Axis 1 questions to target one domain — handling difficulty — rather than asking about general beliefs. "When things got hard, what was your first instinct?" is more operationally precise than "do you feel in control of your life?"

**Dweck, C. (2006):** The growth mindset framing doesn't appear directly in the questions, but it informs the reflection texts. The phrase "you stayed in the game rather than watching it happen to you" is a growth-oriented reframe. The mindset literature is most useful here not as a question source but as a tone guide — reflections should locate ability in behavior, not character.

**Campbell, W.K. et al. (2004):** The psychological entitlement scale paper was useful for understanding what entitlement *looks like behaviorally* — not grandiosity, but a sense of deserving more than others independent of one's actual contribution. The question "did you do something for someone else without tracking whether they'd return the favor?" is directly inspired by the scale items around reciprocity expectations.

**Organ, D.W. (1988):** The OCB framework gave me the vocabulary for contribution behaviors — helping, teaching, discretionary effort. The Axis 2 options map directly to OCB categories: altruism (helping someone with something outside your role), courtesy (checking in proactively), civic virtue (doing unglamorous work). This grounding ensures the "contribution" options are behaviorally specific rather than vague.

**Maslow, A.H. (1969):** The self-transcendence paper (published posthumously) is brief and often overlooked, but its core claim is central to Axis 3: that the highest form of human functioning isn't self-actualization but the orientation of one's capacities toward something beyond the self. I didn't try to assess whether employees had achieved transcendence — that would be absurd. I tried to cue the question: whose experience are you holding alongside your own?

**Batson, C.D. (2011):** The empathy-altruism hypothesis research is most useful here for distinguishing between perspective-taking (cognitive, trainable) and empathic concern (emotional, more trait-like). The Axis 3 questions target perspective-taking — naming whose experience comes to mind, noticing how awareness of others affected you — rather than trying to induce emotional empathy, which a reflection tool cannot reliably do.

---

## What I'd Improve With More Time

**1. Temporal state.** The current tree treats each session as independent. With persistent state, the summary could reference patterns across days: "Three of the last five sessions landed on the external-locus branch. Anything worth noticing?" That's where a reflection tool becomes genuinely useful — when it can surface what the employee can't see themselves.

**2. Mid-axis recovery paths.** The current tree routes early and doesn't re-converge within an axis. An employee who selects "I was tracking" (entitlement signal) but then reflects honestly that they did give something without expectation gets routed through the entitlement reflection regardless. A more sophisticated tree would adjust the reflection based on the full axis path, not just the opening question.

**3. A fourth session node: the "friction point."** The three axes address orientation, contribution, and radius — but miss the texture of conflict. A fourth optional branch (off the Axis 2 entitlement path) could ask: "Was there a moment today where you disagreed with someone? What did you do with it?" This would surface conflict-handling without requiring a fourth formal axis.

**4. Onboarding.** A first-session experience that explains the three axes before the employee traverses them would improve the sense of coherence. Right now, the axes emerge implicitly through the bridges. Making them explicit upfront — "We'll look at three things: how you handled today, what you gave, and how wide your view was" — would prime the employee to self-observe more actively.
