# Ethical Considerations — Pally

**Project:** Pally — A Discord Bot for Better Social Gameplay  
**Course:** DECO3500 Social & Mobile Computing  
**Team:** Team 07 — Mermer Coming  
**Review basis:** Player-group testing, post-test interviews, groupware evaluation, and expert heuristic evaluation recorded on 14 October 2026  
**Document status:** Final Wiki draft, reflecting the evidence available on 15 October 2026. Unverified changes are identified as open or proposed, not completed.

## 1. Ethical Framework and Design Position

We use the **Ethical Disclaimer** framework from [Ethics for Designers](https://www.ethicsfordesigners.com/ethical-disclaimer) to examine our project. We consider the design context, the people affected, our intentions, possible harmful situations, and the responsibilities we should take as designers. This is an ongoing assessment informed by research and testing, rather than a checklist completed only at the end.

Pally began in the course domain of *combatting computer game addiction*. Our research and tutor feedback led us to focus more specifically on **social compliance and group interactions in multiplayer gaming**. We are interested in moments when a player goes along with others, finds it awkward to express an opinion, or struggles to say no. Pally is **not** designed to diagnose addiction or force behaviour change.

Our central ethical principle is:

> **A tool intended to reduce social pressure should not create new pressure or remove a player's freedom to say no, change their mind, or leave.**

## 2. The Design and Who It Affects

Pally is an exploratory Discord bot with three features:

| Feature                      | Intended social role                                         | Main ethical question                                        |
| ---------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Random Pick — Decide**     | Give a group member a temporary opportunity to make a decision. The poster describes a weighted random rotation to distribute opportunities. | Could a neutral-looking selection be treated as an order, or place unwanted responsibility on a quieter player? |
| **Trait Picker — Express**   | Let players select from curated, game-related traits and turn combined responses into a playful player portrait. Individual selections are not publicly displayed. | Can feedback become hurtful, identifiable, or public after the person no longer wants to submit it? |
| **Excuse Generator — Leave** | Let a player privately preview an absurd or humorous message and choose whether to post it to the group. | Will the group recognise a real intention to leave, or treat the signal as a joke and continue pressuring the player? |

Stakeholders include players using the features; players being evaluated; quieter or less influential teammates; the wider friendship group; Discord moderators and developers; and people participating in our research. We consider their **autonomy, dignity, trust, privacy, understanding of the interface, and freedom to participate or withdraw**.

## 3. What We Learned from Evaluation

### 3.1 Player-group testing: social and interpersonal risks

Our player evaluation compared group interaction **without Pally (Session A)** and **with Pally (Session B)**, followed by interviews. Ping, Arthur, and Jeric observed the sessions using a groupware evaluation framework; Elsie synthesised the findings into four themes. These are qualitative findings from a particular group context, not general effects proven for all gaming groups.

**Decision-making power was uneven.** More vocal members often influenced the discussion. Random Pick gave a quieter member a temporary, socially accepted chance to decide, but the player could still seek approval from more influential teammates. This shows that **random selection does not automatically remove a group's existing power hierarchy**.

**Anonymous feedback helped some players express opinions, but anonymity was fragile.** Participants noted that friends may infer who submitted a response from its content or their shared history. We should distinguish between **hiding an account name in the interface** and **guaranteeing that a person cannot be identified socially**.

**Leaving remained a negotiation.** The Excuse Generator could make someone's wish to stop more visible, but teammates could still suggest “one more game.” A playful message does not ensure that others respect the decision to leave.

**Relationship context mattered.** Participants disagreed about whether Pally was more useful with close friends or less familiar players. We therefore should not assume that everyone experiences group pressure in the same way.

### 3.2 Expert heuristic evaluation: control and usability risks

A separate heuristic evaluation recorded on **14 October 2026** involved **two experts and one moderator**. The subsequent analysis identified **seven improvement items (HE01–HE07)**: one proposed at severity 3, five at severity 2, and one at severity 1. These are **the analyst's proposed ratings**, not scores independently confirmed by both experts.

The most important finding was **HE01 — users could not clear an already selected Trait Picker word**. Even without pressing Submit, the selected word could be included when the timer ended. A player who changes their mind might therefore contribute an unwanted judgement to a public group portrait. This is not just an efficiency issue; it concerns **autonomy, consent to expression, and the ability to withdraw**.

The expert review also identified an unresponsive `/excuse` command associated with an inconsistent application name (**HE02**), difficulties locating the current panel (**HE03**), no direct way to switch excuse categories during preview (**HE04**), some hard-to-understand English humour (**HE05**), fragmented help and rule explanations (**HE06**), and an unclear *Surprise Me* label (**HE07**).

We also found protections that should be preserved: repeated random draws were blocked while one was in progress; excuse previews were private; cancelling an excuse did not publish it; and only the intended player could use the portrait-reply action. The expert evidence **did not establish a public anonymity leak or a broken random-rotation algorithm**, and we do not claim otherwise.

## 4. Ethical Risks, Existing Measures, and Responsibilities

| Ethical risk                                              | Evidence and existing measures                               | Our responsibility / proposed response                       |
| --------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Loss of control over feedback**                         | **HE01 observed:** a selected Trait Picker word could not be cleared and could be automatically submitted after timeout. | **Highest priority:** add **Clear selection / Skip evaluation**, and ensure a withdrawn choice is not included in the final result. Repeat-test the timeout flow before marking it resolved. |
| **Misleading expectations of anonymity**                  | Trait Picker does not publicly display individual choices, but player interviews raised concerns about guessing a sender in a familiar group. No technical identity leak was demonstrated in the expert review. | Explain precisely what is hidden and what remains visible. Do not promise complete anonymity. Consider an opt-out for people who do not wish to be evaluated. |
| **Hurtful evaluation or public embarrassment**            | The exhibition poster documents **24 curated game-related traits** and filtering of insulting terms. The combined output is playful but publicly visible. | Keep descriptions focused on game behaviour, not identity or sensitive personal characteristics. Review generated wording and prevent insulting labels. Allow voluntary non-participation. |
| **New pressure created by Random Pick**                   | Player testing suggested greater opportunity for a quieter member, but continued influence from existing group hierarchy. Weighted rotation is described in the poster, not fully verified as fair by the expert test. | Present selection as a temporary opportunity, not compulsory leadership. Preserve the option to pass or disagree. Avoid claims that the feature makes the group fully equal or fair. |
| **A genuine wish to leave being ignored**                 | During user testing, teammates still negotiated after an exit message. Expert testing confirmed private preview and cancellation without posting. | Keep clear user confirmation before posting, and make the underlying wish to leave understandable even when the message is humorous. The bot should not require players to justify leaving. |
| **Accidental posting, unclear public/private boundaries** | Working private previews and reply restrictions were observed, but **HE06** found that rules were difficult to locate centrally. | Explain who can see an action, when content becomes public, whether a response is anonymous, and what happens on timeout. Keep privacy guidance available at the point of action. |
| **Confusing commands and weak recovery**                  | **HE02–HE04** covered inconsistent `/excuse` entry, lost panels in busy chat, and repeated steps for changing categories. The cause of the command error was not established. | Investigate which Discord application owns each command; provide a reliable entry/recovery path; make back-navigation clearer. Do not attribute the fault to code without verification. |
| **Exclusion through confusing language**                  | **HE05** reported some English excuses were difficult to understand; **HE07** showed confusion about *Surprise Me*. These were limited expert observations. | Simplify examples, explain that *Surprise Me* chooses a random category, and check wording with intended users before assuming it works for everyone. |
| **Unnecessary retention of private information**          | The available design and testing documents do not confirm exactly how long the bot stores Discord identifiers, raw traits, or logs. Research recordings and quotations may also contain identifying details. | Minimise collection and retention; verify actual storage behaviour before making privacy claims; do not put identifiable recordings, raw feedback or private participant information in a public repository without appropriate permission. |
| **Discomfort during research**                            | The group-testing plan included staged decision conflict, peer evaluation and early departure. Such scenarios can affect real friendships. | Explain participation and recording, allow withdrawal, minimise interpersonal conflict, and debrief staged situations. Avoid presenting responses to prompted scenarios as spontaneous behaviour or population-wide outcomes. |

## 5. Responsibilities and Boundaries

We take responsibility for **user choice and informed participation within the Pally interaction**. This includes the ability to decline or withdraw a contribution before it becomes public, clear information about visibility, respectful generated content, usable recovery paths, and honest reporting of limitations. **The evaluated Trait Picker flow did not yet meet the withdrawal requirement (HE01).**

We also take responsibility for protecting research participants. Before publishing any materials, we need to verify that interview quotations and recordings are covered by the relevant consent, that personal information is removed where appropriate, and that uploaded files do not reveal unnecessary Discord identities or private group conversations.

There are also limits to what Pally can guarantee. We cannot control how every teammate responds, make everyone comply with a temporary decision-maker, guarantee anonymity within close friendships, or control Discord's platform-wide privacy practices. Recognising these limits does **not** remove our obligation to reduce foreseeable harm.

## 6. Actions and Verification Before the Exhibition

The items below reflect the status supported by the available evaluation material. **They are not claimed as fixed merely because code refinement or final testing was assigned.**

| Priority | Action                                                       | Current evidence-based status   | Verification needed                                          |
| -------- | ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ |
| **P0**   | Let users clear or skip a Trait Picker selection before timeout (**HE01**). | **Open / fix not yet verified** | Choose a trait, clear it, wait for timeout, and confirm it does not enter the portrait. |
| **P1**   | Investigate `/excuse` errors and MerMer / Mermer2.0 command ownership (**HE02**). | **Open investigation**          | Test command and panel paths from ordinary accounts and verify which app responds. |
| **P1**   | Make the panel and latest results easier to locate (**HE03**). | **Proposed / not verified**     | Test all features after a busy chat history without excessive scrolling. |
| **P1**   | Enable direct change of excuse category (**HE04**).          | **Proposed / not verified**     | Change categories within a private preview without reopening or posting. |
| **P1**   | Clarify privacy, auto-submission, reply and expiry rules (**HE06**). | **Proposed / not verified**     | Ask a first-time user to find and explain the rules without moderator assistance. |
| **P2**   | Simplify unclear humour and clarify *Surprise Me* (**HE05, HE07**). | **Proposed / not verified**     | Ask intended users to explain examples and predict the button's behaviour. |
| **P1**   | Verify handling of research data and any bot logs before public documentation. | **Verification required**       | Check consent, redaction, repository contents and actual storage/retention behaviour. |

For exhibition preparation, **Kiki** is responsible for code adjustments, **Arthur** for final prototype testing, and **Elsie** for GitHub documentation. This division of work helps us follow up on risks, but does not itself demonstrate that a problem has been resolved. Status labels should only be updated after the relevant change and test evidence are available.

## 7. Reflection

Our evaluations showed both the value and limitations of a bot acting as a **neutral social mediator**. In the player-group test, Pally sometimes made participation easier by changing the process of interaction, but existing social influence, friendship norms, and pressure to continue playing remained. In the expert evaluation, we found more direct interaction risks, especially the inability to withdraw a selected evaluation before it became part of a public result.

Together, these findings changed our ethical focus from simply making social interaction *more playful* to making it **voluntary, understandable, reversible, and respectful**. Pally should help people express themselves without giving either the group or the system more control over them than they intended. Ethical evaluation therefore continues through design changes and re-testing; we should not describe proposed improvements as completed until they have been verified.

---

## References and Project Evidence

**Ethical framework**

- Ethics for Designers. [Ethical Disclaimer](https://www.ethicsfordesigners.com/ethical-disclaimer).

**Existing team Wiki pages**

- [[Home]] — exhibition poster and pamphlet links.
- [[Literature Research]] — social compliance and related academic research.
- [[User Research: Interviews]] — interviews and affinity analysis.
- [[Requirements]] — experience and functional requirements.
- [[Designs]] — concept and interaction development.
- [[Prototype]] — prototype and usage information.
- [[User Testing Plan]] — comparative group-testing scenarios.
- [[User Testing Findings]] — user-testing themes and evidence.
- [[Groupware Heuristics Evaluation]] — observations about group interaction.
- [[Heuristic Evaluation Plan]] — expert task instructions.
- [[Heuristic Evaluation Results]] — detailed HE01–HE07 evidence and priorities.
- [[Stand-up and Meeting Records]] — project progress, including Meetings 9 and 10.

**Evidence note:** The user-testing and poster documents should be checked for consistency in how participant numbers are counted before using a single participant total in public reporting. This page does not rely on a combined sample-size claim. Findings are reported as qualitative, context-specific observations.