# 2026-12-18 WG AP Suite Call

Meeting held 10:00 Eastern Standard Time (**15:00 UTC**)

## Attendance

 - Darius Kazemi
 - (@) bumblefudge (.com)
 - [Evan Prodromou](acct:evanprodromou@socialwebfoundation.org)
 - [Jeremiah Lee](acct:Jeremiah@alpaca.gold) (until 16:00 UTC)
 - Matthias Pfefferle
 - David Roetzel
 - a <trwnh.com> (they/them, scribing)
 - Emelia Smith

## Agenda

1. Introductions, Code of Conduct
2. FPWD status
3. PRs to review
 - Remove repeated/redundant requirements for retrieving objects from S2S https://github.com/w3c/activitypub/pull/714
 - Fix various typos in Outbox (#494) https://github.com/w3c/activitypub/pull/712
 - Fix misleading code tags around "item" (#481) https://github.com/w3c/activitypub/pull/710
4. Readthrough notes (EP)
5. Continue AP suite group read through
  
## Minutes

### FPWD

Workflow seems to have been installed but changelog not included still?

### PR review

#### Remove repeated/redundant requirements for retrieving objects from S2S https://github.com/w3c/activitypub/pull/714

- Evan: Any text with full Accept header is long to read, helpful to not repeat
- Evan: Class 2
- bumblefudge: Accept header -- should it be left in or removed?
- Evan: It's possible to use on a POST request but weird.
- Emelia: Multipart requests could use this?
- No objection to class 2

#### Fix various typos in Outbox (#494) https://github.com/w3c/activitypub/pull/712

- Evan: Class 3, correct but change to normative text
- No objections to class 3

#### Fix misleading code tags around "item" (#481) https://github.com/w3c/activitypub/pull/710

- Darius: Class 2, user-facing text
- No objections to class 2

#### misc

- David: Are we at risk of losing some PRs due to the holidays?
- Darius: We can pause the timer during the holidays maybe?
- Evan: Note that activity on the repo is fine and welcome!

### Readthrough notes

https://github.com/w3c/activitypub/issues/715

- Evan: Readthrough notes exist in socialwg/meetings; did we make issues for points raised?
- Darius: I think a raised some, but we can look through again

### Mailing list summaries

https://github.com/w3c/github-notify-ml-config

- Emelia: allows people to miss meetings while still staying informed, as well as keeping up to date with changes
- Evan: Would help with async participation! We do a lot of public-facing work.
- Darius: It's all public, yeah -- and highly relevant to CG as well, the CG can decide to keep receiving summaries for activitystreams and activitypub. WG can implement these repo summaries for its own mailing list.

#### Tangent on CG domains

- Emelia Smith: I'm actually looking for the appropriate organisation to transfer socialcg.org and swicg.org to some other person or organization to shepherd those domains. Some funding in CG Trust and Safety TF. Could also have OAuth server for HedgeDoc authentication to prevent manual user creation.
- Darius: This seems in purview of CG, probably reach out to chairs like Johannes to get this moving. Something to put on his plate
- Emelia: Who do I transfer it to?
- Darius: Johannes can probably figure that out

### Continuing AP readthrough

Continuing from 2026-11-13, start with section 6.11 delivery https://github.com/w3c/socialwg/blob/main/meetings/2026/2026-11-13-WG-AP-suite.md

#### 6.11 Delivery

https://w3c.github.io/activitypub/#client-to-server-outbox-delivery

- a: SHOULD implies you can use some other unspecified delivery algorithm
- Evan: redundant wrt Section 7.1.1
- Jeremiah: it's circular logic
- Darius: It's a S2S thing anyway, it should all be in S2S. Could we just nuke this section?
- Evan: Another good point is to link terms to definitions in our spec. Link "federated server" to the definition in conformance profiles
- bumblefudge: The pointer might be a helpful reminder for anyone implementing an outbox and only reading Section 6
- Emelia: An alternative is to integrate 6.11 into earlier in Section 6.1 for addressing
- bumblefudge: she's right, it's first in S2S, but 11th in C2S 

#### 6.12 Uploading Media

https://w3c.github.io/activitypub/#uploading-media

- Darius: put thing closer to reference
- Evan: Christine wanted us to include some kind of media upload. The wiki page is not normative spec text. https://swicg.github.io/activitypub-api/basicprofile#media-upload attempts to define this more normatively. Note that it has been 10 years since the original text! Should address this before 1.1 finalizes.
- bumblefudge: see also DanSup's C2PA FEP draft: https://codeberg.org/fediverse/fep/src/branch/main/fep/5837/fep-5837.md and Helge's descriptive/retro-spec would be useful: https://codeberg.org/fediverse/fep/src/branch/main/fep/1311/fep-1311.md
- Emelia: While it would be good to have this, isn't this out of scope of 1.1? Current section is non-normative and you would be making it normative.
- Darius: My intent as a chair is to limit the scope. Could do it in a 2.0? Otherwise open to discussion.
- a: two points -- 1, we use normative MAY in non-normative section. 2, there is a tension between "uploading media" and "uploading media with an activity skeleton". christine's wiki page is the latter. the former can instead be done in many many many many different ways out-of-band.
- bumblefudge: also concerns about provenance? authorization? we can't fix media until v2
- Emelia: as this stands i would be in favor of removing the section entirely; if/when it gets defined, we can re-add it. CG can work on it and let it bubble up to WG
- a: We could also move it to endpoints if/when it gets formally defined
- Evan: Instead of 6.12 in C2S we can move it to an appendix?
- Jeremiah: Having an official way defined doesn't exclude there being other ways. This seems important enough and a common enough use case to define officially. 
- Darius: For 1.1 I like the idea of moving it to an appendix.
- Emelia: CG pre-drafts aren't referencable by WG drafts are they? 
- Darius: Correct, it would need to reach FINAL report status.

Pull request: https://github.com/w3c/activitypub/pull/717

#### 7 Server to Server Interactions

https://w3c.github.io/activitypub/#server-to-server-interactions

- bumblefudge: Like should be capitalized?
- ... should have dashes
- ... if we remove 6.11 then we should add a 5th trigger?
- Darius: This whole section is quite confusingly written. I have lots of individual notes but I don't think any amount of line-by-line editing is going to clarify this section. "What's a social graph", for example? Someone reading Section 7 wants to know more about federation probably? I'm in favor of a full rewrite.
- Evan: We should clarify "receiving servers interpret" rather than just "servers". Whose responsibility is it to initiate delivery? Interpret at the actor's inbox, or does it just need to check some stuff? Some of the implicit delivery stuff should be emphasized explicitly. Addressing on the activities for example. Objects. Requirements on different types; we should move those requirements to those sections instead of bundling them into one paragraph.
- a: Announce activities left out from that paragraph, too. Delivery triggers says the same thing 4 times in a row. I agree with a full rewrite but how do we handle this with our atomic PR workflow?
- Darius: A complete rewrite of one section is one big atom! Purpose of review should be whether it works or doesn't.

### AOB

#### PR atomicity and dependency timeline

- a: What do we do about PRs that require other PRs to be merged first? If we're running up against a tight timeline for getting AP 1.1 out then that could limit which PRs make it in time.
- Darius: The atom is a line or paragraph or section, not necessarily 1 issue only, but use discretion on whether a smaller change can get through more quickly vs a more contentious or larger change. If there are any doubts, ping me!

## Action items

- Darius: CI not updating WD in place
- Darius: Summary bot for the WG mailing list, including our 7 core specs https://github.com/w3c/github-notify-ml-config
- Darius: investigate installing bot that comments when PRs overlap, something like https://github.com/github-community-projects/pr-conflict-detector

### Readthrough issues raised

- Section 6.11 Delivery could be removed entirely in favor of Sections 7.1 and 7.1.1, or otherwise merged into Section 6.1 https://github.com/w3c/activitypub/issues/718
- When we use terms, we should link to their definitions like with respec [= =] syntax https://github.com/w3c/activitypub/issues/719
- Section 6.12 shouldn't be there; it should be removed or moved to an endpoints subsection or to an appendix https://github.com/w3c/activitypub/issues/716
- Section 7 should be entirely rewritten https://github.com/w3c/activitypub/issues/720

Pick up next time at 7.1 Delivery.
