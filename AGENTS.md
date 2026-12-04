# Working on Orexis

A society of self-interested agents that bid for a scarce resource. The v1 domain is plant
watering, but the domain is a plug-in — plant/water language is the example, not the
architecture.

Read [`knowledge/index.md`](knowledge/index.md) before changing anything structural. It is the
durable "what and why"; the code follows it, not the other way round.

## Use the OKF skill for anything under `knowledge/`

`knowledge/` is an **Open Knowledge Format v0.1 bundle** (https://okf.md), not a docs folder.
Invoke the `okf-open-knowledge-format` skill when adding, editing or checking documents there.
If it is unavailable, the rules are short enough to follow by hand:

- every concept `.md` has YAML frontmatter with a non-empty `type`, plus `title` and
  `description` — and a `domain/` page whose word the T-Box carries binds it with `term:`,
  which `tests/test_knowledge.py` holds to what the ontologies (ours vendored under
  `tests/fixtures/vocabularies/` for the external ones) actually declare. **Seven types, and the one to reach for is the one that answers what KIND of
  thing the page is:**

  | | |
  |---|---|
  | `Decision` | why the code is as it is. Closed by nothing; superseded or amended |
  | `Domain Concept` | a **thing** in the model — a claim, a good, a step, a world |
  | `Process` | something that **happens**, with phases and an end — an auction, a round, onboarding |
  | `Role` | a kind of **principal** with something at stake — an agent, a supplier, a dealer |
  | `Service` | a part of the implementation that **holds logic** — the deliberator, the revision seam |
  | `Repository` | a part that **passively holds data**, scoped to one agent — the belief base, the imaginarium |
  | `Runbook` | how to **operate** it |

  The split was asked for by the pages: `auction` opened "an auction is a PROCESS", `bid-matching`
  called itself "the STEP that…", `onboarding` "the PHASE between…" — three pages naming their own
  type in prose because the field could not hold it. **A type that falls to one member is a type
  to fold back**, not to defend: `Capability`, rule 2's unit, fell to none once the dictionary was
  filed by package, and folded (#828); the rest stand at 48 / 3 / 8 / 8 / 3, concept to repository in
  the table's order, counted when the roles came (#927);
- a **decision** additionally carries `status` (`accepted`, `superseded`, `superseded-in-part`)
  and `timestamp`, and a superseded one carries `superseded-by`. **No other type carries any of
  those**: a concept, a process, a role, a service and a repository have no state to be in,
  being either current or wrong. `stage` and `tags` are
  gone — `stage` said `v1` in every record, and `tags` had 147 values of which 86 were used
  once and nothing read any of them;
- **quote or fold anything with a colon in it.** A `description` reading `on one axis: the
  agent asks` is not valid YAML, and 27 files were unreadable to every OKF consumer while
  passing the vendored check, which greps rather than parses. Use `>-` and indent;
- `index.md` carries **no** frontmatter — it is navigation, and its title is its heading. Only
  `knowledge/index.md` may declare `okf_version`;
- **an index entry is the claim, not the abstract** — 26 words is the cap, the abstract lives
  in the record's own `description`, and the argument lives in the record;
- validate with `./tools/validate-okf.sh knowledge` — vendored from the skill, because a gate
  that only runs from one person's home directory cannot be run by a fresh clone or by CI. It
  checks the OKF spec and nothing about THIS project, so do not edit it: the project's own
  rules are `tests/test_knowledge.py`, which runs under `pytest` and fails on unparseable
  frontmatter, an orphan document, a dead link, an over-long index entry, or a document naming
  a path that is not on disk.

**`knowledge/domain/` is the shared dictionary, filed by the package that owns each word** —
`kernel/`, `journal/`, `metrics/`, `sensing/`, `transport/`, `belief/`, `prediction/`, `planning/`, `execution/`,
`speech/`, `translation/`, `llm/`, `coordination/`, `market/`, `actuation/`, `courier/`, `draw/`, `onboarding/` — and `tests/test_knowledge.py` holds a page to
live terms in its folder's namespace, so retiring a term fails until its page follows. A record
stays in `knowledge/decisions/` while something current cites it; 0.1.0's are filed under
`decisions/0.1.0/`. **And a term is defined before it is used.** The
pages there fix what our words MEAN — step, gap, imaginarium, capability, action, lot, venue
— and a discussion, a commit message, a docstring or an issue that uses one of them uses it the
way its page does. **If a change needs a word the bundle does not have, write the page in the SAME
change, first.** A word used before it is defined is a word everyone defines differently, and the
definitions never meet. This is the discipline
`tests/test_knowledge.py::test_no_two_domain_pages_state_the_same_claim` already enforces between
pages — one claim, one owner — applied to the vocabulary itself.

**A concept is defined once and then used by its name — ubiquitous language.** A page grounds a
word in prose, and that prose is where the meaning lives; every later use — a page, a commit
message, a docstring, an issue, an answer to the sovereign — uses THE WORD, never a synonym and
never a paraphrase. A plan is steps, so a plan is not a "chain" and a step is not a "move" or a
"link"; a precondition is not "what the rule read" once its page has said that is what it is. A
synonym is how one concept becomes two: a reader meets both words, looks for the difference, and
the definitions drift apart from there. The one legitimate second name is the term's — the page
says which IRI it is bound to, and code speaks the term where prose speaks the word — and where
a page and its term disagree that is a debt to settle, not a licence to alternate. One was
settled by that rule: the precondition page was bound to a term of another name, so a step's own
facts had two names in one repo, and #580 renamed the term and every identifier that read it —
leaving no dangling spelling, which `tests/test_layout.py` holds these documents to.
A word with a SECOND meaning is not that debt: a rule's premises and a capability's premise are
their own concept and keep the word. A synonym found in a page is fixed in the page, not
tolerated by the reader.

**One concept, one article.** If a page turns out to define a second thing, that thing gets an
article and the two link — ownership is then structural, and there is nothing to keep in step.
Three clauses make that workable, and each was learned by getting it wrong:

- **Where an owner already exists, POINT — do not extract.** Extraction is for a claim that has no
  page yet. `capability.md` restated capability-aware validation, the materialised closure and
  "refusing to start is not self-report" before the gate objected; all three already had owners,
  one of them a page written in the same commit.
- **A pointer that restates is a second owner.** A stub saying what the other page says has not
  moved the claim, it has copied it. Say what THIS page does with the thing, and link.
- **A relationship can be the concept**, and the test is whether each half stands alone.
  `means` and `lever` split because each looked like it had content of its own — a means was
  the joint three subsystems met at; a lever was an instance whose absence removes a row. Both
  folded in the end: `means` into `action` when the three subsystems became one node, because a
  joint between one thing and itself is nothing (the-action-is-the-kind), and `lever` into the
  BINDING when an action came to declare what it takes, because "the instance in the `via`
  column" is not a concept once there is no `via` column (an-action-takes-parameters).
  `model-and-unit` does not split: its whole content is what a unit inherits from its model, so
  two pages would each have to restate the relationship, and the gate would refuse them.

The gate is `tests/test_knowledge.py::test_no_two_domain_pages_state_the_same_claim` — overlapping
runs of eight words between any two domain pages, capped at four. It does not care about topic,
only about restatement, which is the thing that rots.

**Durable knowledge goes in the bundle, never in a new README.** `domain/` says what a thing is
and how to use it; `decisions/` says why a choice was made and which seams it leaves open. The
READMEs (root, `firmware/*/`, and one in each crate) are entry points and stay, but do
not add more for design knowledge. **A crate's README is an index card of its package**: what it
does in a sentence, which role loads it, what starts it, the activities it starts and what each
ends saying, and a link to its dictionary. It defines no word and argues nothing, and
`tests/test_layout.py` holds it to every activity and every trigger its `ontology.ttl` declares.

**Reconciling the bundle is part of the change, not follow-up.** After changing behaviour, grep
`knowledge/` for claims the change made false and fix them in the same commit. A stale decision
record is worse than none, because it is still cited.

## Principles, one line each

**This is the default place for what a change taught, and a decision record is the exception.**
Most work ends with a line here plus a commit message; a record is for the rarer case where a
real alternative was weighed and refused, and the argument has to survive. A principle earns a
line when it would have changed a decision, and it stays one sentence — if it needs a paragraph
it is a record wearing a bullet. The commit messages carry what each change did and why, at
length; a line here carries only the rule, and names the record or the issue where the argument
lives. The file was 18,000 words once, and every coding session paid for all of it.

### Words, records and the bundle

- **An RDF URI beats a homemade id for referring to an agent**; the one short string left is the
  one that must also be a broker principal, a bucket, a container and a directory — and a sensor
  or a subject goes by the local name of its IRI in the series, since a stated id equalled it in
  every world and was missing in the one that mattered, which got no readings dashboard (#885).
- **A term nobody reads is annotation**, however many instances state it.
- **A word is held to every instance of its concept, not the first** — `Drift` fit the drying and
  neither the rain nor the dose, which three pages had taken to calling a flow, one concept under two
  words; it is `prediction:Flow`, system dynamics' word, and a clock, a bench and a definition still
  drift (#998).
- **A word used before it is defined is a word everyone defines differently** — `duty` ran to 64
  code sites and 13 pages, meaning `obligation` all along.
- **Desire is bouletic, obligation deontic, availability alethic, freshness epistemic** — different
  logics rather than strengths of one, so an unmet want is a gap and an unpaid debt is a breach.
- **A repository holds data and a service holds logic**, and a thing that decides nothing is a
  repository's support function; deciding nothing is the finding, writing no graph only the hint.
- **A repository is a collection of domain objects, not a store, and nothing here is one any
  more** — `Wants` and `Desires` became functions over a store; `Store` is infrastructure.
- **Verify a claim in the bundle against the code before repeating it**; nothing gates prose
  against the thing it describes, and a dictionary nothing holds to the code rots in the present
  tense (the-knowledge-is-filed-like-the-code).
- **A rename is done when the suite says so**, not when the thing you grepped for is gone.
- **A word-boundary sweep bites a hyphenated slug and a variable named after the word** — hold out
  the words that merely contain the letters first, and let the parser and the suite find the rest.
- **Search every tree that loads the vocabulary before calling a term dead.**
- **A record earns its place by refusing something**; "we could have not done it" is not an
  alternative, and a record is engaged by its premises, not cited by its conclusion.
- **A graph class is named for the rows it holds, may not say how a graph arrived, and a retired
  spelling may return with a different claim** — a second spelling for one thing is the synonym
  the dictionary refuses.
- **A package's words are the package's, however long the kernel spoke them** — `market:dischargedAt`
  is the market's, and the kernel names no word of it (#635).
- **A term belongs to the package that owns the concept, and the kernel keeps what packages meet
  at** — `orexis:Action`, `orexis:takes` and `orexis:ForecastGraph` are the kernel's; one word is
  one concept, so `planning:spent` and `planning:costs` are two.
- **The kernel speaks no SOSA or SSN, and a word two packages seem to meet at is lowered only once
  the second is shown to need it** — the margin went into the kernel so prediction could read it,
  and prediction needed none, a predicted number having no instrument's noise (#944).
- **The core's word has priority, and a package speaks around it** (#640).
- **"Ledger" is the market's word, for the book of what an agent owes; the intentions are called the
  intentions.**
- **Never count what a class answers for** — a test that asserted eight public graphs meant "as
  many as there are today" and went red over a change it was not about.

### Desires, wants and the derivation

- **A search is never handed a DESIRE** — what is pursued is a WANT derived from one, with a
  binding of its own; the desire is universal, the want existential and one-shot (#618).
- **Nothing stands between a desire and a want** — `derive_wants` judges every desire at the present
  and at each foreseen instant and mints a want per cluster of what the met-tests read unmet, in one
  function; `scope_actions` writes the scopes as planning starts.
- **A want exists because its desire read unmet, so the same rows withdraw it** — against the whole
  decomposition, present and foreseen; a want a plan is walking is kept whatever its desire reads.
- **A want is judged by its met-test, and nothing scores a world by degree** — the search sees no
  partial progress, and the met-test is the one judgment path.
- **A met-test asks the state the agent believes its subject in, says it once per way of failing,
  and tests no topology** — the bed is believed dry, never a reading below (#944); a test that walked
  the topology would be met by moving the sample off the subject.
- **A want is authored positive and the kernel writes the negation** — rows are existential and a
  want universal, so one compiler turns the shape inside out, held to the judge by parity.
- **The desire owns the term and the package owns the COST** — what the pattern means and that the
  estimate never overstates are promises about the package's own actions.
- **A want's estimate is the desire's with `$this` bound to its instance, and `$this` stands where a
  name and a variable are both legal** — a pattern's subject or a `BIND`'s argument, never a projection
  or a `GROUP BY`; the desire's sum over every parcel read six for a want about one, and the other
  van's drive tied the frontier (#893).
- **Nothing ranks a want before the search that could rank it** — `Planner.plan` searches every
  want it is handed, and what compares a thirsty fern to an overdue debt is what their plans cost.
- **A want states no time semantics of its own** — the KIND is its type, the INTERVAL its graph's
  period, the INSTANT `planning:holdsAt`, the FAMILY its graph's classification (#681).
- **A kind is a type, not a binding**, and **`planning:Want` is not a subclass of `planning:Desire`**
  — the closure is materialised at genesis, and the axis only made `?d a planning:Desire` match both.
- **Standing versus occasioned is the axis, and who wrote it is provenance** — three worlds ratify a
  WANT directly, and it is handed to a search like any other.
- **A want is one-shot and carries where it has got to; a desire has no stages** — each state
  written by whoever DECIDES it, never inferred, and a terminal state is an invariant (`Done` is
  never left) rather than an ordering rule.
- **Deciding a thing is finished and clearing it away are two acts** — `forget_wants` is garbage
  collection over whatever is `Done`, on the pass.
- **What was foreseen may arrive early, and the present outranks the instant** — a cluster unmet
  now whose want still stands over a stretch ahead is minted again from the present, same name, unless a
  plan for it is walked, which stands as placed; the binary's derivation left it where it stood, and a bed
  believed dry between two plannings on two threads was dosed an hour on (#1256).
- **A cluster a standing want is already about is that want's** — a coupled want's instances come
  met one at a time, and the one still astray minted alone was a second plan down the same cells,
  seen the day a walk first spanned passes (#901).
- **A want is weighed in the ground holding at its instant, and a pass searches the wants holding
  at any instant it can see** — weighed in the present, a want minted for a foreseen crossing read
  met and was withdrawn in the pass that minted it, every pass, and the forecast never became a
  dose (#858).
- **A fallback is held to the case it was written for** — one want about everything a desire is
  about is for a desire UNMET NOW whose select yields no rows.
- **A want somebody else sourced is still an INSTANCE under a standing desire** — a host holds
  *no unanswered calls* over its venues, and the call is the row that desire is about.
- **A capability that asks for a derivation is not minting** — the ledger writes a debt and its
  prediction and calls `derive_wants`, so a claim arriving is a want arriving.
- **A desire is met when a shape holds or unmet when a select binds, one of the two, and `weigh`
  judges either** — `planning:unmetWhen` was declared, carried onto wants and compiled since #468
  and weighed by nothing, so the two-vans aversion shipped as a shape named for the good state
  wrapping the select of the bad one (#892).
- **A shape over instances says each block is about `sh:this`, and two instances are one want only
  where a constraint can make their plans collide** — a witness about nothing joins every cluster; one
  mind's two parcels on the lane are one want, 328 candidates where a van alone costs 20, since on a plane
  two vans can always meet (a-parcel-astray-is-a-want-of-its-own, constraint).
- **One mind couples the wants a constraint can make collide, and searches them as one** — a
  constraint's footprint, read over what the actions can REACH from the present (off the common
  beliefs alone, as a scope's is, it is grid-blind, measured), says which wants' plans may interfere; those are one
  cluster, one want, one search, optimal for both by construction, and the constraint is weighed in
  every possible world, one that violates it being impossible; a walking want is reconsidered when a want
  the footprint couples to it arrives; two minds optimize alone and meet by what they sense and say;
  sequencing the elder plan as the younger's ground was refused as the two-minds tool used on one
  (#567, one-mind-couples-the-wants-a-constraint-can-make-collide).
- **Where defecting pays, a resource has an owner who issues and checks claims; where a collision
  harms both, peers keep a convention, and a symmetric conflict is settled by lots drawn by commit and
  reveal** — nobody owns a cell, so a van in range asks what its constraint reads and a peer answers
  only under a constraint it shares; a market lot, a reservation table, a rank and telling the whole
  route were refused (#568, two-minds-meet-by-saying-their-routes-and-drawing-lots-on-a-conflict).
- **State two plans share couples their wants only where a constraint is stated over it** — one
  driver both parcels' plans move was two wants, and a walk that drove a van its driver had left,
  until the world held that a driver is aboard one van: a constraint no plan breaks, held for its
  footprint over the reach (#903, `world/driver/`).
- **A desire weighed in a ground and a want weighed in a possible world are one judgment at two
  grains**, and `planning:Weighing` carries the `planning:violation` rows for either — and a desire
  is weighed in grounds alone, to mint; nothing weighs one against a plan.
- **A constraint says a world is possible and a met-test that it is desired, and an impossible world
  is never repaired** — `planning:Constraint` is its own kind, stated by the world in a desire's words,
  weighed in every possible world the scope's actions can write it in, and a world violating one is
  `planning:impossible` on its own row, the want's weighing of it bare; a present violating one is a
  contradiction said in the log and refused by `orexis-onboard`, never a want; the aversion that was
  the dispatcher's desire was physics, and a desire's bound over worlds and an executor-held resource
  were both built and refused (#902, constraint, one-mind-couples-the-wants-a-constraint-can-make-collide).
- **A derivation asks nothing the met-tests do not answer** — how far ahead the agent sees is the
  horizons each flow predicts at.
- **The holder's own IRI is never part of a trouble's key** — the one constant of an agent's world
  tells two of its troubles apart from nothing, and keyed by it an observation and the prediction's
  copy of it were two wants under one name, two roots, and a plan placed twenty minutes out; it fell
  out of the key by the every-scope rule only while every shipped world was one scope (#908).
- **Two readings of one met-test are not a duplicate when the compiler, the source and the cache
  all differ** — the derivation wants witnesses and caches nothing; the kernel lifting a ratified
  want wants a boolean and caches per want.
- **A criterion is an argument, never a name** — `find_wants(store, desire=…, derived=True)` says at
  the call site what five Spring-Data finders hid; the one distinction worth a name is the answer's
  SHAPE.
- **A model is a Python type only where something READS its fields**, and **gets its own file when
  it is cheaper alone** — `Want` is both; `Desire` was built from a query and discarded.
- **The function that decides a thing owns writing it, and a read only reads**; a read over stored
  rows is handed a store, a read over contributed answers the agent, and a read is handed a store
  and nothing else because an agent id is another aggregate root's identity.
- **A long-lived object and situational data about it is one shape three times, and only
  testimony is kept** — the observation is stored because it IS the premise; a judgment and a step
  are conclusions whose premises are stored.
- **A synchronous twin of a pass is a second pass, and it drifts** — one pass the runtime and a
  test both call (the executor's `tick` and `drain`) is what stops that.
- **A pass begins in one place, and judging happens once in it** — `Planner.plan` derives every
  pass, so no row goes stale for want of a re-judging.
- **The layer that waits does the waiting, and a package has ONE way in** — a module keeping its own
  timer has rebuilt the middle layer inside a capability (a-package-starts-itself).

### Planning: the search

- **A plan is placed at the instant of the root it was found from, never by subtraction from a
  deadline** (#625), and **what a search may see at a future instant is the instant's to say** —
  a round is a graph holding during its period (#620).
- **A round is the allocation under scarcity, and what makes buying available is a fact that holds
  at the instant the search stands at**; a plan waiting at its last step is in progress.
- **A ceiling on compute is stated in the unit the search spends** — a budget of worlds, sized from
  a measured cost per fork; a search the budget cuts short is finished by the passes after.
- **A prune is only as good as when its bound arrives** — an admissible estimate refused nothing
  under breadth-first and sixty percent of the courier's forks under best-first.
- **An estimate counts every step the want is certainly owed, not only the ones that move** — the
  courier's counted drives and not the pick or the drop, admissible and loose by two at the root,
  where fourteen of the twenty-four weighings laid at the one scope's door were its slack (#898).
- **The estimate rides on the weighing, and the frontier is A\* by reading it** — `planning:remaining`
  is written where the world is weighed; a want with no estimate is uniform-cost.
- **An action that touches nothing the want reads is never simulated, and the closure is what makes
  that safe** — closing backward through preconditions keeps the bid that makes the dose possible.
- **A scope's worlds admit the scope's actions alone**, a want is placed by what it reads that some
  action can CHANGE, **a type pattern reads its CLASS**, and **a partition of the vocabulary belongs
  to the store, not to an agent**.
- **A scope is a predicate on a KEY, read per filling off what the world alone binds** — a pump and a
  heater writing one predicate on two readings are two scopes by the property each is keyed by, one
  again where a lever reaches into the other's; a term places a want only where its predicates place
  it nowhere, since the puzzle's peg is a cell the van drives to (a-scope-is-a-predicate-on-a-key).
- **A scope admits a FILLING, not an action, and a scope's imaginarium holds the scope's readings** — a
  heat lamp's heating of a cold frame is admitted in the frame's search alone though the action is the
  bed's air's too, a head
  is checked as it is taken in the beliefs, where every scope's readings are, and a reading keyed by another scope's term crosses
  into no imaginarium but its own, so a world is one percent of the present and a sensor added
  elsewhere adds nothing to it (`world/greenhouse/tests/test_scaling.py`).
- **A filling is what the world can take an action WITH, so a row leaving unbound a parameter the
  world alone decides is none, and an empty scope is not free** — the allotment imports the heating
  and holds no heater, and its two scopes that admitted nothing cost half of every pass (#913,
  a-scope-is-a-predicate-on-a-key).
- **A member is in every scope it falls in, and a reading, a witness and a want are placed where
  the scopes of what they name MEET, as subject, predicate or object; a member of every scope tells
  nothing** — the bed is the pump's and the heater's, the soil both pumps', a reading naming both the
  one pump's, and a subject belief names its bed as its subject alone (#944); so two beds each
  with a pump are two wants under the grower's one desire, each keyed by its bed off the violation's
  offending value, since the shape cannot say which bed came down its path
  (a-scope-is-a-predicate-on-a-key, `world/greenhouse/tests/test_two_beds.py`).
- **A variable in predicate position writes what a `VALUES` block in its own text binds it to, and
  anything only where nothing bounds it** — the one range the scopes honour is SPARQL's own.
- **A footprint reads a text as the common beliefs answer it, so a pattern only the agent's own store
  binds is read as absent** — kept, the self's anchor led rdflib's order, reordered the OPTIONAL
  chain a filling is asked as, and filled the greenhouse's dose with the heater (`footprint.parseable`).
- **What a fork may skip is bounded by what a rule may READ, never by what a step changed** —
  narrowing was measured and not taken, since a real pass forks for 0.1% of itself (#662); since #953
  a fork copies what a writer can change and every rule still reads the rest, beside it.
- **A ground holds what its scope's writers can change, cut out of every graph a search reads, and a
  world reads what is left beside it** — effects, transitions and predictions say what changes, never a
  document's kind; a pattern may over-match and never under-match, the two parts share no triple, and a
  refresh takes the cut back with the graph it was cut from (#953, changeable).
- **A rule does not say which world it reads; the list the runner builds says it instead** —
  `GRAPH $state` was one package claiming what every other package's actions can change (#666).
- **A/B on this bench is alternated within one session or it is not a measurement** — the Pi drifts
  twofold between invocations (#666).
- **A level is a vocabulary, and the hierarchy is found in the rules a world combines** — a step
  whose predicted fact a bridge concludes is refined, and nothing marks an action abstract
  (the-hierarchy-is-found-in-the-rules); **a step is refined only where it would be fictive**, and
  **a refined step's goal below is the world it lands in, not its diff**.
- **A step kept below is refined ahead of its turn, and its want begins where the plan before it ends** — the
  want's graph holds from that instant and a ground is laid there holding what the plans below still change, so it is
  searched as any want is, from the ground at its instant, while the steps before it are walked; a step is taken once
  the plan below it exists, and a plan found ahead is not walked until the step it keeps is taken; the whole plan
  before the first step, a figure for how far ahead, and a want begun in a possible world were refused
  (the-hierarchy-is-found-in-the-rules, refinement).
- **A step kept below is given its patience from the end of the plan below it** — given it from its own landing, a
  move two minutes of drives carried out failed as they ended, and the plan above was found again after every move,
  which a test counting refinements did not see.
- **Where a want kept below begins is where its search starts, no instant to land by** — read as one, every world of
  a search ahead landed late and its frontier went by the soonest landing, not the cost: twice the worlds for the
  plan a search from the present finds, a pick and a drop taking no time, and the tower's walk took three times
  `main`'s (`weigh`, refinement).
- **A world weighed for a want that has not begun is never the present, and the ground a want kept below began at
  is no ground ahead once it is not laid again** — a search from a ground ahead came back over the present in a yard
  of nine cells and the present was handed its worlds; and such a ground one planning laid and the next did not held
  for ever, so a step was forked from it; taken back for every ground laid ahead, the lane's couriers no longer
  parted, so the grounds a landing or a forecast laid still stand, a debt (cone).
- **What stands beside a ground is asked once the changeable is cut out of it** — asked before, where the van stood
  was beside every ground, and no ground laid again while a plan was walked kept what was imagined from it (cone).
- **A method is walked, never searched**, and **a plan that worked is kept, and the world verifies
  it, not a search** — every step is checked when it is taken.
- **A step is an action PICKED for execution** — a world merely ADMITS one per action per legal
  filling and the search picks (a-row-is-a-step); **an action declares what it is filled with, and
  the kernel names no column** (an-action-takes-parameters).
- **An action is a precondition, an effect and an implementation, and the effect is a transition**
  — rules that delete and insert, applied once in the world planning forks, on the machine belief
  revises with (a-transition-changes-the-state-and-an-inference-only-concludes).
- **An effect is one declaration** — the diff the search planned on rides on the step and is what
  the world is held to; **a kind said by absence is a kind two readers disagree about**.
- **Deliberation is on triples, and a number is not special** — the core compares triples and
  interprets no literal; **an interval is how this project says it does not know, and membership
  in one is CRISP**.
- **A step is sized when it is taken, from the present, and the search only says the state it
  reaches** — an action takes the subject, and the `execution:Command` reads its latest observation
  over the beliefs and the percepts holding as the step is taken: with a flow, the one reader of a
  reading's number (#944).
- **A step lands when the world can SHOW its effect, and a landing is a BAND** — the least and the
  most, so a dose lands within a cadence of the step, a market act when its round's window closes,
  both ends agreeing; declared as nothing, a step landed the instant it was taken and failed a
  patience later. **A `landsAfter` text that will not parse is read as nought**, so probe a
  declared figure on the plan it places, never only on the outcome.
- **A possible world holds over the period its path's bands sum to, and a step carries both ends**
  — the executor looks from `landsAt` and gives up a patience past `notAfter`
  (a-landing-is-a-band-and-a-world-holds-over-a-period).
- **A world is forked from the ground holding at its earliest landing, with the path replayed
  there** — forked from its parent, a fill landing after a predicted drain read eleven where the
  world would read nine; a landing straddling a boundary is judged at its earliest alone, a seam
  until a world is planned wrong for it.
- **A step predicts its effect's change alone, never what the ground moved between its parent's
  period and its own** — a world forked in a later ground says what its effect changed there before
  that ground goes, since diffed against its parent every drive carried the other van's next cell,
  wrote it fictively and was held to it (#919).
- **A step lands as long after it is taken as its plan placed it after its opening.**
- **An achiever landing by the want's instant beats a cheaper one landing after it, and a world past the
  want's lifting is refused** — late is the EARLIEST landing after an instant still ahead where the want
  is the agent's own, the LATEST where it is an obligation, someone else's desire told by provenance
  (`orexis:Received`); a late one is ranked soonest first, a late dose beating none; a candidate reaching a
  known world sooner by that order is no repeat; and a reopened want's instant is where its search starts,
  no deadline (#596, a-landing-is-a-band-and-a-world-holds-over-a-period).
- **A plan lets time pass only by `planning:Wait`, the planning package's one action, in every scope**
  — it lands at the next ground whose identity differs from its own — a ground being the present with the predictions applied over its period, and its identity its hash within what is read, so the wait coins no concept — and is a move though no effect
  ran, while any other effect that comes to nothing stays no move; the courier's own wait was built
  and refused, since it could not outwait a stretch longer than its band (#920, wait).
- **A want's view is parsed off its met-test, never declared beside it**, and a want spanning
  scopes is searched in the first of them.

### Planning: the imaginarium

- **What a pass worked out about a world for a want is a WEIGHING, and the frontier is a query** —
  a candidate passed over is weighed too, so a pass can be continued.
- **A pass weighs its grounds, and a candidate is weighed where it is taken** — weighed in the pass's
  own loop, the candidates a budget left untaken were never offered to the expansion.
- **A possible world is kept, and its diff was a memo** — a world's readings are a handful of quads
  against the thousands a pass copies once (#481).
- **The one function over TWO stores is the filling of a possible world** — narrowing what crosses
  fails silently, since a pattern reaching a graph nobody copied returns an EMPTY RESULT.
- **A function over the store is handed the engine and nothing else**, and **a function of the
  planning package starts in the store and ends in it, taking the names of what it is about** —
  `weigh(store, want, world)`, `take(store, candidate)` — who is asking is no name, since a text
  asks the self.
- **The planning package is a star, not a chain** — the `Planner` sequences the acts, an act calls
  no other act, and what one needs of another's work it reads off the rows the other wrote.
- **A module named for an act exports that act alone**, and **public means tested** — outside
  `orexis-planning/` the one name imported is `Planner`.
- **The imaginarium outlives the pass, and the present is identified in it by hash** — `reroot`
  keeps the cone under the match and drops the rest; a surprise matches nothing; a name is never
  trusted, so of two worlds holding the present's hash the one with the larger cone is the match
  (the-future-is-a-cone-and-the-present-is-identified-in-it, #925).
- **A world is hashed within what is read, and a fact nothing reads is not where a world stands** —
  a reading's instant made every reading a surprise to the re-root, and a number inside its band is
  no side; a period ahead is still told by the whole ground, since folded by what is read a
  foreseen plan lost its intention before its step was due ([cone](knowledge/domain/planning/cone.md)).
- **What crosses into the imaginarium is taken back before it crosses again, and what the store
  made for itself stays.**
- **A possible world is named by a mint number and the path to it is rows** — a name that joined
  its path collided once, needed escaping, grew with depth and was read back by nothing; the
  counter is the store's, so a cone kept across passes is never named over (#486).
- **A plan that failed in the present it was found in is not planned again until news is heard** — the
  search would find it again, and with no pass between two decisions a dose that could not be sized was planned,
  taken and failed seventy times in eight seconds; news is a revision that changed a state or revised a belief that
  came to the agent, never its own record of what it did (#1145, the-agent-is-a-runtime-of-tasks).
- **A scope's search is handed what it reads of the beliefs and reads its imaginarium alone, and on several threads it
  runs on one of its own** — what it found is dropped, and planning due again, where a graph that crossed into it moved
  in the beliefs while it was out; on one thread, as a world's test runs, the scopes go in order on the task
  (the-agent-is-a-runtime-of-tasks, #1100).
- **A task due now waits busy, and a booting waits for every package's booting ended as well as the agent's** —
  at rest until its timer fired, a task due at this very instant left the agent idle between a head handed over and
  the tick that takes it, while one deciding again at the next instant rests, since waited for busy the lane's
  couriers never settled for the test to move their vans; and on several threads the agent's booting was heard ended before the last package's, which
  then lay in an inbox nothing reads until the agent stops, busy for ever: the test on two threads never settled, or
  looked before the pump was told to dose, one run in five where the machine was loaded and none where it was not
  (`Handed::sleep_until`, `Handed::booted`).
- **A hearer's inbox is closed and emptied while nothing is being sent** — a sender on another thread counts an
  event sent before it is in the inbox, so `Events::send` and a hearer's drop share one lock; closed on reading
  the code, seen in no run.
- **Work a task sets going off its turn is in hand when it comes back** — kept busy until the task next waits
  (`Working::back`); dropped as the work ended, the agent read idle before what the task said of it was told, and a
  test on two threads looked before the pump was told to dose.
- **A walking want is neither searched nor handed down again until a want a constraint couples to it
  arrives, a belief arrives that makes a world its untaken steps reach impossible, or a role above
  planning asks (`Planner.reopen`), and then only its untaken steps are reopened** — commitment is hard
  on the step in flight, which nothing planning decides cancels, and soft on the plan, which each
  trigger re-searches from the ground the step
  lands in by the one path; a belief has arrived where a ground holds what no world the last pass
  left did, so a plan landing as it said asks nothing (#905, #921, commitment); and **a plan whose
  want is gone is nobody's**.
- **A prediction supersedes by key, and carries no text saying how** — a boundary takes out of its ground
  every triple under a subject and predicate the prediction adds to, as PDDL assigns a fluent, and the
  predicted observation is one node per key so a stretch replaces the one before; the retraction text a
  prediction's row carried, a `DELETE` naming `GRAPH $state` that the prediction package wrote in
  planning's form, was retired by #666's rule (#988).
- **A prediction is a diff, and only a ground has applied it** — one reader answers the derivation
  and the search (`world_at`), and refuses a world that says no period; the present, where no
  prediction has applied, it reads off a store with no ground as the readings themselves (#916).
- **A belief the present has not reached is laid where it begins, whole, as a prediction is, and in no
  ground before it; a forecast's end takes back what it added of a thing nothing else is believed of, and any
  other belief's end lays none** — a forecast of anyone's writes what it adds, so it is cut whole and
  supersedes by key in the ground of its instant, where laid into the present a peer's cell from ten seconds on stood under the van today, and a
  value stands until its key is assigned (#987); a silent peer's foreseen places standing for ever sent every
  pass round them, where ending they may be waited out (two-agents-that-want-one-resource-ask-each-other-and-draw-lots-for-it).
- **A forecast is one kernel kind, `orexis:ForecastGraph`, a belief, and who said it is provenance** —
  the predictor's stretch, sensing's hour and the executor's committed step held one shape under three
  kinds, told apart by one reader; each is laid where it begins if a text of the pass or a transition
  reads it, and each author replaces its own by its provenance (#992, forecast) — and since #1000 the
  predictor is no author, its foresight being the grounds, so nothing is told from the received any more.
- **A flow is integrated where the ground is laid, from each ground, and the predictor writes no
  forecast** — a ground is the state ahead and the flows its derivative, so the planner is handed the
  integration at link and advances it ground by ground, every key together, a crossing laying the ground
  the predicted observation arrives in; read off the belief base, a flow saw no state ahead, the happenings
  and the boundaries were one set computed twice, and #996's order and #992's recorded path stood in for a
  sum (#1000, a-flow-is-integrated-where-the-ground-is-laid).
- **A flow reads a belief ahead by its period, beside the ground, and it lays no ground for a flow** — a
  forecast hour's node carries its start and not its end, so laid into a ground it would rain for ever;
  a committed step and a rain hour are remainders the flows see exactly while they hold (#1000).
- **A world speaks for what can change of its state's revisions**, and **the search runs no rules, so a
  state's revisions travel with it and an effect speaks the state a transition concludes** — a revision is of
  its source's kind and a flow's prediction is neither, which keeps the foreseen reading out of the
  present; the foreseen state is made where a ground is laid, before any search stands in it; and no
  reading crosses at all, a percept and what was concluded of it being no kind a world is made of (#944).
- **A graph forgotten takes its revisions with it, and an orphan revision is a side with no
  reading** — one said `below` for a day in every possible world, and the dose read unmet in the
  world it made; `forget_graph` forgets `revisions_of` first.
- **What a plan changed is read off the signature, never off node identity** — a key is changed
  when its canonical facts are (#643); **a retraction is canonicalised like an addition** (#619).
- **A read that asks OPTIONALs inside a group under a graph variable is evaluated per named graph** — the
  search's rows are in one graph whose name is asked once (`world_at::cone`) and spliced; and a
  read asked per iteration is sized by what the iteration opens.
- **A graph is asked what it is in a block beside the one that reads its facts, and an end that may be
  missing by the path from the graph** — `GRAPH ?m { ?g a K ; dcterms:temporal/orexis:start ?s . OPTIONAL { ?g
  dcterms:temporal/orexis:end ?e } } GRAPH ?g { … }`; an `OPTIONAL` joined through the period node alone is
  evaluated on its own over every graph's period, 12 ms over 6,000 graphs where the path costs a tenth of one,
  and `graphs_of` asks the index and parses nothing ([metadata](knowledge/domain/kernel/metadata.md)).
- **A path is walked inside one graph, so what is walked is written in one** — the path between possible
  worlds and each ground's derivation from the ground before are rows of the search's cone graph, and a path of
  no step is answered only for a node that graph holds, so `reroot` names the ground itself
  ([cone](knowledge/domain/planning/cone.md)).
- **A `NOT EXISTS` is evaluated per row from its FIRST pattern, so the bound variable goes first**;
  an act that admits a world it already admits is idempotent by FILLING, not by name.
- **A prologue goes at the head of a joined update, and the engine refuses one after `;`.**
- **A world's test runs on Tokio's paused time, and a core's on a clock it sets** — the clocks that moved a second
  at every read are gone, with the outcomes that depended on how often an agent asked the hour
  (a-package-is-a-task-that-awaits-its-events).
- **A percept has lapsed at the instant it ends, and a wait until now is no wait** — a period is half-open, so the
  instant a reading falls due it is due; asked `end < now` beside `end >= now`, the member woke itself at that
  instant for ever, which only a clock that never stands exactly there had hidden.
- **A search the budget cut short is continued whatever else is walking, when its next budget is due** — with a
  plan walked beside it nothing else asked for the next planning, and the want stood unplanned until something was
  heard; and continued at once it was no ceiling, so a budget is for a stretch of the agent's time,
  `planning:budgetEveryS`, the next given when that has passed or the grounds differ, which is news (budget).
- **No change, no event: a state put back as it stood is not said changed** — a transition takes a fact out of the
  state of the arrival before and puts it in the arrival's own, so the graphs differ at every reading; belief says
  `belief:changed` only where what the state lost and what it gained differ, since a van's fix repeating its cell
  began a planning every ten seconds.
- **A policy judges, and hearing is not judging** — planning begins on a revision only where a state changed or a
  belief that came to the agent was revised, never on a percept or its executor's own committed step; and where the
  agent foresees, on every revision, since its flows read the latest reading's number and each committed step, and
  with no planning after a dose was committed it woke at a ground the dose had taken away and read the want reached;
  begun on every revision heard, a courier planned thirteen times at the instant it first heard its peer, three of
  them for anything new (policy).
- **One happening is said once: what one turn wrote of a kind is told as one thing** — a message of three readings
  was three percepts each perceived and revised apart, and whoever heard the first revision decided before the
  rest was believed; told together, sensing says one `Perceived`, within a perceiving, and belief one `Revised` naming all three, and
  seven committed steps adopted are one revision (a-package-is-a-task-that-awaits-its-events).
- **A claim presented lands at the subject's next reading, as a dose does** — the presentation's effect is the
  soil moist, which only the probe's next reading shows; declared no landing, it failed a patience after it was
  taken and the grower bought, presented and was served again once a minute until the reading came, four doses
  where one was owed, which a test that set its clock past the gap had hidden (#1148).
- **A ground laid again under its name takes back its candidates and its weighings, unless it and everything read
  beside it stand as they did** — a candidate is a filling the ground's facts admitted, and two plannings at one
  instant lay one name twice; left standing under other facts, a drive to the neighbour of where the van had stood
  at boot was taken two minutes on from where it stood then, two cells off, and the tower's puzzle was never walked
  home (#1147); taken back whatever the ground held, a search the budget cut short began again from nothing at
  every planning of that instant (#1158); and kept by the ground's hash alone, a supplier whose ground stood while
  a call arrived beside it went on reading no call, a weighing reading the ground and what is beside it. So the
  planner digests what a scope's worlds read beside their grounds as each planning begins, and the ground keeps its
  cone only where that and its own hash are as they were.

### Execution

- **The executor owns the intentions and alone writes them**, and its two doors are `tick` (the
  heads due) and `drain` (each step taken); **an intention's steps are its own**, tagged at adoption.
- **The world moves an intention, and the executor only says what happened** — a taken head waits
  at its `landsAt` for the present to hold what it predicted, fails a patience past it, and an
  action with nothing to answer with is FICTIVE and writes its own prediction.
- **A step whose command answers nothing is not taken** — recorded taken, it waited out its
  patience as though the pump had run (#869).
- **A fact stated and not asserted is a graph of a kind no reader of the present is handed, and a
  diff of two graphs is one `FILTER NOT EXISTS`** — a step predicts in `execution:adds` and
  `execution:retracts`, the engine fills them, compares the present to them and writes a fictive
  step from them; a JSON literal of triples in a triplestore could be queried, abbreviated and
  compared by nothing (#759, a-steps-prediction-is-two-graphs-it-names).
- **Planning and execution meet at the store and by events** — what a pass published, reached and superseded are
  planning's events beneath execution's adopting, superseding and resolving triggers, said in execution's words, and a plan is published once
  and an intention adopts it by reference; a plan begun is walked to its end, unless a
  reconsideration replaces its untaken steps, and then it ends after its step in flight
  (planning-and-execution-meet-at-the-store).
- **Two packages that begin on one event wait for neither, and the run is held the same whichever hears it first** —
  planning and execution both begin on what belief revised, a chain either way leaving an executor with no planner or
  a planner with no executor a second way in, so the tower is walked with each started first and ends alike at the
  same instant; the one act that needs an order between them, taking a head, is asked and answered
  (a-package-is-a-task-that-awaits-its-events).
- **Every head is checked when it is taken, and the precondition stays planning's to ask** — the
  executor says `execution:HeadAsked` and holds the head in flight, planning asks the present and answers by
  `planning:HeadChecked`, and nothing asks once a pass; execution reading `planning:precondition` itself was refused, a lower layer speaking
  a higher one's word and a second reader of one text, and two heads each admitted alone but not
  together are the constraint's to couple, not the check's (#916) — **and a head is taken only into a
  world the agent believes possible at the taking**: the present beside the forecasts over its band,
  its change applied, asked of the held constraints, and no head after which the last pass foresaw a
  world impossible; a hedge first seen beside the van and a peer's word heard since the last pass were
  taken unasked by the walk a reading wakes (#1016, two-agents-that-want-one-resource-ask-each-other-and-draw-lots-for-it).
- **Two intentions walked side by side keep no order between them**, so a joint plan leaves a walking
  intention standing only where it BEGINS with that intention's untaken steps — the same steps later
  in the plan were found safe in an order nothing would walk them in (#905).
- **A committed step is a forecast over its landing window, and a flow reads it there** — the
  executor writes each adopted step as an `execution:CommittedStepGraph` holding from its
  `notBefore` to its `landsAt` plus the patience, closes it when answered or ended, and the flows
  read it by its period as the grounds are laid (#1000); a later want is then
  searched against a future that contains the earlier plan (#849, committed-step).
- **The executor walks when the present changed, not when anything was revised** — a prediction or
  a committed step revised answers no step, and a walk on it read the clock for nothing, which on a
  test's clock is seconds the round could not spare.
- **A lap is from the last mark, so a part that marks one inside a drained job takes the drain with
  it** — the walk a revision queued read sensing's 52 ms as `execute` and the pass's `drain` as
  nought; only the walk a pass asks for marks the lap (measure-a-pass).
- **An action is a point its taker contributes to**, and a taker missing at runtime looks exactly
  like an actor that is busy, so a gate holds a family to its actions.

### Coordination: two agents, one resource

- **Two agents that want one resource ask each other and draw lots for it, and each concludes the
  conflict itself** — a resource is a value of the key of a constraint both hold; a question carries
  the asker's holdings, an answer the answerer's that meet them, and an answer that is not empty is a
  conflict to both (two-agents-that-want-one-resource-ask-each-other-and-draw-lots-for-it).
- **A conflict stands while the peer is in range or still asking, not while the answers meet** — plans
  that no longer meet are what yielding made of them, and ended there the laying stopped and two vans met
  in one cell; and a question holds over the asker's patience and is asked again, so an agent that does
  not see its peer is drawn in by its word.
- **A package begins on the events of the package whose rows it reads** — coordination reads its holdings off the
  intentions, which execution writes, so it begins on `execution:IntentionAdopted`, a step taken and an intention
  resolved, and on nothing of planning's; begun on the plan published, it could ask its peers before execution had
  adopted the plan, with the holdings of the plan before, and was not begun again until the first step was taken.
- **A coordinator depends on a planner, an executor and a speaker, and is none of them** — a draw is joined only
  by committing and revealing, actions planning plans and execution takes, so the agent plays all four
  (a-role-depends-on-another-and-is-no-kind-of-it).
- **Who won is asked, not triggered** — a peer's word is extracted into a belief of the agent's own,
  which triggers no transition, so the draw ships a `coordination:Outcome` coordination asks each pass;
  a transition on the reveal's arrival decided no draw.
- **At each instant a peer's thing is laid at every value it may hold** — a step lands somewhere in its
  band, and a forecast laid after another takes its key out where it begins, so laid one by one the
  band was the peer's earliest landing and a van planned into a cell its peer had not left.
- **The winner still yields to the loser's step in flight, and to nothing else of its plan** — commitment
  is hard on a taken step, so the loser says which holding one gives (`coordination:taken`); yielding to
  the loser's next holding whether taken or not, the winner yielded at every crossing.
- **A draw won reopens the winner's walking plan** — found while the draw stood undecided it yields, and
  winning makes no world of it impossible, only slower, so the winner kept its wait and the loser crossed
  first; coordination says `coordination:DrawWon` beneath planning's trigger, naming the wants in planning's words, and imports none of it.
- **A draw document lost restarts the draw, and two agents silent to each other still part** — the one that
  heard everything concludes and drives on while the other yields and goes round; and two that both take the
  other as silent each lay what the other said and plan round it, so the first to plan again leaves the
  other's way clear, where "both wait" held for a patience (`test_two_couriers_silent_to_each_other_both_yield_and_still_part`).
- **A peer that answers nothing for a patience is silent, and a forecast is the agent's own estimate where it is
  not the peer's word** — a domain's reach says where a van may be a drive on, laid one node per place as far ahead
  as the coordinator's role says, so "no two vans at one position" stays the one constraint; a second constraint keeping
  cells clear made the present violate it and found no plan, and a desire restricted no other plan; two that cannot
  hear each other back off by a lot each draws alone, the loser foreseeing a step further, and part only where
  there is a way round (two-agents-that-want-one-resource-ask-each-other-and-draw-lots-for-it).
- **A receiver must outreach one exchange, and a radar need see only what the van could drive into** —
  the lane's receivers hear four cells and its radars one, with two slots, no cell of the road having
  more than two hedges beside it.

### Belief, sensing and prediction

- **An inference concludes and never deletes, and a transition changes the state, triggered once by
  each arrival of testimony** — an inference's revisions live in a graph derived from its source and go when it
  goes, SHACL's draft adopted as it stands (`orexis-belief/src/revise.rs`); a transition deletes and
  inserts in the agent's own state, in `sh:order` groups as an effect does, never in testimony, and
  is told from an inference by whether its result depends on what it replaces
  (a-transition-changes-the-state-and-an-inference-only-concludes).
- **A rule never knows the kind of graph it writes, and each runner prepares its target** — revision
  the source's revision graph, an effect the world it forked, `trigger` a kernel `orexis:BeliefGraph` of
  the arrival's own, `lay_ground` the ground it lays; the belief package's own kind for the target was
  a second name for the state (#947, transition).
- **A transition is a typed rule and declares no trigger: every arrival of testimony triggers every
  one, the agent's own graphs none, and its WHERE says what it is about** — handed the arrival and no
  other testimony, a soil transition can match only the soil reading just arrived, and its own output
  can never trigger it again (#947, transition).
- **A predicted observation is an arrival in the ground it is laid into, and triggers nothing in the
  belief base** — `lay_ground` runs its transitions there beside the agent's own state as the ground
  before left it, kept apart from the ground's testimony, and changes the ground alone; so the hold
  reaches the forecast, and a grower with no pump, held dry at its floor, commits none of the three
  futile waits #946's bare judgment did (#944, transition).
- **A graph is revised beside what the world states alone, and the agent's own state is a transition's
  premise** — revised beside everything believed, the first of two readings took the second's side; a
  transition reads its arrival, the world and every state the agent derived, and deletes from that
  state alone (#944, transition).
- **Arrivals are transitioned on in the order they came, and one that triggers nothing holds no turn** —
  a graph written again joins the queue's end, since a message's latest reading reuses its graph's
  name; and a prediction rewritten and cut every pass held a reading's transitions until it was let
  pass (#944).
- **A transition is one update text, read by rdflib's update grammar; where it changes one graph the
  engine runs it, `WITH` that graph and `USING` what it reads, rule after rule, and where it changes
  several each template is asked as the CONSTRUCT it and the one WHERE spell** — its delete and its
  insert are then one match, where a construct and a delete run apart read two states (#944) and
  twelve rules spelled one WHERE twice; an update inside `sh:construct` was refused, one word for two
  grammars (#951, #953, transition).
- **Whether a step is a move is read off the world it leaves and the world it makes, never off its
  text** — a delete template made a fork a move whatever it matched, so an effect putting back what it
  took passed time as a wait does (#953, wait).
- **Any belief is accepted, and revised** — dropping testimony over a shape is a gate wearing
  revision's name; **a state that served a gate goes with the gate**.
- **Revision's ceiling is a budget in rule executions, and a source the budget cuts short is
  continued by the next pass** — a transition's executions are spent from it too, an order applied
  whole or not at all.
- **A belief kind enters through `propose`, and a package's working graph is not a belief.**
- **Sensing observes and says when a sensor has gone silent, and prediction is a package of its
  own** — `received` writes one `sosa:Observation` per reading, a percept linked to the one before by
  `sensing:previous`, the latest holding until the next is due and a grace past it and every older one
  ended where the next began; it keeps a sensor's last `sensing:stuckAfter` in the kind its rules read and files
  an older one past, forgetting none, since how many its rules see is logic and what becomes of one done with is
  housekeeping: `orexis-sensing-influxdb/` alone writes a reading to the series store, each once on a timer, and has
  sensing forget the past ones the store took, where the deployment hands it one, and where it hands none they stay,
  since written as its event was said and again when archived one point had two writers; `missed` answers which sensors are silent, their latest ended a limit of cadences ago, asking
  `cadence.lapsed` as the transport does; `orexis-prediction/` accumulates the flows' rates from the
  latest, speaking sensing's kind and importing none of its code (#944).
- **A silence is computed and kept, as what sensing knows of its sensor** — `missed` answers it from the latest
  percept's end, the cadence and the role's limit; the first ask that finds one keeps a `sensing:SilenceGraph`
  saying since when, the next reading says until when and ends it, and it is kept for good, handed to no reader
  of the mind; computed alone, a silence was lost with the percepts around it and no reader of the store could
  find it (a-silence-is-kept-as-what-sensing-knows-of-its-sensor).
- **A belief is a crisp triple, and probability lives only inside an estimator** — sensing and
  prediction may keep a mean and a spread while they work, and write a value, a side or a band as
  two numbers (a-belief-is-crisp-and-an-estimator-may-reason-with-probability).
- **An observation is a percept and the mind reads only beliefs, in the domain's words** — sensing
  keeps a sensor's percepts, named per reading and linked to the one before, as deep as its rules
  read, in its own kind beneath `orexis:Graph` alone — no sensing, no observations, so the kernel
  names none — and what is concluded of one a percept too, sensing running belief's revision over its
  own and handing the kind, so no reader of the mind is handed one; revision makes of the latest one belief about the subject, judged beside the belief it
  replaces, so a held state is the belief and no summary is carried onto the present; a predicted
  number is judged the same way, in its ground; the domain's transition judges its states with the
  range's margin; and no desire, precondition, cost or effect reads a side or a number, an action
  taking the subject, held by `tests/test_store.py`
  (#944, an-observation-is-a-percept-and-the-mind-reads-only-beliefs,
  a-transition-changes-the-state-and-an-inference-only-concludes).
- **A figure a package runs by is its role's to say, in the agent's self graph, read there alone by the package's
  own query, and the default its ontology states holds where no role says it** — `sh:defaultValue` on its shape of
  the role, read in the one query that makes the role's struct, off the ontology in the store, each figure held to
  one of its kind by the package's requirement and judged nowhere else; the patience, both budgets, the horizon, a coordinator's rounds and an
  observer's limits alike, never a flag or a common belief; they were stances, triples about the self read by a
  kernel reader, which left an author two places to configure a package (a-figure-is-its-roles-to-say).
- **A world's test hands its agent no budget, so the figure it passes at is the one the self graph
  states** — handed by the tests, 128 and 256 were proved while every container searched at 32, at
  which the tower's two disks were not walked home in the test's passes (#932).
- **A defective sensor is stated by the world, or by a person in a chat allowing the word, and its number is kept
  and believed by nothing** — `sensing:defect` says why; no reading is concluded, the series tags the point `defective`, and a rule cannot detect what is fresh,
  varies and is false, as the terrace's battery channel was the probe's for weeks (#939, defect).
- **A reading late is not a reading missing** — ended exactly at the next one's due, a late reading
  left no present, and a dose sized from it commanded nothing (#870,
  a-reading-late-is-not-a-reading-missing).
- **A sensor that keeps reporting one number is stuck, and age is not the only doubt about a
  reading** — sensing's rule says `sensing:stuckOn` the number when every percept kept of the sensor,
  its last `sensing:stuckAfter`, gave it, in the revision of the latest, so the first differing number
  and a silence end it; it counts readings, not time, and nothing carries a run onto the present;
  identical is the raw number, since a clamp can make two counts one reading, and a count that creeps
  is the other two detectors' (#462, #944).
- **Sensing speaks SOSA and SSN, and declares only what they lack** — the observation graph's kind,
  the link to the percept before, the silence, the number a stuck sensor gives and the pipeline's
  words; sensing asks a sensor a member answers when asked, on its cadence, and hands the answer to `received`
  itself, knowing the transport's contract and no member (the-transport-is-the-bottom-layer-and-the-row-above-owns-the-loop).
- **An observation is concluded from the number a sensor gave** — its quantity through the scaling,
  its reading through the calibration; what the subject is then is a domain's transition's
  (an-observation-is-concluded-from-the-number-a-sensor-gave).
- **A flow answers a rate, and a prediction accumulates them** — rates add, a happening is where
  one may change, a crossing is on a straight line (a-prediction-accumulates-rates-between-happenings);
  a flow is owed `$value`, its own key's number as the integration stands, and reads no percept, since
  the imaginarium holds none (#1000).
- **A key no flow moves is predicted nothing** — the state concluded of the reading is what every
  ground ahead inherits by fork, so a prediction carrying the reading unmoved for an hour said nothing
  the grounds did not hold, made the greenhouse's air a ground of its own a pass, and said nothing at
  all past the hour (#989).
- **Every key advances together between two grounds, and nothing orders them** — the soil's drying
  reads the air's number as the integration stands at the instant asked, and soil reading air and air
  reading soil are coupled flows, not a cycle; the keys were predicted in the order their texts read
  each other and a cycle refused at onboarding (#996) only while each was integrated alone off a store
  with no ground in it (#1000). **A state held past its bound by a margin prediction does not read is
  judged again within the hour** — a knot an hour on for a key that moved, with the number it stands at,
  and a crossing's number read no further than that hour.
- **Foresight is derived where the model is the agent's and asked for where it is another's** —
  drying is nobody's to ask and rain nobody's to derive; an actor is whoever is asked what will hold,
  and nobody is asked for a plan; a FORECAST is anyone's word about what will hold later, the
  predictor's own among them, one kind whose author is provenance, laid into the ground of its period;
  and whether an actor controls the thing is a separate relation that decides only whether there is
  anything to bargain about (foresight-is-derived-where-the-model-is-the-agents-and-asked-for-where-it-is-anothers).
- **A prediction is bands, and the width never leaves the rule** (#642); **the mind wakes on
  contradiction, not on time** — a reading inside the bands leaves no mark (#632).
- **A step's band is the prediction from its landing, and a reading is compared once** (#639).
- **The claims a host issued are its demand** — a debt with a window is an occurrence about the
  window (#626).
- **A forecast is a series a sensor reads, and a public service's address is wiring** — one graph per
  stretch, sensing asks it over HTTP on its cadence, the location lives in the agent's own `secrets/<agent>/` (a-forecast-is-a-series-a-sensor-reads).
- **A row asks a member for the way it will use a channel, listened to, asked or sent on** — `reaches(channel, exchange)`;
  one answer per channel could not say that a chat's is listened to and sent on (the-transport-is-the-bottom-layer-and-the-row-above-owns-the-loop).
- **Several transport members are one to the rows above** — each adds itself to the agent's `Members`, and a row sends
  on a channel through the member that says it reaches it: a step's command, actuation's, to the member reaching the
  actuator (the-transport-is-the-bottom-layer-and-the-row-above-owns-the-loop).
- **A command sets properties and the operator writes the bytes, each value at its property's pointer** — a command's
  text answers an actuator, a `sosa:ActuatableProperty` and a value, and `actuation:commandPointer` is the domain's
  word on the property, not the device's, since one drive sets a van's column and row; the text wrote the JSON itself
  (the-transport-is-the-bottom-layer-and-the-row-above-owns-the-loop).
- **The transport speaks MQTT4SSN, and a topic is named by the filters that match it, which no society
  states** — onboarding's one `sh:rule` names each for its publisher or its listener, a board's one
  readings topic `sensors/<client>/reading`, into `society.derived.ttl`, which every reader reads as the
  society (#836); the agent subscribes by the pattern and publishes to one with no wildcard; where each
  broker answers is the world's derived deployment's to say, by its IRI, and a world may have any number, a
  topic going over a broker the agent shares with the client it is about.
- **What is said is a statement, and what is believed of it is extracted, heard or said alike** — a
  document is kept as `speech:StatementGraph`, which no reader of the mind is handed, whatever kind it
  says, and a domain's `speech:Extraction`, run by speech over the one statement alone, makes the belief;
  an inference restating it infers nothing and a transition would restate what earlier statements said,
  and the language being the triples believed is the market's coincidence (#958,
  a-peers-word-is-testimony-and-a-rule-makes-it-a-belief); **the market is files** —
  six actions whose `execution:Saying` operations make the documents at take time (`domains/market/`).
- **A chat says what its model may read, and the model loads vocabularies and queries a copy of those graphs** —
  SELECT and ASK alone over the kinds the query names, each graph's metadata graph beside them and never merged in, so where a
  belief came from is a GRAPH away, no SERVICE or FROM, the rows capped; a chat reading `orexis:Event` reads the
  journal where it lies and its series and metrics by fields the tool turns into Flux, the past apart from the present; an askable per question and a briefing of
  every belief were both built and refused (the-model-queries-what-its-chat-may-read).
- **Every call the agent makes over HTTP is `reqwest`, awaited on the agent's runtime** — the model, the Bot API, the
  web, the series and the tracer, and the mailbox's IMAP and SMTP are `async-imap` and `lettre`'s Tokio transport; a call a package sets going off its turn holds the agent busy while it runs
  (`Events::working`), and a series write a watch makes is spawned, never waited on in the event; a blocking client on
  a thread of its own was a second way of waiting beside the runtime the agent is.
- **A client earns a library by what one POST does not do** — the model's SDK retries an overloaded API and
  names each failure, which a person in a chat otherwise met as "could not answer"; a thinking model refuses
  a forced tool choice, so the hearing call offers its tools and the model chooses.
- **Signing is between agents, and an agent trusts itself** — the broker's ACL already admits only
  the holder to its devices' command topics.

### Graphs, the store and the runtime

- **A graph's name is for eyes, and code relies on its classification alone**; **a graph is
  classified per kind it HOLDS**, and a graph holding two kinds is two graphs.
- **A graph's metadata is a graph of its own beside it, one per graph, and a graph holds its facts alone** —
  an `orexis:MetadataGraph` saying of itself only which graph it is of (`orexis:metadataOf`), and of that graph
  its kinds, arrival, owner, period, hash, derivation and what a package says of it; a reader finds it by the
  link and never by its name, `forget_graph` and every copy take both, and nothing tells metadata from facts.
  One catalogue describing every graph, and metadata inside the graph told from its facts by type, were both
  built and taken out: the first made forgetting and copying a graph a search for its rows, the second made
  every reader of a whole graph filter and the hash read what it discarded
  ([metadata](knowledge/domain/kernel/metadata.md), a-graphs-metadata-is-a-graph-of-its-own-beside-it).
- **An end of a period that something made names the event that made it, and a reader still compares one
  instant** — PROV's `prov:qualifiedGeneration` and `prov:qualifiedInvalidation` on the graph, the event's instant copied beside it; `orexis:start` and
  `orexis:end` are the event's instant where there is one and the expectation otherwise, and an expectation an
  event overtook is kept as `orexis:expectedInvalidation`; the clock makes no event, so most ends stay expectations; a
  percept holds from when it was perceived, the reading's own instant being a fact it states; a reader choosing
  between an expected and an actual property was refused, two optionals in every text that asks what holds, and so
  were words of our own for the event, PROV having them
  (#1082, [metadata](knowledge/domain/kernel/metadata.md)).
- **The rows of a search are no graph's metadata and are written in one graph, its cone graph** — the
  candidates, the weighings and the path between worlds are asked across every world at once; what a world is,
  is in its own metadata graph, and a world that goes takes its rows out of the cone
  ([cone](knowledge/domain/planning/cone.md)).
- **A thing and the graph it is written in are two names** — a plan's root, a question, an answer and every
  document a saying makes bore their graph's IRI, so a fact under it was about the thing or about its graph and
  nothing said which; the first three are their graph's name with a word after it (`plan_root`, `question_in`,
  `answer_in`), a saying names the thing its document `execution:states` and the document after it (`.said`),
  and each is found inside its graph by its class.
- **A reader states the kinds it reads, and the store decides nothing** — a query is handed its
  graphs, `graphs_of` answers by kind and instant, and the union of everything was refused as the
  default.
- **A belief is what a possible world is made of, and what the agent reads to act is none** — the
  actions, flows, shapes, constraints and derivations are its program, each read by its own kind
  beside the desires, wants and rules (#953).
- **Whose a graph is, is provenance and never its kind, and what the world states is the common
  beliefs** — a world's graph naming no owner is shared by every agent of it, and a belief of the
  agent's own names its owner, since one naming none is read as the world's; read over every belief
  instead, a footprint lost the heater's scope again (#913) and revision would read one peer's
  extracted word beside another's (#953).
- **A belief changes in place, and its metadata says what it holds by hash** — every writer of a belief
  or a prediction stamps `orexis:hash` as it finishes, `world/conftest.py` holds every world's tests to
  it, and a renaming per change and a counter were refused, the test being the guarantee either way
  (a-graph-changes-in-place-and-its-row-says-what-it-holds); **so the imaginarium keeps a copy whose
  source's hash stands and a cut whose patterns do, each copy judged by itself**, held after every pass
  to a refresh from nothing (#953).
- **An update takes no dataset** — what chooses which graphs are the world at an instant is Python
  or a materialised view.
- **A query is a `const` in the one function that asks it, and a query several places ask is a function of its
  own** — what a query projects is its callers' contract, so its variables belong to one owner, and kept at a file's
  head a query was read by scrolling up to it and back down (#1206).
- **What ends by the clock is a graph with a period, and one sweep drops it** — what the ending
  MEANS stays the owner's (#645); **a row whose presence is meant to BE a fact is named for the
  state, not for the instant it ends**.
- **A base class is an import and an annotation is not** (#455).
- **A verdict the search reads is a query, and the judge stays at the gates.**
- **The present is identified among the root's children, never asserted from one.**
- **The agent keeps one timeline, and its clock may run fast** — `clock.now()` is the only read,
  the pace is a deployment fact converted once where something sleeps (#646).
- **A document says which graph it is, and the file's name is for eyes**; **a document's kind says
  who reads it**, and `orexis-onboard` refuses a graph no reader declares
  (a-documents-kind-says-who-reads-it).
- **A world's words are its own or a domain's it imports** — `owl:imports` names the graph it
  brings; **a vocabulary two worlds speak is a domain**, and the shapes are `planning:ShapesGraph`.
- **A graph of actions is an `orexis:ActionGraph` and a graph of flows an `orexis:FlowGraph`, and the
  planner and the predictor read each from those alone** — typed bare, every graph everyone reads
  was scanned for them; and the flows' kind is the kernel's, not prediction's, because a domain
  ships flows every agent reads, predictor or not, and a kind only prediction declared would be refused
  for every agent that is none.
- **A package is loaded only for a role the agent plays, in its self graph, and there is no
  default** — a role is an instance the agent `orexis:plays`, never its type; each package declares its
  role classes in its own ontology and asks in its own start whether the self plays one, a domain's role classes
  depend on them, and a transport joins where a role the self plays needs bytes and the society wires a bus; a
  premise read off the world was refused, since it cannot write an assignment no fact implies (#927,
  a-package-is-loaded-only-for-a-role-the-agent-is-declared-in, a-role-is-an-instance-an-agent-plays).
- **An agent plays one observer, which attends the sensors it reads, and an attention says how long it lets its
  sensors be silent or stuck** — `sensing:attends`, then `sensing:sensor`, `sensing:silentAfter`,
  `sensing:stuckAfter`; a second observer role per limit was what this replaced, two roles told apart by a number,
  whose other figures each reader merged its own way (attention); a sensor moved into a pot is not the
  agent's until an attention names it, onboarding refuses a declared sensor mounted on nothing the agent acts
  for and a mounted one no role reads, sensing listens through the member to the ones it attends, and no
  transport asks which are the agent's, and the broker's ACL is derived from the declarations.
- **A world is held to its requirements at onboarding alone, read off the world and never an agent's
  boot** — the package, domain or world owning a word ships its shapes in a `requirements.ttl` of
  onboarding's kind, which no agent loads, since none reads it, and which is not `planning:ShapesGraph`,
  whose shapes every planner reads; pyshacl is the `onboarding` extra's; and an agent playing
  an executor alone loads no planning, whose requirement refuses it; what is judged is each agent's
  boot, so its own documents may complete what the world's leave out; and every tool asks
  `reading.check` before it renders, alone or under `orexis-onboard`, so a renderer judges nothing
  (#838, requirement).
- **A refusal a renderer wrote by hand is a requirement's, and what a renderer passed over in silence
  is one too** — a client on no broker, a broker asserting TLS alone, the simulator's systems on two
  clients or one hosted by none, a sensor with no cadence or a scaling of one point, and what the
  installation must state, judged once as its document is read; what stays in a renderer is what no
  document answers, a credential not minted or a port not allocated, two documents' word, or a word no
  vocabulary declares, which board is a sentinel being the hardware's (#838, requirement).
- **Two roles of one class are two contexts, and a role with none is played once** — two venues are two hosts;
  an observer, a recorder and a meter are one each, refused by their package as it starts; a package role
  beneath several domain roles is held to one value of each figure, by onboarding; listeners and pollers beneath
  the observer and scopes beneath the planner were refused, the first the transport's words and the second
  derived, with nothing for an author to name (a-role-is-an-instance-an-agent-plays).
- **A role's need is a shape shipped by whoever owns the words it is stated in, and onboarding holds a
  declaration to its world both ways** — the speaker's topic is the MQTT transport's shape, since a package
  beneath may not speak them (#927); and a need of another role is `orexis:dependsOn`, stated by the same rule,
  the executor's of a planner in planning's ontology.
- **A role depends on the roles it works only beside, and is no kind of them** — `orexis:dependsOn` between
  role classes, each depended-on role played in the self graph with what it says and refused at onboarding where
  missing, so a package decides by its own class alone; a coordinator, an observer, a translator and the market's
  roles were beneath the roles they need, one class meaning both what a role is and what runs beside it, which
  made a package's decision read another package's ontology (a-role-depends-on-another-and-is-no-kind-of-it).
- **The runtime stops when no desire is held, no transport reaches it and every want is reached** —
  `met` — **or, where no executor is linked, has a plan published** — `planned`, since a plan nobody
  will adopt is no walk (#928); wants standing with nothing walking is `planning:Exhausted` or
  unreachable; a clock that does not tick is a test's mistake.
- **A package starts itself, and the runtime is a lifecycle container** — each part says what it
  does by jobs it submits, kinds it hears and timers it asks for (a-package-starts-itself).
- **An event is named in the past tense for what happened, and an activity for what is being done** — `belief:Revised`,
  `execution:StepTaken`, `sensing:ReadingLapsed`; `sensing:Observing`, `orexis:AgentBooting`: the reading due named a
  state and the log record a thing, and `tests/test_layout.py` refuses either.
- **An event is an instant and triggers no event; each activity has a trigger class of its own, whose events a package's
  policy hears to start it, and an activity's start and end are events and it is a span** — who hears what is said by the
  higher ontology, the links between parts go, and "process" stays the OS's word (packages-meet-by-events-policies-and-activities, #1119).
- **Every activity is traced to the process's start, and what a package does for as long as it runs is an activity
  of its own class** — `orexis:ProcessStarted` starts the agent's booting, each lifecycle activity is started by the
  end of the one it waited for, an activity names the event it was begun of, and what a task says inside none of its
  own is said within its package's running, which every world's walk is held to nothing doing; sensing listens to
  one sensor and asks another, a message perceived part of that, and asks after them all in an attending, speech listens
  on each channel, an arrival heard part of that, and makes beliefs of statements in an extracting, planning checks a head
  in a `planning:Checking`, a translating lasts until the model it set to work is done, and a package's booting is open
  beneath what its start says; a graph one activity of a turn is said to have written is said of none again; an activity that lasts holds none of what is said within it, a listening of a season being one entry of
  every reading otherwise (#1254, [activity](knowledge/domain/kernel/activity.md)).
- **A process is the AGENT with the id it was told, never whatever carries that id.**
- **The store says once which agent it is, and a text asks rather than being told** — the world
  authors `<agent> a orexis:Self` in the agent's self graph, the boot checks it against the told id
  and refuses any count but one, and minting it at boot and a singleton IRI were both refused
  (the-self-is-a-class-held-to-one-instance).
- **The 0.2.0 kernel's T-Box is what the tree reads**; **0.1.0 was amended into 0.2.0, not copied,
  and then retired whole** (2026-09-26), its vocabulary kept under `tests/fixtures/retired/` for
  the bundle's history alone.
- **The plant's surroundings are one domain** (`climate:`), and actuation is the other.
- **A domain ships two action documents where one implementation differs, and a world imports the one it
  poses** — the courier's drive is fictive in `actions.ttl` and a command to the van itself in
  `actions.answered.ttl`, the same declaration letter for letter but how a step is taken; a flag on an
  action a world does not own was refused, and so was a helm as a second device at the level a driver
  plans at (#1002, a-boat-is-a-van-and-a-contact-becomes-a-belief-by-the-rules, navigation-is-a-body-a-mover-and-a-move).
- **A belief an instrument reports is never posed** — a transition changes the agent's derived state
  alone, so a cell asserted in `state.ttl` stood beside the one the fix concluded and the drive was never
  answered; what comes from outside is stored when it arrives (#1002, position).
- **A driver is a role the world states an agent plays, carrying the vans it drives** — `orexis:plays`
  where the courier's own relation from the agent was, so a peer finds the agent to ask by the role and a role loads nothing
  from the world graph, the boot reading roles for loading off the self graph alone (#1002, driver,
  navigation-is-a-body-a-mover-and-a-move §3).
- **A contact is a sample a van carries, its sensors report an offset, and out of range is outside the
  range the sensor declares** — the rules add the carrying van's held coordinates inside the sensor's
  `ssn-system:MeasurementRange` and delete the coordinate outside it, so a peer or an obstacle beyond the
  area the agent sees is believed nowhere by the instrument's own declaration, never by a sentinel or a
  silence; a sensor on a sample the subject carries reports to the agent carrying it, never to the agent
  of what it stands for (#1003, #1004, contact, the-grid-is-infinite-and-a-position-is-two-coordinates).
- **A courier's parcels are its own beliefs, so two couriers want their own deliveries** — stated in each
  agent's state document and never in the world, since a desire over every parcel in a shared world would
  have each mind deliver the other's (#1004, `world/lane/`).
- **The grid is infinite, a position is two coordinates on the thing, and the road is what the agent
  sees** — a cell node and the relation to it were a second name for a pair of numbers and the authored set
  of cells a map; a drive goes to any neighbour by arithmetic, a destination and a constraint are stated in
  coordinates, the road is hedges a radar sees, posed in `domains/road/` and told to no agent, and
  `world/lane/` and `world/layby/` import it under their own initial states
  (the-grid-is-infinite-and-a-position-is-two-coordinates, #1012 and #1013 refused before it).
- **A value an effect computes is reachable anywhere, so a constraint reading it couples everything and
  the reach is not asked** — a drive's effect writes a number its precondition made by arithmetic, and the
  reach over it mints the next ring every round; so there are no disjoint grids, and the reach stays for
  worlds whose places are finite terms (couplings, the-grid-is-infinite-and-a-position-is-two-coordinates).
- **A plan's claim is replayed from its step in flight, and a step's change supersedes by key** — a step
  answered late lands at no ground ahead, so replayed from the step after, a drive's new column stood
  beside the stale row and the van read as standing where a peer stood; a position is two keys, and a
  half-applied change is a crossing of positions (#921, the-grid-is-infinite-and-a-position-is-two-coordinates).
- **The ground where a step in flight lands holds the step's change, whoever answers it, and the plan that
  replaced its intention waits for the world to show it** — `execution:waitsFor`; a drive told to the van is
  shown a fix after its earliest landing, and a reopened want re-planned it and its replacement walked
  early, each ending `failed` (a-ground-holds-the-change-of-a-step-landing-in-it).
- **A filling is written as the terms the precondition bound, never their value strings** — a parameter
  the precondition computes is a typed literal, and written as its value alone it came back a string no
  arithmetic reads (`admit._term`).
- **A radar slot is the obstacle, typed by the world, and its position is the one belief that changes** —
  nothing types anything at runtime, and a world holds "no van where an obstacle is" as a constraint,
  beside "no two vans at one position" (#1003).
- **One simulator client hosts everything it plays, a parked van and a tree included** — a thing with no
  instrument stands where its model says, `sim:x` and `sim:y`, and is seen by a radar (#1003).
- **An agent commands what it acts for where that listens for commands** — the courier's van is told its
  drives on its own topic, and the ACL grants it as `actuation:hasActuator` is granted, a device the agent
  acts for being a device it takes a step through (#1002).
- **A case is held to the whole store it leaves, never to a reading of it** — a behaviour change is
  a diff regenerated by a flag and reviewed by eyes.
- **A behaviour is held by a snapshot case of the function that has it, and a walk only for what a world
  exists to prove** — a walk boots a world's agents and drives them through its time, minutes each, so it is
  marked `walk`, left out of `pytest -q` and run by CI; the lane's lost documents were two walks of nine
  minutes, and are cases of `conclude` and `lay` that run in a fraction of a second.

### Deployment, onboarding and operating

- **The agent moves to Rust one package at a time, and the documents do not change** — one binary per agent,
  each package a Cargo feature, every text kept parsed up to a cap and its values bound into the text, a package held alone by its
  snapshot cases as it lands, an agent running in Rust once its roles' packages all are, world by world, and a
  society mixing the two in between, a ported package frozen but for fixes in both until its last Python user moves,
  and the Python agent retired whole when the last world ran on the binary (2026-11-09); the agent's body is a
  Tokio runtime, each package's policy a task, each scope searched apart and waited for by nothing (the-agent-is-a-runtime-of-tasks); onboarding stays Python
  and boots the binary to check a world; a Rust core under Python and the reasoning as Rust code were refused
  (the-agent-moves-to-rust-one-package-at-a-time).
- **A world the simulator plays is held on the binary by a replay of what the simulator published to the Python
  agent, and the binary must send what that agent sent** — a reading answers the command before it, so the replay is
  the closed loop for as long as the commands agree; the simulator stays Python, and the greenhouse's day, the
  layby's walks and the allotment's are `orexis-agent/tests/fixtures/`, held to the day bench's digest and the
  walks' drives.
- **Two minds on one bus are walked closed loop, and held to what the world exists to prove** — the test plays the
  vans as the simulator does, off the world's documents (`orexis-agent/tests/common/road.rs`), so each courier's own
  drives decide what both are told, and a walk is held to who won, where the vans ended and the road's rules, no two
  vans on one cell and no van on a hedge at any step; a replay of the Python couriers held them to the recorded
  instant of every drive and document, which two minds that wait for no pass do not keep (#1149).
- **A walk being looked into is traced, never guessed at** — `orexis-agent/tests/common/trace.rs` keeps every
  activity with the events that triggered it and how long it took, every event said inside it and every document on
  the bus, in the order said, so a cycle reads as a chain of line numbers; the lane's slowness was called a storm
  between two agents until the trace showed one search run to its budget nineteen times at one instant.
- **A broker's address is the world's to assert or the installation's to allocate, and the agent's
  to be told** — asserted wins, derived completes, a collision is refused (#827, #823); a world may
  have any number, each served apart, and only what makes an address ambiguous is refused (#821,
  #838).
- **What the documents leave out is derived into a document, and a renderer only formats** —
  `infra/installation.derived.ttl` is committed and held to a fresh derivation (#827).
- **An agent keeps its secrets in a directory of its own, mounted whole, and shares none** — `secrets/<agent>/`
  holds its credentials, its certificate and every document only it is handed, a group chat's id in each member's;
  what is no agent's, the authority, the broker and the boards, stays in `secrets/` (#860,
  an-agent-keeps-its-secrets-in-a-directory-of-its-own).
- **A world's wiring is its society, and its world graph speaks no MQTT4SSN** (#823).
- **What lasts says so in its compose file, and the host starts what says so** — the installation's
  services said nothing and podman's restart unit starts only `always`, so a power cut left every
  container down for two days ([run-a-world](knowledge/runbooks/run-a-world.md)).
- **A graph of an agent's own says whose it is by `orexis:ownedBy`, once `beliefsOf`, since a desire
  graph and a want graph are no belief; and its file's name is for eyes** — `<> orexis:ownedBy`
  beside its kind, or the self a self graph states; the boot and `orexis-compose` keep a document by
  what it says, and a world keeps such documents under `beliefs/` (the-self-is-a-class-held-to-one-instance).
- **A step of onboarding runs where the world has what it serves, and says so where it does not**
  (#824).
- **The simulator is a process of the world, not a pretend board** — it plays every system marked
  `sim:simulatedBy` from the world's own words, and sleeps until the next reading is due in the
  world's time (`simulation/`).
- **A simulated instrument keeps the premise its detector states** — the number published strays
  from the model's reading within the model's `sim:jitter` and is never the one before, since the
  physics moves only what something moves and sensing read a quiet thermometer as stuck (#879).
- **Hardware is the firmware generator's input, and no vocabulary types it** — `hardware.ttl` is an
  `onboarding:HardwareGraph`, a kind no agent loads (#820).
- **A series is watched and never believed, and the package that decides a thing shapes its
  history** (#822, #825); **metrics are the admins' instrumentation, so they are code and not
  model** (#826); **metrics and history are what events say, and no package imports either**
  (metrics-and-history-are-what-events-say); **a metric is optional at every level and aggregated
  where it happens**.
- **Reflection reads the series and the journal and never the beliefs, so a figure it lacks is a point or an event
  the agent does not yet write** — the raw count rides beside every reading and `doubted` names the sensor where
  `silence` counted, and `orexis-explain` answers the fixed questions over the two buckets and the journal's steps
  (#894, reflection-is-genesis-run-again-over-the-series).
- **What happened is the agent's journal, a triplestore of its own beside its beliefs: every event in its package's
  words kept for good, and its log for a window unless an incident keeps the minutes before it** — an event's
  identities are IRIs, which a series store's tags cannot hold, so InfluxDB keeps the observations and the metrics;
  the journal is served read-only on the host's loopback, and a central store, journal files, every event under
  words of its own and a reader opening a live journal were refused (the-journal-is-the-agents-flight-recorder).
- **What an incident is, is the vocabulary's, and which count, the recorder's role's** — a class beneath `orexis:Incident`
  in its package's ontology, read off the agent's T-Box, and what the role adds (`journal:incident`) or sets the log's
  level to (`journal:incidentFrom`), with its window (`journal:windowS`) and the endpoint it is served at
  (`journal:servedAt`): how a journal is kept is said on the role and no environment tells an agent any of it; an
  incident typed by code was refused, being a question nothing could ask
  (the-journal-is-the-agents-flight-recorder).
- **An agent keeps a journal where it plays a recorder, and the kernel knows no journal** — `journal:Recorder` loads
  `orexis-journal/`, which holds the store too; an agent that plays none
  says what happens and nobody writes it down. Every agent kept one whatever it played, the one package loaded for no
  role, and the role was first refused as changing no plan; the cost stands, a world that forgets the role having no
  journal when one is wanted (recorder, the-journal-is-the-agents-flight-recorder).
- **What the agent did is kept where it can be asked, and what caused what is a query** — `orexis-journal/` keeps the
  journal, every event as it is said and every activity as it ends as one entry of it, in PROV's words, with what started it and what it generated, an
  event said in it or a graph its turn wrote, for the journal's window; an activity started by what another
  generated was caused by it, so a cycle through four packages is a path, where the lane's was read off a tracer a
  test had to carry. **One crate does a thing and another keeps house**: the logic writes the hot record, and what
  ships it to a cold store, a tracer or the series, is a crate of its own that reads it there on a timer and marks
  what the store accepted, named for the pair: `orexis-journal/` with `orexis-journal-oxigraph/` and `orexis-journal-otlp/`, `orexis-sensing/` and
  `orexis-sensing-influxdb/`; the events and the activities were two crates writing one journal, and are one.
- **An activity is made of its events alone, and the journal is told what was said before it connected** — the watch
  says each event with the activity open in the turn that said it (`Watch::connect_within`), and remembers what is
  said from the agent's booting begun to its end (`Watch::remember`), telling whoever connects in that while first; so
  the journal, made inside the booting, keeps it from its beginning, where it read an event's activity off the thread
  it heard it on and dropped every activity that began before it connected (journal, activity).
- **The journal is in memory and its archive is on disk** — `orexis-journal-oxigraph/` takes what the journal keeps for
  good to a triplestore on the agent's volume every two seconds, at once on an incident and as the run ends, and the
  journal forgets it; readers of the past ask the archive, and the journal answers at `/live/sparql`. An agent killed
  outright loses two seconds at most; events written straight to disk were refused as the one exception to the pair
  (archive, the-journal-is-the-agents-flight-recorder).
- **A pattern over a node several journal entries copy is asked within one entry** — every event copies the step or
  the plan it is about, and over the union of the entries each copy answered once more, 294 rows for three events.
- **The history view is what the agents kept, drawn, and the package that decides a thing draws it** — a domain draws its
  world as a scene and a package what it decided as a layer, each Preact components in a `ui/index.tsx` beside it with
  the selects it reads, `ui/<Query>.rq`, run per agent over its journal, its observations and the world, typed by
  the core's contract; a catalogue of view kinds a domain picked from and untyped template strings with no build were
  built and refused; a layer that is no place draws nothing on the scene and says itself in its status and the log, as
  speech says what was said and heard; it opens no belief volume (a-replay-is-the-history-drawn-by-the-package-that-decides-it,
  the-journal-is-the-agents-flight-recorder).
- **A one-time task is the model's and a routine is an agent's; the model compiles a routine into a world
  and stands at run time at three edges only** — translating a person's prose into a statement of a declared
  shape, phrasing the account, and proposing a document change when a search ends with nothing or an
  incident is journaled; it is in no pass, authors no belief, picks no step and ratifies nothing, and a
  looping model as the routine, a world spawned unratified and an agent amending its own documents were
  refused (the-model-compiles-a-routine-and-is-called-back-at-its-edges, #1033 to #1036).
- **A world runs no process, so an agent translates its own chats** — `translation:Translator`, beneath the
  speaker, loads `orexis-translation/`, the model's key and each carrier's secret mounted into that agent's
  container alone, the call off the pass and submitted back as a job; a translator as a process of the world
  and a manager agent speaking for the others were refused, and a bot per agent lifted the account record's
  refusal of one (an-agent-translates-for-itself, translator).
- **A person states what the chat allows in the world's words, and is believed as the world** — `speech:allows`
  names properties, or `rdf:Property` for all, and each triple is held to its property's domain and range, kept as a
  statement per subject and property and believed in a graph no agent owns, so revision reads it beside the world's
  documents; a sayable per statement, an askable per question and a person's word in a kind of its own read
  `beside` were built and refused as hardcoding what the vocabulary already bounds
  (a-person-states-what-the-chat-allows-in-the-worlds-words, translator).
- **A channel is the transport's, and what points at it says which row reads it** — a sensor's is sensing's,
  a listened topic speech's, a chat's translation's; speech, above the transport, listens on its own channel and its
  chats' through the member, keeps a person's words as a `speech:ProseGraph` and says `speech:ProseKept`, translation
  keeps its own words the same way, and each acts on the words whose provenance is its to act on, speech carrying the
  agent's back, so no member imports speech or translation, and Telegram and email are members beside MQTT and HTTP
  (an-agent-translates-for-itself, transport).
- **How the agent writes on a chat is translation's, chosen from the world, and every carrier is sent words the same
  way** — a `translation:Style` a chat names, or its channel's kind's, stated in translation's ontology: chatty on
  Telegram in a few messages, one letter by email; a style stated by each member's ontology was refused, a member
  speaking the word of the row above it (style).
- **A chat is who speaks with whom through what, and the channel's type is the carrier** — `speech:Chat` with
  its participants and one channel, a topic, a contact point with an email or a `telegram:Chat`, speech naming
  no carrier; a person connects by a user agent that `prov:actedOnBehalfOf` them, each agent speaks through a
  `telegram:Bot` of its own (`telegram:hasBot`), and in a group an agent answers when named, tagged or replied to, keeps
  silent when another is, and answers an unnamed question only where its account speaks to it (chat, translator).
- **A question is answered and every other act is kept, and FIPA names the acts** — a question is the model's
  query and writes nothing, a statement of any other act is kept; a performative term on every statement kind, FIPA's semantics, an envelope and a
  protocol engine were refused, a protocol being what the actions' preconditions allow (a-question-is-answered-and-every-other-act-is-kept).
- **A package brings its own documents, compiled into the binary beside its code, and the boot reads no tree of
  crates** — its ontology, rules and actions are named in its registration (`orexis::documents!`) and put in the store
  as it joins (`Handed::joins`), so an agent's store holds the vocabulary of exactly the packages it runs; a role whose
  package was built out is refused once every start has decided; the image carried every crate's documents whatever
  the agent ran, and a package was loaded by the kernel walking its directory (package).
- **The agent starts every package it holds, and each decides in its own start whether it runs; nothing else knows a
  package** — the binary's feature and the agent's documents must both say yes; a package decides by its own class
  (`Handed::plays`), no package's role being beneath another's, and joins (`Handed::joins`), which brings its
  documents and holds it, once every start has decided, until every package serving a role its roles depend on has
  made its core, the order read off `orexis:dependsOn` and the roles each package's own documents declare; packages
  asked round after round, each joined one bringing the ontology that might put a role beneath another's, and then
  every package's documents in every store before any start, were what this replaced; a table in the kernel of which
  role loads which package, a `plays` function beside `start` in the registration, a start waiting on a package by
  name and a package's code naming what its role depends on were refused (package,
  a-role-depends-on-another-and-is-no-kind-of-it).
- **A role names the service it is linked to, the world says where that answers, and a package reads both as it
  starts** — a recorder's role says `journal:tracedBy` and `journal:archivedIn`, so the journal's package joins for
  the role, what ships its activities for the first link and what archives it for the second; onboarding derives
  each named service with where it answers into `deployment.derived.ttl`, of the kernel's kind
  `orexis:DeploymentGraph`, no belief; a package asks it as it starts and ends its start where its role names no
  service of its kind; a service of the world serving every agent of it was built first and refused, a package
  running for what no role asked; the address on the role in the authored self graph and the installation's
  document handed to the agent were refused, and a credential is never in it
  (the-world-says-what-it-is-connected-to).
- **Where a broker, a bot and a model answer is the world's derived deployment's to say, and a transport reads it
  as it connects** — the society already says which broker an agent is connected to and which bot it speaks
  through, so neither gets a role link, and a model is named by the translator's role (`translation:translatedBy`);
  what a world is held to at onboarding leaves the derived deployment out, a broker's one url there being the one
  an agent reaches it at and no statement of the world's (model, the-world-says-what-it-is-connected-to).
- **A package reads its own role, into a struct with a field for each thing the role may say** — `Recorder::new(store)`,
  `Observer::new`, `Meter::new`: each asks the self graph and the deployment by a query of its package, so the
  struct and the role's class are one to one and the kernel reads no role for anyone, and a figure the role does not
  state is its ontology's `sh:defaultValue`, never a constant in code; a kernel reader handing every
  package what its roles say, with a `Default` per struct and an instance that might be none, was built first and
  refused (role).
- **How a package paces and bounds its work is its role's to say where an author would choose it** — a translator's
  turns, rows, the model's timeout and retries and what the model is told first, how often sensing asks after its sensors, how long a predictor
  holds a rate, a transport's timeouts and how soon sensing says a reading due again, each a word of its package with its default in
  the ontology; a page of a read, a queue's length and a guard against a loop stay code (role).
- **How often a package takes its turn is its role's to say** — `sensing:archivedEveryS`, `journal:archivedEveryS`,
  `journal:tracedEveryS`, `metrics:windowS`, `telegram:polledEveryS` and `email:polledEveryS`; the first three were
  constants in code and the fourth the installation's word for every world at once.
- **Every package joins for a role, and a housekeeper for a link on one** — `metrics:Meter` loads the metrics, the
  one package that joined every agent, and a world is monitored where an agent of it plays one, no statement of its
  deployment saying so; what archives sensing's readings joins where the observer's role names a series store
  (`sensing:archivedIn`), as the journal's housekeepers join by the recorder's links (meter, package).
- **Where a series is written is the world's to say and what opens it the agent's own secret** — a role names the
  store, a meter's `metrics:writtenTo` or an observer's `sensing:archivedIn`, the derived deployment states it as
  an `orexis:SeriesStore` with the purpose it is named for, and each package makes its own sink from it and the
  bucket and token of the agent's credential file: what archives sensing's readings, the metrics, and a chat that
  reads the past (series).
- **A package does its own work as it starts, and a check asks every package the same two things** — planning
  writes its scopes in its start, and where the agent is being checked (`orexis::task::Checking`) says that a desire
  holds the agent and which constraint the world as posed violates; the binary called the planner by name for all
  three, and its verdict named a desire and a contradiction, planning's words (package).
- **The kernel keeps no order between packages, and `Handed` is the agent's services and nothing of its own** — the
  store, the id, the clock, the events, what it is provided and the run; every start is spawned as one task inside a
  booting of its own, saying it booted waits until the agent's booting has ended, and so does starting the agent,
  refused where a package could not boot, so each listens before any speaks; what several packages add to is added as each makes its core (`Provided::alter`) and read once
  every core is made (`Provided::share`), and what a caller provides is a package's own type, which the binary assembles
  nothing of, a struct in the binary with a field for every package's connectors being what this replaced; a list of seventeen names in the kernel ordered them, then a lifecycle in `Handed` the kernel
  kept of which had joined and which started, waited on by name (`Handed::after`) (package).
- **A start is the whole of what a package does, and the package says when it has booted** — it decides, makes its
  core, says so (`Handed::booted`), ends there where the agent does not run, and goes on as its task, so what it says
  before is said as the agent boots and what it does after as the agent runs; a start answered the kernel a task to spawn, which was how the kernel
  told a package made from a package running, for a check that makes every core and runs none; and each package
  checks its own (`Handed::checking`), a check being the agent's booting alone, where it was a runtime the binary
  never drove, which worked only while nothing a package did came before its first wait (package).
- **The agent boots, runs and stops as activities holding each package's, and a package waits by hearing their ends** —
  `orexis:AgentBooting` holds every `orexis:PackageBooting`, `orexis:AgentRunning` every `orexis:PackageRunning` and
  `orexis:AgentStopping` every `orexis:PackageStopping`, each said by one start and one end; a booting ends saying the
  roles its package serves, which a role depending on one waits to hear once every package has joined, and a package
  brings its own documents in the order it names them; the kernel's gate, flag and set of cores made, and a
  registration listing a package's documents, were refused (the-lifecycle-is-activities-the-packages-hear).
- **A package's struct for its role has a field per property of the role, named as the property is** — `Recorder`,
  `Meter`, `Predictor`, `Coordinator`, `Observer`, and the cores that bear the role's name; three roles had no
  struct, four fields went by another word than their property (`every_s`, `endpoint`, `archive`, `tracer`), and
  half of what a translator's role says lay on its model's client (role).
- **A model is a family of its own, `orexis-llm/`, as the transport is** — `llm:Model` and how a role asks one
  (`llm:calledWithinS`, `llm:retries`) and the client are every asking package's, brought beside its own as it joins
  (`Handed::joins_with`); which model a role asks and what it tells it stay the role's package's, a translator's
  `translation:translatedBy`, prompts and styles (model).
- **What only one family's members share is the family's crate, not the kernel's** — `Inbox`, the job loop, `wired` and
  the chat carrier's core were the kernel's while every transport used them and nothing else did, and email's core
  and telegram's were one file twice; `orexis-transport/` registers no package and imports no row above it, its chat
  carrier handing speech a chat's words as `chat::Words`, so speech depends on the transport and no member on speech:
  the carrier was a feature depending on speech, which made speech's listening through the contract a cycle.
- **A package's start is in its crate's `lib.rs`, in every crate, and nothing else is** — the registration, the role
  it is loaded for and `start`, one function from the decision to the end of its task, below the crate's description
  and its modules; its core is the role's struct, in a file named for the role, and what it says happened is
  `events.rs`; twelve crates kept the start in a `create.rs` and five in `lib.rs`, a `role.rs` per crate with one
  struct named `Role` was built and refused, and a part struct beside the role's (`Sensing`, `Execution`,
  `Coordination`) was folded into it, as `Belief` into the `Deliberator` (package, part).
- **A start runs once for a boot** — the boot begins before any start and the starts finish it, each package
  bringing its documents as it joins (`task::boot`, `Booted::start`), which is why booting is the tasks' and not the
  boot module's alone; each ran twice, the first dropped at its decision, while the binary made the journal between
  the two (package, #1173); and a test that orders the starts boots the same way (`Booted::first`), where a second
  `start` over a store booted whole was one more path to boot by.
- **A booting waiting on the others is still booting, so it waits busy, and a stretch's length is taken as it ends** —
  resting at the barrier, the starts woken as the last core was made were not yet counted when the last went straight
  on to plan, so a stretch ended with three to run and its length, read off the next one's beginning, was a
  ten-thousandth of the plan inside it (package).
- **What the bootings wait on wakes them in the order they came, never by a `watch`** — Tokio's `watch` spreads its
  waiters over notifiers picked at random, so starts waiting on one went on in an order no two runs shared, and the
  courier's paused run read its clock 162 times or 164; each hearer of the events is a channel of its own, sent to in
  the order it subscribed (package).
- **A check hands nothing but that it is one, and a transport not deployed and handed no member reaches nothing** —
  each transport makes its own member: the one a test hands, one from the environment where the agent is deployed, and
  otherwise one every call of which is refused; and each that listens says it holds the agent, so onboarding names no
  transport to know an agent lasts; the binary built all four unreachable members by name (package).
- **A deployed agent's package makes what it is not handed, and the binary makes no journal** — whoever runs the
  agent for good says so (`orexis::task::Deployed`), and the journal package then makes its journal, keeps the
  process's log in it and serves it, and what archives it opens its own archive and takes the last entries in its
  stopping, once every running package has ended (`Handed::stopping`); a check and a test say nothing, so a package handed nothing has nothing
  and a check reaches no disk and no port (package).
- **Each agent's image holds only what it runs** — `orexis-compose` builds `orexis-<world>-<agent>:local` with a feature of the binary for each
  package the agent loads and each whose crate those depend on; one image carrying everything was refused (a-package-brings-its-own-dependencies).
- **A CRL is always written, empty where nobody is revoked, and its horizon is the authority's** —
  `crlfile` makes OpenSSL demand a CRL from the issuer on every handshake, so a config naming an
  absent file or a CRL past its `nextUpdate` refuses the whole society and not the one agent; and
  taking an agent away is not the mirror of adding one — a re-run reports what the wiring no
  longer implies and `--revoke` takes it, keeping the bucket, since history that was true stays
  (#28, #29).
- **A guard asked `in text` is answered by the comment that names the option** — the test for the
  `crlfile` line stayed green with the line struck out, because the config's own comment spelled
  it; a directive is held to by whole lines.

## The rules the code lives by

1. **Code may reference T-Box terms; never an instance.** `planning:Desire` is fine;
   `"supplier"`, `"sensors/fern/moisture"`, a world's `:world` node are not. The single exception
   is the one identifier a process is handed at boot: its own agent id. Everything else is
   discovered from the documents. See [capability-packages](knowledge/decisions/capability-packages.md).
2. **A package is a crate at the repo's root, flat and named for it — `transport/mqtt` is `orexis-transport-mqtt/`,
   the kernel `orexis/` and the binary `orexis-agent/`, and what a family's members alone share a crate named for
   the family, `orexis-transport/`, which is no package — and a term lives in the namespace of the package that
   owns the concept.** journal, belief, sensing, prediction, planning, execution, speech, coordination and the MQTT
   transport each declare their words in their own `ontology.ttl`, beside the code that reads
   them; the kernel's `orexis:` keeps only what packages meet at. A package imports what lies
   beneath it and never above — belief, planning and execution import nothing of prediction, and
   outside planning the one name imported is `Planner` — and each package's layout test holds it to
   that. Which packages an agent runs is the [roles](knowledge/domain/kernel/role.md) its self graph
   says it plays, each of a class the package whose ontology declares it serves.
   Nothing assembles them: each registers itself, and `orexis/src/task.rs` is what one is handed. **A domain is documents and no
   code an agent runs**: `domains/<name>/` holds a vocabulary, its actions and its rules, and a world imports it
   with `owl:imports`; its one module of code, `ui/index.tsx` with the selects beside it, is how it is drawn in the history view, which no agent loads
   (a-replay-is-the-history-drawn-by-the-package-that-decides-it). Adding a way of acting is a node in a domain's `actions.ttl` — a
   precondition, an effect and an implementation — and nothing else.
3. **Nothing in `infra/` is world-specific.** It holds the services and what is true of the
   installation: the broker image, the installation CA, Grafana's material, the admin token. A
   world's broker config, its ACL, its certificates and its device credentials live with the
   world. Also: **no `.env` at the repo root, because nothing there is true of every world at
   once.** `infra/installation.ttl` says where the shared services are — the series store's URL
   and org, the images, and the pool a broker's ports are allocated from — and nothing secret;
   onboarding writes what an agent needs of it into that agent's environment, and derives
   `infra/compose.yaml` from it. What it allocated, `infra/installation.derived.ttl`, is the one
   document that names worlds, because a port is unique across the host and only the installation
   sees the host; a world names none of it and never learns what the others were given. What an agent may *do* with
   the store and the bus arrives as its own credentials, minted per agent into
   `world/<name>/secrets/<agent>/`, a directory of its own mounted whole into that container alone. The admin token lives apart
   from both, in `infra/secrets/`, and no agent ever holds it. See
   [series-and-bus-isolation](knowledge/decisions/series-and-bus-isolation.md).
4. **There is no shared store.** A world is documents; each agent builds its own belief base
   from them at boot and holds it in a volume of its own, so isolation is structural rather than
   enforced. An agent is told its id and given one world, mounted — it never learns that other
   worlds exist. See [where-the-belief-base-lives](knowledge/decisions/where-the-belief-base-lives.md).
5. **There is no config file for the model.** Topology lives in the world's documents, who each
   agent is and what it desires in documents of its own that say they are its, both authored in
   `world/<world>/`. Deployment facts
   (service URLs) are not beliefs anyone holds: what a world is connected to is derived by onboarding into
   `world/<world>/deployment.derived.ttl`, a graph of the world that is no belief, which a package reads as it
   starts; a credential, and the path of one, is still environment. See
   [world-graph](knowledge/decisions/world-graph.md) and
   [the-world-says-what-it-is-connected-to](knowledge/decisions/the-world-says-what-it-is-connected-to.md).

**What an agent BELIEVES about all of that is settled by one test: model it only if a belief
about it would change which plan gets selected.** Everything else is telemetry — logged and
reported, never believed. Anything the interpreter already knows is COMPUTED and never
asserted; what comes from outside is stored; and beliefs about other agents stay first-order —
what they SAID, never what they believe. See
[model-it-only-if-a-plan-would-branch-on-it](knowledge/decisions/model-it-only-if-a-plan-would-branch-on-it.md).

**And a SECOND axis, orthogonal to that one: the agent stack** — network, transport,
translation, the belief-revision seam, mind — sliced by representation rather than by timescale.
The transport has no position on the cognitive axis at all; an infrastructure failure becomes a
belief only by explicit modelling; and a peer's message is a speech act, not an observation, so
it takes a different path through translation — sensing for an instrument's bytes, speech for a
peer's document. See
[the-agent-stack-is-a-second-axis](knowledge/decisions/the-agent-stack-is-a-second-axis.md).

**A package is one task, and nothing assembles it.** Each package the agent's roles load is one async function: it
makes its core object - the planner, the executor, the deliberator - and loops, awaiting the events it hears beneath
its triggers, a kind of graph written, an arrival or the clock, calling its core and saying what happened:
belief revises what is written, planning plans where its policy says so and publishes, execution adopts and walks,
a transport listens or polls, sensing asks after what has fallen due, prediction offers its foresight - no package
linked to another (a-package-starts-itself, packages-meet-by-events-policies-and-activities). **It registers itself by
the linker** (`orexis::task::Package`), and the binary starts each one its roles load, naming none beyond linking its
crate. **What a task is handed is plain** (`orexis::task::Handed`): the store, the clock, THE EVENTS - where every
package says what happened and subscribes to what it hears, the one thing packages share - and what it is provided
(`orexis::task::Provided`), what a test hands in and the word that the agent is deployed. There is no runtime object, no pass and
no order between two packages; what a task says while it handles what woke it is heard when it next waits, its
graphs before its events, and a graph has one writing package. The run ends when nothing holds the agent
(a-package-is-a-task-that-awaits-its-events, the-agent-is-a-runtime-of-tasks, #1119 step 8). **A unit test holds a
package's core and never an async function; a world's test boots the agent on Tokio's paused time**, which runs
ahead whenever every task is idle, feeds its bus and awaits what the scenario ends in - so everything an agent does
of one thing happens at one instant, and a comparison that is wrong at exactly an instant is found
(`orexis-agent/tests/common/mod.rs`). A search is bounded by a budget in the unit it spends and continued at the
next instant. The executor's two doors, `tick` and `drain`, are what its walk and a test call.

**One principle explains most of the shapes above: control the derivative, not the value.**
Nothing here dictates an act — a cadence not a reading, a range not an aim, what is available
not the act taken, the step's effect and not its size. When a change you are making reaches DOWN
a level (a search setting a price, a world file pinning an aim, a model emitting an action),
stop: that is the one move this architecture refuses everywhere. See
[control-the-derivative-not-the-value](knowledge/decisions/control-the-derivative-not-the-value.md).

And one that catches people out: **there is no default world** — every command takes one as a
required argument and refuses rather than guessing, because a fallback puts a misconfigured
agent on the same topics as the real one.

## Start by reading the open issues

`gh issue list`. What is known to be wrong is tracked there, and several of the sharper questions
about this project are already answered in one. Re-deriving a known defect is waste; discovering
that your question is a recorded seam is a real answer.

Two roles are defined in `.claude/agents/` — `deliberate` for thinking a question through and
writing down the outcome, `implement` for carrying out something already decided — and two skills
in `.claude/skills/`: `snapshot-tests`, for the case suites, and `author-a-world`, genesis as a
procedure. They say what a role does and what to run; this file says what is true of the project,
and it wins wherever they seem to disagree. **A skill or a role is a procedure, so it names no path
that is not there**: `tests/test_knowledge.py` reads them as it reads the bundle, with no exemption
for a retired tree, since the snapshot skill pointed at the retired `packages/` tree for a week.

## Unfinished work: an issue is a debt, a seam is a decision

Three places can describe work that is not done, and they must not overlap.

- **GitHub issues** — actionable debt, with a definition of done. Something is *wrong* or
  *missing* and someone could close it. File one.
- **"Seams left open"** in a decision record — things deliberately NOT done, and why. A seam is
  a decision, not a to-do; it never becomes an issue and never gets closed.
- **`decisions/roadmap.md`** — direction. It points at issues rather than restating them.

The failure mode this avoids: a seams list quietly accumulating real defects, which nothing ever
closes, until it is a graveyard nobody reads. "Nothing aggregates two sensors on one property" is
a seam — it is a choice. "An observation is keyed by subject alone" is a debt — it is a bug.

**The reasoning stays in the bundle; the issue says what is left.** Do not duplicate the analysis
into an issue, and do not turn a decision record into a task list — link them instead.

### Telling an issue from a decision

A **decision record** explains why the code is as it is. An **issue** says the code is not yet as
it should be. Three checks, in order of how quickly they settle it:

| | issue | decision |
|---|---|---|
| can it be **closed**? | yes, by doing something | never — only superseded or amended |
| what changes when it is resolved? | the **code** | what someone **believes** about the code |
| how does the title read? | an imperative — *"key observations by subject and property"* | a claim — *"an observation is keyed by its subject alone, and that was wrong"* |

**A record earns its place by refusing something, and most changes do not need one** — a line in
*Principles* above and a good commit message is the ordinary ending. The test is not *did we
decide* — every commit decides. It is whether a real alternative was available and turned down: two mechanisms
and one chosen, a rule accepted here and refused there, a thing retired where rewiring was live.
**"We could have not done it" is not an alternative**, and a record whose only argument is that
the change was a good idea is a commit message with frontmatter — written twice, kept true
twice, and read where nobody was looking for it. The commit messages here are long and precise
on purpose; that is where *what we did and why* belongs. Measured 2026-08-29: 137 records, 15
with a section weighing an alternative, and `knowledge/` running 1.75 lines to every line of
code.

They compose in both directions, which is the part worth internalising. Fixing an issue usually
*produces* a decision worth recording. Writing a decision usually *emits* issues — the seams it
leaves that someone could close. `decisions/one-agent-many-sensors.md` did exactly that: the record
came first, and two issues fell out of it.

**The tell that you have misfiled something: an issue that argues both sides is not an issue.** If
it needs a section weighing alternatives, a choice has not been made yet, and the place for that is
a decision record — with the trigger for revisiting written down, so the next person knows when it
stops being theoretical.

## Commands

```bash
source .venv/bin/activate
pip install -e ".[dev]"
npm ci                 # the history view's toolchain — Preact, esbuild, TypeScript — for orexis-history and its tests

orexis-onboard <world>       # ONBOARDING: load the world as an agent boots it, derive what the documents
                             #   leave out (a broker's port, each agent's journal's, into infra/installation.derived.ttl),
                             #   then grant everything below the world has something for.
  orexis-topics <world>      #   each topic's filter, by one convention, into world/<world>/society.derived.ttl — needs nothing up
  orexis-influx <world>      #   a history bucket per agent, a metrics one where the world is monitored, each with a token that opens only it
  orexis-mqtt <world>        #   a credential per principal, and the broker ACL, derived — where its society names a broker
  orexis-compose <world>     #   generate world/<world>/compose.yaml from that world's roster, the broker only with a bus
  orexis-dashboards <world>  #   a Grafana folder per world: what its agents observe, and their health where monitored
orexis-explain <world> <agent>  # REFLECTION, not onboarding: one agent's season from its two buckets and its journal,
                             #   the fixed questions answered in the world's words, never a belief volume
orexis-history <world>        # REFLECTION too: a run drawn from every agent's journal and observations, by each domain's
                             #   scene and each package's layer — after the run, or --live on the loopback
orexis-firmware <world>      # a board's config.h, from the world it belongs to
orexis-infra-certs           # INFRA, not onboarding — the services' certs and whom they trust
orexis-infra-compose         # INFRA — infra/compose.yaml, from infra/installation.ttl
cd world/<world> && podman compose up -d      # one container per agent
podman compose build                           # each agent's binary, by its packages' features: after any change to a crate, orexis*/
pytest -q              # what testpaths names, walks left out: a few minutes. No infra needed.
pytest -q -m ""        # the walks too, as CI runs them on every pull request.
pytest -q tests        # the four files that read the whole tree: knowledge, layout, store, projects
pytest infra -q -n0    # 8 more, against the RUNNING broker and store — see below.
                       # -n0 is REQUIRED: they rewrite one acl.conf in place. It refuses without it.
lint-imports           # nothing the simulator's image holds may import onboarding
cargo test             # THE AGENT: its crates' tests
cargo clippy --all-targets -- -D warnings && cargo fmt --check   # and what CI's `rust` job refuses besides
```

`pytest`, `pytest tests` and `lint-imports` are the gates, and all must pass before a change is
done; the walks, which `pytest -q` leaves out, are CI's, and a pull request is not done until CI ran them
green; a world is held to what it does by the tests beside it, and `orexis-onboard` refuses one
whose documents will not load. `pytest infra` is a third thing, run deliberately, and it is not
part of them — and it must be run `-n0`, because `addopts` carries `-n auto` for everything else
and those eight tests cannot share a broker. They refuse rather than letting you find out: see
`infra/tests/conftest.py`.

**`infra/tests/` is a contract with the infrastructure, not with the code.** It holds mosquitto
and InfluxDB to the behaviour the isolation design leans on — that a revoked grant stops delivery
to an already-connected client, that a rotated credential is refused at once, that one agent's
token cannot reach another's bucket. None of that is guaranteed by MQTT or computed by anything
here; it is how those two services happen to behave, so it is worth re-proving whenever they
change. Both files report the version they ran against and assert nothing about it: bump
`MOSQUITTO_VERSION` in `infra/mosquitto/Containerfile` or the Influx image in
`infra/installation.ttl` (then `orexis-infra-compose`), rebuild, and re-run `pytest infra -q -n0`.

**Onboarding is the phase between a ratified world and a running society** — see
[onboarding](knowledge/domain/onboarding/onboarding.md). Its generators all read the world as an agent boots
it and grant exactly what its wiring implies, so adding an agent and re-running `orexis-onboard`
is the whole of deploying one. They stay separately callable because rotating one service's
credentials should not touch the other's.

**Its code is in `onboarding/`, and no image holds it.** `orexis-influx` reads the admin token, which opens every bucket and
which no agent may ever hold, so the surest guarantee is that the code using it is absent from every image: the binary's is
compiled from the crates, `orexis/` and each `orexis-*/`, the simulator's `simulation/Containerfile` names no `onboarding/`, which
`tests/test_layout.py` holds, and `lint-imports` holds the direction, `simulation/` and `documents/` never importing
onboarding. `orexis-influx` and `orexis-mqtt` need infra up;
`orexis-mqtt` must run before the broker will start at all, since its ACL is generated and
mosquitto refuses anonymous clients. It then **reloads** the broker itself (SIGHUP, not a
restart — connected agents keep their sessions), so adding an agent or a world still interrupts
nothing.

Beliefs are the agent's: **authored** once at birth from the world's documents, never touched by
start or stop. A volume lived in keeps the agent's own graphs and reads again only the common
graphs a document put in — the ontologies, the domains, the world's common beliefs — which
is how an updated ontology reaches a running agent. Anything that would reset an agent's own beliefs on a
restart is a bug, not a convenience.

## Traps worth knowing, and one that is closed

**Ask what a thing IS; do not walk a subclass path.** The boot derives the `rdfs:subClassOf`
closure of every ontology graph into a graph of its own, and every graph says of itself every
kind its class is beneath, so a text asks `GRAPH ?m { ?g a planning:WantGraph }` and walks nothing. A seventh
hand-rolled walk was once refused for exactly that reason. See
[one-graph-both-engines-read](knowledge/decisions/one-graph-both-engines-read.md).

- **Name the graph CLASS, never an instance — and scope by MODALITY when you leave belief.**
  `?d a planning:DesireGraph` unions every instance of that class, exactly as `store.graphs_of(BELIEF)`
  does, so a scoped query keeps the property the rule below exists to protect. A MODALITY
  class is a legitimate thing to name; a graph instance never is. (This first carried a
  sharper warning — that a want and a fact would share their shape, so an unscoped query would
  return the wanted value beside the observed one. That hazard is gone: what an agent pursues
  is SHACL, not belief-shaped data, so the two cannot be confused. The rule survives its
  motivation because naming a class rather than an instance was always the right discipline.)
  See [a-desire-is-a-shape](knowledge/decisions/a-desire-is-a-shape.md).
- **Never wrap `GRAPH <…>` around a SELECT.** What the world states is SEVERAL graphs — asserted,
  derived and entailed, for the vocabulary and for the world, plus whichever a package owns —
  and a reader hands `store.query` the list `store.graphs_of(BELIEF, common=True)` answers, merged as the default graph, so an ordinary pattern reads all of them.
  Never count them: the kind is a class, whose a graph is its metadata's to say, and `graphs_of` asks. A basic graph
  pattern inside one `GRAPH` clause must match entirely *within* that graph, so narrowing it
  returns **nothing** the moment a fact you wanted lives elsewhere, silently, because an empty
  result is not an error. Updates are the exception and must name their target; a `rules.ru`
  writes `$given` and `$derived`, or `$into(pkg:SomeGraphClass)` when its package owns a graph —
  a graph *class* is a T-Box term and genesis resolves it, so **no rule names a graph**.
  The 0.1.0 suite's provenance test refused a narrowed SELECT. See
  [who-put-the-fact-there](knowledge/decisions/who-put-the-fact-there.md).
- **An update's WHERE reads the unnamed default graph unless `USING` says otherwise**, and the
  engine's `query` the same unless `default_graph` is passed — so a rule text run raw against
  the engine binds nothing, silently, though every graph it names is there. `store.query` and
  `store.construct` are HANDED their graphs — the reader states the kinds it means and the
  instant it stands at, `graphs_of` answers with the list, and the store adds nothing to it
  (a-reader-states-the-kinds-it-reads); a text that reads one graph asks its kind in the
  `GRAPH` clause it reads it in, and is handed no default at all.
- **A graph IRI is an instance, so rule 1 applies to it.** `orexis:WorldGraph` is the term code may
  name; `…/graph/world` is not, any more than a world's `:fern_agent` is. Ask `store.graphs_of(BELIEF, common=True)`.
  Two things are still named and both are writes or the bootstrap root, never a reader
  enumerating what to read — adding a graph everyone reads is a document that touches no Python.
  **A PER-AGENT graph is asked for the same way**: `store.graphs_of(<kind>)` answers with every
  graph this agent owns of a kind — its records, its desires, its wants, whatever a package
  puts under a kernel kind — by reading the classification each
  graph's OWNER wrote when it created the graph (`Store.classify`): the ledger its record, the
  keeper its promises, review its three, the derivation each want, sensing each prediction, genesis
  the pick record and the roots. A graph that does not exist until its agent does cannot be
  declared in a T-Box, and boot used to type them by matching names against a prefix each
  class declared — the one reader that depended on a name. A kind no runner asks for —
  review's three, the scopes — is read by its package alone, and no class
  hides anything from anyone. And a reader that means its OWN gets
  its own: the belief base tells the store whose it is, the classification says whose each
  graph is, and every list of the agent's graphs is kept to that owner — a graph saying no
  owner is anyone's. A graph's NAME is for eyes: the helpers
  spell a readable convention for writers, and `tests/test_layout.py` refuses a reader that
  imports one — a reader asks the class. Every one of those answers comes from the graph's
  metadata graph, which says its kinds, its owner, its arrival and its period
  ([metadata](knowledge/domain/kernel/metadata.md)). A graph's metadata carries every kind its class is
  beneath, so a text asks `GRAPH ?m { ?g a planning:WantGraph }` and walks no path.
- **SPARQL prefixes: every text the agent runs declares its own**, `PREFIX name: <iri>` at its head as SPARQL
  says it — a query in Rust, a rule in a package's documents, an action text, a rule and a desire select in
  `domains/` and `world/` alike. The binary's store parses with no prefix of its own: a table gathered by walking
  every linked package's documents was refused, since a text is parsed once and kept by its text, so its length
  costs nothing after, and the table made every text depend on which packages were built in. A piece spliced into a
  text is declared by the text it is spliced into. The Python tools keep `documents.store.NAMESPACES` for what they
  read, which `tests/test_store.py` holds the domains and the worlds to.
- **A test that asserts inside a loop can assert nothing.** An empty result set is not an error,
  so the body never runs and the test is green. The repo-root `conftest.py` traces the at-risk
  tests — an `assert` inside a loop over something that could be empty — and fails the run if a
  test function executed no assertion in any of its cases. It does NOT catch a parametrisation
  that generated zero cases, nor a glob that still matches but no longer covers what it is named
  for; both have happened, and both are still found by hand. See
  [a-test-that-asserted-nothing](knowledge/decisions/a-test-that-asserted-nothing.md).
- **The engine's own query parameters reach only a variable the query PROJECTS at its top
  level.** pyoxigraph's `substitutions=` (SEP-0007) was measured refusing a subquery that does
  not project the variable and every aggregate that does not group it — which is the shape of
  every estimate — so the kernel's own simple queries bind that way and a rule text takes its
  parameters as `$tokens` through ONE binder, `store.bind`: whole-token match, values
  rendered as the terms they are, and a token nobody bound REFUSES. A chain of `.replace`
  left `$about` in the dosing rule to parse as a free variable, and the prediction matched
  an observation of any property (#500).
- **A property path whose end is bound by a `VALUES` inside a `FILTER NOT EXISTS` is
  evaluated per candidate, not once** — folding a second excluded class into the own-graphs
  query that way took it from 2 ms to 600 ms at the start of every pass, and two plain
  filters cost what one did. Measure a query you reshape, not only one you write.
- **A pattern under `FILTER NOT EXISTS` is left untranslated by rdflib's algebra, in two
  shapes a walk of the parse tree misreads** — under the node's KEY it sits as a triples block,
  not a BGP, whose entry lays a predicate-object list flat (`?c :p ?a ; :q ?b` is one entry of
  six terms, not two of three) and from which every nested filter has been popped; the
  translated group, nested filters and all, hangs beside the key as the ATTRIBUTE `graph` that
  rdflib's own evaluator reads. Read off the key alone the market's `Calling` answered
  anything, and chunked alone it would have read everything but `answered`, the unsafe side
  (#908); `footprint._triples_in` reads the key three terms at a time and the attribute as any
  group, recursively.
- **An `OPTIONAL` group and a joined subselect are evaluated on their own, before the join.** Two
  patterns in an `OPTIONAL` that meet only through a variable the outside binds are a cross product,
  every possible world against every ended period in `take`'s candidate read, 24 ms a call where
  joined within the group it costs 0.3; and a `{ SELECT (COUNT …) }` joined into a read was evaluated
  again per row, 16 of the frontier's 19 ms, where asked apart it costs 0.7. Both grow with the cone, so
  they hid on small searches: five disks took 72 s and take 3.4 (`orexis-planning/tests/bench/`).
- **A `BIND` inside a `UNION` branch cannot see a variable bound outside the union.** The
  branches are evaluated on their own and joined with the surrounding pattern afterwards, so
  the tidy form — state the preamble once, then `{ … } UNION { … }` — leaves every outer
  variable unbound where the arithmetic runs. Measured on the courier's distance heuristic: it
  returned 0 for every world, no error and no empty result, which reads as "already arrived".
  Repeat the preamble inside each branch.
- **An operation this engine lacks binds NOTHING — it does not fail.** `duration / duration`
  and `duration * number` return unbound in pyoxigraph, and so does every cast of a duration
  to a number (`xsd:decimal(?a - ?b)`, measured on 0.5.9 and again on 0.5.11: only a dateTime's `HOURS`, `MINUTES`
  and `SECONDS` bind, so no rule can measure the stretch between two instants, which is why a
  committed step states its window's lengths in seconds beside the plan's instants), and so does
  `dateTime + dayTimeDuration` at about a third of the seconds of a minute — deterministic per
  instant, measured on 0.5.11, so a round said at an unlucky instant had no `closesAt` and its
  venue stayed open for ever — where `dateTime - dayTimeDuration` binds at every one, so an
  instant ahead is the instant LESS a negative duration (`- xsd:dayTimeDuration("-PT30S")`), and so does a decimal division whose
  dividend is an exact zero (`0.0 / 0.25`; cast the dividend to `xsd:double`), and so does a
  decimal PRODUCT past the engine's eighteen fractional digits (`0.5 * (0.02 / 0.375)`; round
  the repeating operand to six places first, as every derived number here is written), and so
  does an exact-zero decimal PRODUCT by a decimal (`0.0 * 0.5` bound nothing where `0.0 * 1`
  bound zero, measured in #642 — cast a factor that may be zero to `xsd:double`), so a
  column computed that way reads empty for every row and no query errors, no test goes red.
  And `a / b * c` is evaluated as `a / (b * c)` — measured, `0.02 / 0.375 * 1000000` gave
  five hundred-millionths — and `a - b + c` as `a - (b + c)`, `10 - 2 - 3` giving 11 on 0.5.11 (#944),
  so parenthesise every chain of two operators. And `GROUP_CONCAT`
  over an IRI binds nothing — no column at all, measured — where `GROUP_CONCAT(STR(?x))`
  binds; `find_wants` reads a want's several abouts that way and `test_wants.py` pins it. And a
  `SUM(IF(?o = "failed", 1, 0))` over a row whose `?o` is unbound binds nothing for the WHOLE
  column, not nought for the row — coalesce first — while an `EXISTS` inside a projected aggregate
  is evaluated against the default graph, not the `GRAPH` block the rows came from; both measured
  on a metric's select (#826), and the planner's cone read still counts OPTIONAL rows for it. It is the
  same family as the empty-result trap above, arriving through arithmetic and aggregation: measure an unfamiliar operation on a
  literal before building a column on it, and pin what you measured, so the day the engine grows
  the operation the guard says so.
- **Stray host processes are the usual cause of doubled data.** A leaked publisher from an
  earlier run keeps writing to the same topic, and both readings get ingested. `podman compose
  down` removes a society deterministically, which is half of why deployment is containers.
  Simulated devices are containers too, and belong to their world's compose project — the
  world knows they exist, so nothing is told by hand which subjects to pretend to be.
