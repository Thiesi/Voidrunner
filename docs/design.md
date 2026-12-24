# Voidrunner design

This is Voidrunner's normative game design: rules, screens, saves and
presentation. It was imported from NetBBS's design document
(`docs/NetBBS-design-doc.md` at Thiesi/NetBBS@61de9c2c) when the game moved to
this repository (Thiesi/NetBBS#1214), and is maintained here from now on.
NetBBS's own document keeps only how NetBBS hosts the door.

Read the imported text with three conventions in mind:

- **Issue numbers** such as "issue #421" refer to Thiesi/NetBBS, where the work
  was done. Issues in this repository are written `Thiesi/Voidrunner#N` until
  the imported numbers are gone.
- **Section numbers and guides** ("section 13.4", "the door guide") are NetBBS's
  documents.
- **Paths** under `src/netbbs/` and `scripts/` are NetBBS's; here the door is
  `voidrunner.py` and the tools live in `tools/`.

## Game rules, careers and screens

Voidrunner saves retire their legacy paths at schema version 2 (issue #421).

The save validator rejects unknown fields and neither `schema_version` nor
`galaxy_version` has ever moved, so "additive only" has been the sole
compatibility strategy: every feature added since launch carries a runtime branch
for careers that predate it, spread through domain and UI code rather than
isolated behind a migration. There are eight such shapes -- the pre-tactics fight
rules and the `tactics is None` forks, legacy futures contracts and their price
multiplier, cargo with no recorded acquisition cost and the `uncosted_*` ledger
fields, duplicate mission ids, sequential squadrons without a `formation` record,
and the pre-`scores/` `leaderboard.json`.

There is no migration. `SCHEMA_VERSION` becomes 2, a schema-1 career is refused
with a message that says the save predates this version and a new career can be
started, and the eight runtime branches are deleted so the validator can require
the new shapes. This is a door game whose affected population is a handful of
pre-overhaul careers on a handful of nodes; a migration for them would be more
code, and more code that can go wrong on someone's save, than the thing it
protects. Hall of Fame records are the exception worth keeping, because they
outlive careers by design, including for pilots who never launch again: a
`leaderboard.json` predating `scores/` is imported in full, every row of it, and
the old file is retained. Because that writes files other sessions own, the
import runs under the maintenance gate -- the same exclusion a restore takes, and
the one thing that guarantees no pilot session is aboard -- and a launch that
cannot take the gate skips the import rather than racing a live checkpoint. It
belongs to the launch, not to a career: it runs before the career is loaded and
whatever the load then decides, so a node whose only returning caller is refused
still imports its rankings. It is complete-or-retry: attempted on each launch
until every row has been written, so neither a busy node nor a transient error
strands a historical ranking.

The refusal is a first-class outcome, not an error: it names the reason, changes
nothing by itself, and offers to begin a new career. Declining leaves the file
exactly as it was, so a caller who wants to fetch the old build first can. There
is one active save slot per pilot, so accepting the offer takes it: the schema-1
document is retained as a recovery copy and the new career is written in its
place. Not `.previous`, as first planned -- `.previous` is the *preceding
checkpoint*, so the launch tick that follows registration would overwrite it and
the retention would have been a promise good for one turn. The recovery namespace
is the one that is never removed, and is already where a rollback puts the career
it replaces. Failing to archive fails the replacement, because taking the slot is
not worth losing what was in it. That is a deliberate replacement of a
readable-but-unsupported career, not the case `write_save` refuses, which is
overwriting a career it cannot read at all.

Shipped as a single slice: `SCHEMA_VERSION = 2`, the refusal path, and the
deletion of the branches it makes unreachable, together, because a half-retired
legacy path is worse than either end state. What the validator now requires,
rather than tolerating and repairing, is the list itself: every fight carries its
tactical state and the hull it started the exchange with, every futures order
names its station, its goods cost and the stock it reserved, every unit in the
hold has an acquisition-cost lot, active contract ids are unique, a two-raider
encounter carries its formation record, an economy event names the stations it
reaches, a career records the contraband milestone step it was awarded under, and
the four fields a pre-overhaul career could omit are present. The repairs those
shapes needed are gone with them: no per-turn id renumbering, no `uncosted_*`
ledger totals, no second set of fire and evasion rules, and no leaderboard read
on the commit path. The id counter's own maintenance stays, because the counter
is derived state rather than a saved invariant, and a posted offer keeps its id
after acceptance, so uniqueness is a property of the active contracts and not of
the board.

Splitting the module into a package
(`domain.py`, `save.py`, `ui/`) is a follow-up to that slice; the launcher
resolves the door through `resolve_bundled_door_path`, which would need a package
entry, and the tests import the module by path.

Voidrunner's showcase development is tracked in issue #310. Completed station
actions (including trading, equipment, crew, contracts, scans, faction rewards,
landmarks and retirement) are committed before their success acknowledgement;
leaving a nested menu is not a prerequisite for saving. Each completed
route hop commits before another departure can be chosen. A failed checkpoint
stops play and retains an explicit error instead of accepting further actions.
Cancelling initial career launch creates no new career, invalid customs keys
make no changes, and the shipyard's displayed upgrade letters work directly.
Interrupted journeys resume before station access. Departure costs and turn
advancement, encounter selection, opponent damage, combat outcomes, mission
payouts, docking, and customs decisions commit with their corresponding progress
state before narration or further input. A restart preserves the event RNG state
and cannot reroll an encounter or duplicate a reward. Only the interrupted hop
resumes; the pilot can plan the remaining route after resolving it. Existing
galaxy seeds stay compatible; schema-1 careers are refused at load rather than
carried forward, as described above.
Career loading validates the supported schema and galaxy-generator version,
record shapes, types, references and gameplay ranges before any startup write.
Missing additive fields retain their legacy defaults; unknown structural fields
or unsupported versions stop play rather than being silently stripped. Galaxy
generation remains version 1 with its original seed/RNG call sequence.

Unreadable or invalid careers enter a read-only recovery screen; they are never
renamed or replaced by an automatic new career. Each changed checkpoint retains
the preceding readable file at `<user_id>.previous.json` before replacing the
current save. Rewriting an identical checkpoint does not age this copy. If the
current file is missing but a previous copy exists, recovery is still required.
The screen shows the candidate's callsign, day, credits and whether travel is
pending. Restoring it explicitly rolls back progress to that checkpoint, requires
a final confirmation, and first retains the original bytes in a unique recovery
copy. Back/EOF writes nothing. Unreadable or oversized originals, invalid previous
copies, versions this build cannot recognise and failed preservation require
manual SysOp repair; there is no caller-facing reset that bypasses preservation.
A career from a *known older* schema is the one exception, because nothing about
it is in doubt: it is offered a new career instead, and accepting still preserves
the old document, as a recovery copy, rather than bypassing preservation.
Recovery copies are limited to eight per pilot; a SysOp must archive older copies
manually before another restore, and a refused career is not replaced at all once
that limit is reached. The pilot session lease covers recovery as well as normal play.
This local previous-checkpoint copy is not a substitute for node backup coverage.

The optional Pilot Guide is reachable from the station deck without changing
state. A new pilot still docked at Freeport on day zero may accept one introductory
delivery to an actual connected station. Its legal cargo follows that station's
demand; the quote includes procurement, a return fuel reserve, crew wages, gross
payment and destination danger. No galaxy RNG calls or generated systems change.
Acceptance is explicit after paginated terms, consumes an ordinary active-contract
slot and tracks the objective. The job has no deadline, uses normal market and
delivery rules, and cannot be taken again after completion or abandonment in the
same career. Its payment covers the quoted cargo and round-trip fuel/wages plus
200 credits; changing prices, detours and encounters can change the result.
The guide explains buying cargo, jumps advancing game time, refuelling, first
upgrades and encounter choices, and retains a recap of active commitments for
returning pilots. Reading or declining it neither writes a save nor advances time.
Accepting First Flight returns straight to the station deck, which shows the next
step (market, quantity, chart destination) as a result line (issue #415).

What the game has to say before its first screen is part of that screen, never a
line written ahead of it: every screen begins by clearing the terminal, so a line
printed first is erased before it can be read (issue #641). The first Command
Deck of a session therefore opens with the pointer to the Pilot Guide for a new
pilot, or with a welcome and the recap of commitments for a returning one, shown
once in the place results are shown. A pilot whose last session ended
mid-journey is told so on a screen that waits for a key, since the encounter's
own first panel follows it. A new career after retirement, and a career rolled
back to its previous checkpoint by the recovery screen, announce themselves on
their first deck the same way.

Escape answers No at every yes/no confirmation and cancels a quantity field,
erasing what was typed (issue #413); prompts say so. Unsupported keys still do
nothing at either prompt.

Voidrunner uses one terminal-key decoder for menus and text fields, with UTF-8
or CP437 text decoding according to the active display encoding.
Unsupported special keys, terminal control strings, and bracketed paste cannot
become menu commands or confirmations. Partial sequences survive transport gaps;
a lone Escape is harmless and does not block indefinitely. CRLF submits a field
once. Callsign editing supports combining accents and wide characters, bounds
both character count and display columns, and normalizes submitted text to NFC.
Quantity fields accept ASCII decimal digits.

An action's result is a status line (issue #38), not a printed line held by
"Press any key". The next page drawn carries it in its own bottom border, after a
mark for its tone: done, refused, or just said. There it costs no row, and it
shares the border with the session clock. A result too long for the border takes
body rows above it, which page budgets reserve through the frame's row count; a
page measured without that reserve cuts the result into the border instead of
scrolling. The status stays while the screen that first shows it is redrawn or
paged, and goes once another screen is drawn, so an accepted contract is reported
on the board it returns to. Lists without a border, such as the futures picker,
lead their notice with it. The status is session state and is never saved. Only
fatal errors, a resumed journey's own page, and failed recovery still wait for a
key, because nothing follows them that could show a result.

DOOR32 comm type 2 selects the inherited socket as the terminal transport on
Windows and POSIX. Telnet control sequences are discarded before the shared key
decoder sees them; escaped IAC is data, and CR-NUL and CR-LF submit once. Output
is encoded first, then literal IAC bytes are doubled. Option negotiation stays
with the host. The door closes only its own inherited handle on return and does
not shutdown the connection or change its blocking mode. Socket EOF and reset
use the existing career checkpoint path, including when output detects the
disconnect. A storage failure remains an error even if its diagnostic cannot
reach the disconnected caller. Stdio remains the default for other launches.

Known host allowances use a monotonic deadline measured from door launch:
NetBBS supplies `session_limit_seconds`, classic drop files supply minutes.
Every page shows remaining time in its bottom border, refreshed when drawn,
so pagination cannot hide it. At three minutes a single top-row warning
preserves the current prompt and partially typed input. Idle reads, partial
keys, resize waits, storage-lock waits and the splash hold still honor the deadline. The door
reserves the smaller of one second or ten percent of the allowance, commits
the career and then reports its return to the BBS. A failed save stays an
error and is never retried by the expiry path. Missing or invalid allowances
do not bound play; zero expires immediately. Time limits are session metadata,
never save data, and resizing does not restart the clock.
Expiry is distinct from a disconnected input stream, so a caller waiting at an
outdated-career or recovery prompt also receives the graceful return message
without replacing the existing save.

Voidrunner's Back key is `B` on every screen below the station deck, and `B` is
never a live action anywhere (issue #400). List screens allocate their selection
letters from `choice_letters`, which skips `B` and the screen's own hotkeys;
bribes are `P`, the combat information toggle is `I`, and derelict boarding is
`S`. `Q` stays accepted as a quiet alias for Back where no action uses it; on
the deck `Q` saves and disembarks, and the deck's `B` opens the read-only Mission
Board. Choosing a connection on the direct chart is the one irreversible chart
action, so it ends with a yes/no confirmation that states the fuel cost, the
destination's danger (or unknown) and that a day passes; No retains the chart
with a cancelled-departure result and writes nothing. Contract and route jumps
keep their existing preview screens and deliberate Jump actions.

Every hotkey the game prints is written `[K] Label` -- one style, everywhere
(issue #400). The game used to mix three: `[B]ack`, `[B]Back` and `[B] Back`,
sometimes two of them in one action bar. Of the two styles the report named,
`[B]ack` is the one that cannot be carried through, because a hotkey is not
always the label's first letter and is not always one letter: `[1-9] Details`,
`[<>] Page`, `[M] Commodity Market` and `[X] Expand` have no inline spelling.
So `[K] Label` it is, and it was already what every dynamic list row and every
combat detail line used. The bar's label is the word the detail line leads with,
so no action is named twice; that is what renamed the combat verbs Brace to
Guard and Bribe to Pay bribe, and it is why Guard rather than Brace, since `B`
is Back everywhere and a stray Back must never spend a combat turn. The saved
field stays `brace_ready`. The style costs a narrow terminal a row: at the 40x12
floor a bar of five hotkeys wraps to two rows where the glued spelling took one,
so a page holds one row less and the wrap can fall between a key and its label.
That is paid for by the paginator, which measures the bar it will actually show,
and it is worth one row not to make the player learn two spellings of the same
thing.

At every action bar -- service pages, the chart, the mission board, the star
map, the route planner and the draft editors alike -- whitespace and unsupported
terminal keys are absorbed at the prompt rather than reprinting the page; an
unknown hotkey still redraws so the action bar is shown again (issue #416).
`read_command_at_prompt` is the single reader for a command key, so the rule
cannot hold on some screens and not others. No screen may therefore treat whitespace
as a hotkey: the Pilot Record and Hall of Fame previously left on an unlisted
Space, which both cost a redraw for every stray keypress and contradicted `B`
being Back on every screen. Counts in prose are pluralised and the board says
"New offers on day N".

Every paged Voidrunner screen shares one paginator (issue #418). A screen names
its content as groups -- a wrapped line, an authored silhouette, a keyed list
entry -- and the paginator keeps a group whole where it fits, continues it on the
next page where it does not, and never repeats a selection letter on one page.
Prose screens are the degenerate case: every row is its own group. Capacity is
measured once, from the wrapped title and the action bar the caller will see.
Page movement is clamped in one place, for both spellings of the paging keys
(`<`/`>` and `P`/`N`), and a screen pages with the pair it advertises, because
`N` is a live action on screens that do not page with it. A screen that measures
or clamps for itself will disagree with the rest at some terminal width, so it
must not.

The loop itself stays with each screen. A single driver owning Back, paging and
dispatch for every paged screen was considered and rejected: it would rewrite the
control flow of some thirty screens in one change, against a test suite that is
their only safety net, to remove one line per screen that the shared page step
already removes. The paginator is the part that was genuinely duplicated.

Route planning starts from something real (issue #415): the chart's route
planner opens its destination picker at once instead of an empty screen, the
ledger lists Opportunities first, and the ledger's route draft pre-fills from the
best remembered lead when one exists. Counts in prose are pluralised.

Contract details state only the notes that apply (issue #412): the cargo-basis
note when cargo of that commodity is already aboard, the crew-wage note when crew
is aboard, the survey note for survey contracts whose target is still uncharted,
and the unknown-danger note when a leg is uncharted; the general reminders live
in the Pilot Guide. A blocked survey says only that revisiting cannot complete
it, because scanning cannot complete it either. Every offer's earlier pages say
where Accept is instead of hiding it, First Flight included. One-page screens
drop Prev/Next from their action bar but keep the page counter, and a screen is
paginated against the bar it will actually show, so dropping the tokens can be
what makes it a single page. Market rows carry no filler status word, the
exchange reminder appears once in the catalog, and a row that would overflow the
terminal gives up its depth figures first and its hold count only as a last
resort -- never a truncated word -- so a tagged contraband row still reads as
one row, and a terminal too narrow for even the shortest form keeps the whole
row and wraps it.

A hop's narration is retained for the next deck page (issue #410): the departure
charge itself -- fuel burned, fuel left, crew wages paid and credits on hand --
then events, discoveries, encounter and combat outcomes, customs results,
settlements and mission completions appear as `Result:` lines on the first
Command Deck page after the jump, and are cleared by the next deck action. The
report is session state, never persisted and bounded to the newest eight lines.
Those lines are fitted into the rows the deck leaves free, so a busy arrival
never pushes the deck's own services onto a second page (#95): while the deck
fits one page, the longest results give up their second rows first, cut at a
word with `...` (prose such as a sector's story, which the Archive keeps, or a
market's standing trait, which the chart shows from then on), and if one row
each is still too many the oldest go, the departure charge first, whose fuel
and credits are on the gauges below. First Flight's arrival was nine rows of
results where seven were free at 80x24. A deck too tall for one page by itself
(40x12, the expanded view) pages with every result whole. A journey resumed after an interruption
therefore reports the phases it actually replays, not the ones that completed
before the interruption: narration is a convenience for the caller who is
sitting there, and is not worth a save field or a resume-consistency rule of
its own.

Posted deliveries scale with the pilot's hold (issue #408): a board draws the
quantity between three and the larger of ten and two fifths of cargo capacity,
so a Shuttle's boards keep their existing range while a Carrier sees bulk
contracts whose reward scales with the quantity. Spot-stock pools do not limit
contract cargo, which gives large hulls work that depth cannot throttle. A
board is therefore reproducible from its seed, station, day and the pilot's
hold rather than the first three alone; posted boards are persisted and are
never regenerated under a pilot, so offers already on a board never change.

Completed legal contracts (deliveries, surveys and escorts) earn one point of
Concord standing each (issue #407), so a contract-running career reaches the
commission without combat; lost or expired contracts earn nothing. Combat and
story rewards are unchanged. A bounty pays its Concord standing through the
kill, not the contract. The award is stated where the player meets it: contract
terms name it before acceptance, the completion message and pilot log name it
when it is paid, and each faction contact screen names how its own standing is
earned.

Contract boards retain up to four posted offers per station for three game days
from generation. Station checkpoints prepare offers and expire old jobs before
the caller opens the board; browsing and backing out write nothing. Viewing or
accepting offers does not replenish them; jumps
advance game time. Posted terms and consumed offers survive restart. New careers
may hold at most three active contracts; legacy over-limit careers retain every
job but cannot accept more until below the limit. IDs are unique across active
jobs and cached offers, and the validator requires it: a document that repeats one
is refused rather than repaired.
Deadlines are inclusive: a contract is eligible on its deadline day, expires
before rewards or mission encounters on the next day, and is never paid late.
Already-charted survey offers are unavailable. Selecting a posted or active
contract opens its complete terms without writing. Details include the named
target and coordinates (without charting it), minimum hops and first bearing,
inclusive deadline, cargo procurement and hold needs, gross payout, and estimated
remaining cash outlay at current prices. Estimates explicitly exclude sunk cargo
cost, repairs, detours and market changes. Escorts warn of a fight on every jump,
including detours and other concurrent escort jobs. Survey contracts use a
SURVEY label and explain that arrival or a scanner discovery can complete them.

Acceptance is a separate action on the final details page. One active contract
may be tracked, persisted across sessions and shown at the station and chart.
Tracking reveals its bearing, not remote market or danger information. Abandonment
requires a final confirmation, forfeits the reward with no extra fee, retains
cargo, and does not repost the offer. Completion, expiry and abandonment clear
tracking. Contract lists and detail text paginate to terminal dimensions, with
Back on every page. Broader map/route planning remains in issue #310.

Contract details offer a read-only Route screen, including for posted jobs before
acceptance. It plots every connection to the named target, while uncharted
intermediate names, economy and danger remain hidden. The contract target's name
and coordinates are public terms, not a chart discovery. Active routes account
for queued bounty re-entry, fuel, wages, refuelling stops and inclusive deadlines.
The chart also opens the currently tracked contract route directly.

Jump next is available only for a current, unexpired active contract while docked
and with fuel for that leg. A survey target must still be uncharted: discovery
retained from a destroyed journey cannot be repeated for a reward, so its contract
is explicitly blocked and can be abandoned. It tracks the selected contract and checkpoints that
intent, then uses ordinary durable travel for exactly one jump. The pilot chooses
again after each outcome; diversion, completion, failure, expiry, fuel or crew
changes cause a fresh route/budget. No unattended remainder is resumed after a
restart. Browsing, Back and EOF do not track, accept or travel. At the destination,
delivery shortages are explained; bounty jobs still require ordinary re-entry
rather than a fabricated in-place encounter. General named-destination routing follows the same one-hop control described below.

General navigation opens a screen before asking for a destination. Its paginated
picker lists charted system names; uncharted contract targets remain available
through their contract route. A selection is a temporary route preview and writes
nothing. Back, destination cancellation and EOF leave the career unchanged.
The preview shows every leg, unknown threat labels, fuel, wages, manual refuelling
stops and active-contract deadline estimates. Jump next validates and flies one
ordinary durable leg, then retains the result and recalculates. Refuelling does
not need to fit the whole journey into one tank. Choosing a new destination or
leaving the screen interrupts the plan; selection must be made again after Back
or restart. No multi-hop execution or yes/no dialogue remains in this screen.

The spatial star map is a read-only view of the existing seeded coordinates and
connections; it does not change galaxy generation or save state. It opens in the
current sector with next/previous sector navigation and a galaxy overview. Known
stations, the current position, tracked objective and an explicitly plotted route
have distinct ASCII markers, with a paginated list alternative and exact-coordinate
station inspection. The list is always available; the spatial map needs the room
the 40x12 floor guarantees.
Projected cell collisions are labelled; the exact list/inspection remains authoritative.
Only discovered station details are public, except a contract's named target.
Uncharted route points show bearings and unknown danger. Ordinary connection lines
join charted endpoints; the plotted path can cross uncharted space without revealing
other links there. Contract/general navigation opens the map with its current path.
Map Back returns to the same route; inspecting never charts, tracks or travels.

Engineering-yard and crew screens paginate by wrapped rows and negotiated height.
Narrow screens stack upgrade/crew terms instead of wrapping padded table borders.
Keep each label, price and benefit together when the entry fits a fresh page.
Credits appear in the page heading; fuel, hull, hire costs, ongoing wages and refit
terms remain available in full. Direct action letters keep their meanings across
pages, with previous/next punctuation keys and Back always present. Completed or
rejected actions report their result in the refreshed screen's status line. Back,
paging and cancelled action prompts do not checkpoint or spend. Confirmation is
only behind a chosen purchase/dismissal action, and existing durable action
checkpoints still precede success acknowledgement.

The direct-jump chart uses height-aware connection entries rather than a fixed
79-column table. Fuel stays in the heading; each connection retains its bearing,
known sector/economy, danger or unknown label, jump cost and tracked-next marker.
Entries remain together when they fit a fresh page, and overflow can always be
browsed with previous/next controls and Back. Standard connection keys stay stable;
exceptionally dense charts reuse the reserved-key-safe alphabet only on later
pages. Rejected departures and scan results remain visible on the refreshed chart.
Browsing does not change the career; scans and travel retain their existing rules.

The station command deck uses the same bounded paragraph pagination as service
screens. Credits and Exit remain in every page's controls; service hotkeys keep
their meaning even when their labels are on another page. Compact telemetry uses
explicit hull/fuel fractions and cargo used/capacity, without treating a full hold
as healthy or an empty hold as damage. Contraband and economy-event warnings can
appear together; low fuel, critical hull, unaffordable wages and the tracked
objective provide contextual next actions. Expand adds pilot, location, commitment
and achievement details for this visit; it is a read-only view toggle, not a saved
career option. Paging and invalid keys do not repeat station settlement. Completed
settlements retain their result in the deck after the existing durable checkpoint.

Pilot records provide direct Overview, Contracts and History views with Back and
pagination on every page. Contracts retain complete descriptions, public target
coordinates, inclusive deadlines and reward context; the mission board remains
the place for contract actions. History exposes every already-retained highlight
and log entry newest first, without extending storage retention or silently hiding
earlier entries behind a display limit. Read-only pages are cached per view for
the visit so large legacy records are not reformatted on every key. Retirement
uses the Finale screen, final chosen-action confirmation, new-career
bonus and durable checkpoint. Cancelling retains the record with a visible result.

Pilot rank is lasting recognition within the current career. Each completed-action
checkpoint records any crossed balance threshold in the existing highest-rank
field, with a promotion highlight and log entry, before another menu action can
spend that balance. Displays and retirement eligibility use the greater of this
retained rank and the current balance rank. Purchases, fines and salvage cannot
demote the pilot. Rank terms show the next balance threshold and distinguish it
from current funds; a legacy promotion is retained even when credits are lower.
A lifetime leaderboard high-water mark must never promote a new career. Retirement
resets rank as before; subsequent starting-credit bonuses are ordinary current
funds. Old careers without a recorded promotion can establish only what their
current balance proves. Read-only rank views do not write or fabricate history.
Promotion notices do not introduce a separate acknowledgement dialog.

The pilot record exposes three independent accomplishment paths as well as the
balance-based rank. Trader stages use recorded known-cost market-sale margin at
5,000/20,000/50,000 credits; delivery pay, unknown-cost receipts and non-trading
income do not count. This is cargo margin, not total career profit. Explorer
stages require 12/30/all 48 charted systems. Combat stages require 5/20/50 recorded
victories. Progress is factual and may fall where its underlying measure falls;
current-career rank remains permanent. These paths unlock different career
conclusions without requiring the 150,000-credit top rank. That threshold is set
so the last rank does not become an empty stretch: a greedy trading career
finishes every ship purchase and the trader finale by roughly day 45 and reaches
Void Baron near day 84, and the remaining climb to Legend must not be scores of
identical jumps with nothing left to buy. A wealth-scaled sink or goal for the
late game remains open work, and human playtesting decides whether one is
needed. Earned ranks are retained, so lowering the bar only ever promotes.

The always-available record Finale screen shows all four conclusions and their
requirements before choosing: Frontier Legend at retained top rank, Trade Guild
Founder at 50,000 recorded market margin, Atlas Keeper with a complete atlas, or
Frontier Warden after 50 victories. Selection is a read-only draft. Only the
chosen Retire action followed by final confirmation ends the career. It records
a distinct closing account and begins a fresh galaxy, retaining the existing
500-credit-per-retirement bonus. The specialist conclusions also start the next
Shuttle with one ordinary cargo/scanner/weapon tier respectively; the Legend
conclusion keeps the ordinary starting ship. No other gameplay progress carries
over. Thus the chosen conclusion determines a concrete starting advantage.

Retirement retains a compact dossier in the same atomic career checkpoint as the
new run: sequence number, original seed/dates, conclusion, rank, ship, days,
credits, chart count, victories, missions, known market margin and retained
highlights. A confirmed retirement ends on a held Career Complete screen (issue
#644), drawn only after that checkpoint is on disk: the ending's name and
closing text, the portrait of the ship that flew the career, the career in
numbers and its last highlights as the archived dossier records them, and what
the next pilot starts with. Any key but a paging key leaves it, Enter, Space and
Escape included. The record's Dossiers view includes every retained dossier. Old
retirement counts do not fabricate missing dossiers. Storage permits 128 dossiers
and refuses further retirement visibly at capacity; it never evicts an older
record. Existing careers remain playable at the cap.

A career's dates (its start, and a dossier's end) are the node's (#27). They are
recorded on the calendar of the `timezone` NetBBS names in its door info, so a
career begun just after the node's midnight is dated that day whatever zone the
host runs in. They are shown in the date part of the node's `datetime_format`
(NetBBS 7.41.0), the longest run of date directives no time directive
interrupts, as Lunar Lander reads it. The stored form stays ISO `YYYY-MM-DD`:
it sorts, and every older save holds it. Standalone, or on a node that names
neither, both stay the host's own; an unknown zone keeps the host's calendar
rather than guessing one.

The Retire action preflights
the normalized replacement against the existing save-size/schema envelope before
final confirmation; insufficient space retains the current career with an explicit
unavailability result. Accepted legacy highlights are preserved, not clipped to
the live append helper's retention limit. Version checks precede v1 field validation,
with unsupported/new fields preserved for the appropriate build.
The lifetime score remains separate from current-run rank and achievements.

Station Viewport and yard ship portraits expose distinct native terminal artwork
for each of the four hull classes, five station economies and four discovered
landmarks. Damage changes the hull's visual shading while explicit hull/fuel/cargo
figures remain authoritative. Portraits use full and compact authored compositions,
retaining an entire silhouette on one page at supported terminal dimensions; text
and navigation paginate normally. Existing full/basic/mono/plain modes apply.
The plain mode uses ASCII art without color. A portrait is a still composition --
it may be revealed under the motion rules in the presentation contract, but it is
never redrawn -- and viewing one makes no random draw, market observation or
career write. Station captions use actual
places, sectors and specialist contacts. A landmark portrait is available only at
its station or after investigation, not merely through an accepted bearing.
Ship commissioning previews and landmark inspection use these same portraits;
backing out of either view leaves gameplay unchanged.

In every preset with color (`auto`, `fast`, `basic`) the Viewport itself is a
picture rather than a portrait, at the request of the first external SysOp: the
in-flight scenes' half-block pixels, filling the terminal above a caption that
carries every fact the portrait's text did. The ship is the pilot's hull, lit
along its plating, its drive burning, the world it is docked at behind it;
damage is scorch marks, then sparks, then smoke and a cockpit alarm. The station
is the docking scene's, close and still, with traffic on its approach. Each of
the four landmarks is drawn as itself, and with none recorded the scanner sweeps
empty space. A picture opens its blast shutters and then idles -- a ring turns,
a beacon blinks -- until a key, which is the command the action bar asked for,
not a skip. The idle stops after about twenty seconds so an idle caller is not
sent a picture forever; `fast`, `DOOR_SCENES=0` and a session with no live
terminal get the still frame. `mono` and `plain` keep the portraits, and so does
a terminal too small to hold a picture over its caption (a landmark's story at
40x12). Opening and the whole idle send under 100 KB at 80x24 in truecolor.

Hall of Fame offers five separate local achievement views: lifetime wealth,
known-cost market margin, exploration, combat victories and completed careers.
Wealth and completion counts rank pilots; trading, exploration and combat rank
individual current or archived careers. Each view shows at most 20 entries with
stable numeric pilot/career tie-breaking. Full callsigns, values, career number,
seed and current/completed state remain available on paginated narrow screens.
There is no combined score. Market margin has the same exclusions as the trader
career path; combat counts the existing generic victory counter, not raiders only.
Valid legacy/per-pilot lifetime retirement maxima are imported into the career
save before projection, preserving current career numbering and future retirement
bonuses without inventing old dossiers or changing current funds. Legacy wealth
and retirement counts remain valid, but absent career metrics are
labelled unavailable rather than fabricated. The five views share one read-only
snapshot per visit. Switching categories, paging and Back never write scores.

Each pilot's optional score projection contains bounded versioned summaries of
all retained retirement dossiers plus the current run. A checkpoint regenerates
these summaries from the authoritative career save, including after an optional
score-write failure across retirement. No top-20 filter discards stored history.
Legacy retirement gaps remain gaps, and the existing 128-dossier capacity applies;
no separate archive files or gameplay counters are added. Future score-summary
versions are left untouched by older code. Dossiers retain the fuller personal
history; shared score summaries omit their highlights.

Shared-seed competition is deliberately deferred. Existing careers have different
New Game+ advantages and rule histories, so matching seeds alone would imply an
unsupported fairness guarantee. These are local accomplishments, not certified
competitive runs. A future challenge would need its own versioned rules and equal
starting conditions without changing the single-player career core.

The spot-market catalog uses height-aware commodity entries with credits in the
heading, numeric cargo usage, unit buy/sell prices, stock, station buying demand
and held quantities. Commodity letters retain their meanings across pages. Illegal
cargo and regional price-event labels are shown together, and prohibited purchases
at ordinary stations are labelled unavailable in both catalog and details. A manual
unadvertised buy key still rejects without changing state. Completed/rejected trades
return a retained result to the catalog; cancelled quantities preserve its prior
result. Existing checkpoint-before-acknowledgement and trade rules remain unchanged.

(The futures exchange was removed in the review; see "The futures exchange is closed". This paragraph is how it worked.)
Futures catalogs use complete-choice pagination with up to four selections per
page, read-through continuation for oversized labels, and nonselectable fee/limit
notices. Returning from inspection preserves the list page; a completed action
returns to its retained result. Signing drafts and existing-order details paginate
with credits and Back available, preserving quantities/terms through paging and
rejected input. Draft edits write nothing; signing and cancellation retain their
existing final confirmations, fees, pickup behavior and legacy-order terms. Their
durable results remain visible in the futures catalog and on return to the market.

Faction contacts remain accessible at every station through [N] Contacts (and
directly by [P] Concord and [W] Blackwake), before and after membership. These are read-only, paginated screens
until a deliberate Join action and final confirmation. Each shows current standing,
joining requirements, the once-only 2,000-credit grant and exact perk conditions.
Joining validates eligibility before mutation and checkpoints before acknowledgement.

Dual membership is explicitly permitted, including existing careers: Concord and
Blackwake retain independent membership and standing. Neither membership is erased
by hostile conduct, but a faction suspends its own perk at standing -50 or below;
it resumes automatically above -50, without another joining payment. Concord's
active commission adds 25% to bounty/escort payouts, evaluated when they pay.
Blackwake's active membership halves the chance of a new customs inspection.
Already resolved encounter decisions remain cached on reconnect. Membership does
not excuse notoriety, clear fines or override the other faction's standing.

These conditions apply to existing memberships as well as new ones. The pilot
record and contacts show active versus suspended perks, and bounty/escort details
explain that their quoted bonus follows standing at payout. Historical highlights
are retained as records of what was said when earned. Retirement clears membership
as before. Authored faction assignments build on these contacts in a later slice.

Each faction contact offers one optional authored case per career through [S]
Story. Cases require no membership, entry fee, ordinary contract slot or deadline.
After acceptance the pilot visits an existing workshop for evidence, chooses an
irreversible course of action, then visits the stated destination to complete it.
All choices show destination, material requirements, gross payout and current
capped standing effects before commitment. Cargo handovers receive a final
confirmation and use ordinary delivery FIFO accounting.

Concord's Missing Dispatch begins at Rivet House. Filing for prosecution returns
the evidence to Freeport for 1,800 credits, Concord +18 and Blackwake -12. Patient
relief instead delivers two Medicine to Far Lantern for 1,500 credits, Concord +12
and Blackwake +6. Blackwake's Broken Toll begins at Tuning Fork. Armed enforcement
delivers one Weapons to an existing Haven for 2,100 credits, Blackwake +18 and
Concord -12. A public beacon instead delivers three Electronics to Far Lantern
for 1,500 credits, Blackwake +12 and Concord +6. Standing remains within -100..100.
These fixed case rewards do not receive commission bonuses. Each ending records
one completed mission, a named career highlight and a distinct closing response.

A separate faction-stories-v1 namespace selects the Haven without changing galaxy
or encounter randomness; if no Haven exists, armed enforcement is unavailable and
the beacon alternative remains available. Only an accepted case's current bearing
permits travel to an otherwise uncharted case destination. It reveals no market
quotes. Two optional versioned case records retain accepted/evidence/committed/
complete stages and the chosen ending; incompatible or invalid state is preserved
for recovery. Acceptance, evidence, choice and completion checkpoint before their
results. Browsing, refusal and Back write nothing; retirement clears both cases.

Crew are recurring named specialists, with a concise personality and persistent
service record per role. The `crew-v1` identity namespace chooses from fixed
role-specific candidates without galaxy or encounter RNG. Browsing previews a
candidate without creating a record; hiring records that identity. Existing hired
crew without records retain their base bonuses and begin recorded service at the
next paid jump. Earlier service is unknown, never guessed. Wages and hire prices
remain unchanged.

Five, fifteen and thirty paid jumps promote a specialist from Recruit through
Seasoned, Veteran and Ace. Recorded service caps at thirty. A gunner adds one
extra damage per promotion above the base three; an engineer saves 25%, 30%, 35%
or 40% of base jump fuel (savings rounded up, minimum one fuel burned); a navigator
adds one to four survey hops. Unhired crew provide no bonus. Promotions commit
with the departure that pays wages and are acknowledged afterward; engine fuel
is already spent for that departure, so its improved efficiency starts on the
following jump. Route budgets use current efficiency and can conservatively
overestimate later fuel when a promotion occurs en route.

Dismissal or unpaid resignation preserves the named record and service; rehiring
costs the ordinary hire fee and restores the same specialist. Hiring, dismissal
and salary progression validate or resolve synchronously, with UI/travel owners
checkpointing before acknowledgement. Only three optional versioned records are
stored on the ship, with bounded candidate identity and service count. Malformed
or unsupported records enter preserving recovery. Existing destruction/stranding recovery keeps hired crew and their records. A
fresh or retired career has no crew records. Existing interrupted travel never repays wages or grants service
again; cached combat with absent records retains its prior crew bonus.

Each Seasoned-or-better specialist offers one optional personal assignment per
career, reached from the crew roster's numbered task entries. Acceptance is free,
uses no ordinary contract slot and has no deadline. Completing it requires that
specialist to be hired and the pilot to visit the named existing workshop. The
gunner brings one new combat recording to Rivet House for 600 credits; the
engineer delivers three Machinery to Tuning Fork for 900 credits; the navigator
brings up to three newly charted systems to Far Lantern for 700 credits. If fewer
than three systems remain, all remaining systems suffice; a complete atlas can
be delivered directly. Combat and chart progress use acceptance-time baselines,
so earlier accomplishments are not counted as new work. Progress can be gathered
while a specialist is off the roster, but handover requires rehiring them.

Every assignment awards one completed mission and a personal career highlight,
once. It grants no extra faction standing, crew service or module tier. Material
handover uses ordinary delivery FIFO accounting and warns about shared contract
cargo before its final confirmation. Task state survives dismissal and salvage
recovery, and clears on retirement. Optional versioned task records are bounded
and validated with the crew record; no new galaxy/event randomness is consumed.
The detail page shows the complete objective, progress, reward, crew obligation
and public route before any action. Browsing and Back write nothing. Acceptance
and completion checkpoint before their retained result appears.

Three specialist workshops give existing stations distinct outfitting roles:
Iona Rusk's Rivet House expands cargo bays, Oren Vale's Tuning Fork tunes engines,
and Dr. Sel Parn's Far Lantern builds scanners. A separate `workshops-v1` seed
namespace assigns distinct non-Freeport stations, preferring their matching
economies and a few hops from home. This does not change galaxy generation,
ordinary station services or encounter RNG. Their public directory gives route
bearings without charting those stations or creating market observations.

Workshops install the next ordinary module tier for 65% of its normal credit
price (rounded up) plus materials: two Refined Metals per resulting cargo tier,
two Machinery per resulting engine tier, or one Electronics per resulting
scanner tier. Materials and travel can outweigh the cash saving, so the quote
shows the ordinary price, required and held materials, and reminds pilots to
compare total costs. Inputs may include cargo promised to delivery contracts.
The pilot must visit the workshop; maximum tiers and upgrade effects remain the
ordinary module rules. No extra fuel, repairs, reputation or mission completion
is granted. Installation is a deliberate, confirmed action, bounded by module
caps; cancellation, directory browsing and route previews write nothing.

Validation precedes credit/material consumption. Existing FIFO cargo accounting
records workshop materials separately from losses, and records workshop credit
spend separately from trading profit. Legacy ledgers default these additive
counters to zero. The module tier, costs and named workshop career highlight
checkpoint together before success is shown. Career retirement clears these
ordinary module and ledger values. The work order itself adds no day or RNG draw;
travelling to a workshop follows the usual risks, fuel and wage rules.

Voidrunner's optional Archive assignment connects Freeport with the existing
seeded landmark. Mara Venn offers the assignment through Archive Contacts. It has
no deadline, deposit or ordinary contract-slot cost. Accepting reveals a navigable
bearing without charting the destination; recovering the record requires visiting
the site, not merely scanning it. Each of the four existing landmarks has its own
record and interpretation. Previously investigated sites can supply a transcript
without paying their salvage twice.

On returning to Freeport, the pilot chooses public preservation (500 credits,
Concord +5) or a private sale (1,500 credits, Blackwake +5, Concord -2). Standing
is capped within -100 to 100; previews use current standing and results report
the effective change. Each ending awards one completed assignment and a career highlight, once. The contact's closing
response reflects that choice. Optional versioned flags record acceptance, recovery
and mutually exclusive endings; recovery requires an investigated landmark. Every
action validates before mutation and checkpoints before acknowledgement. Browsing,
routing and Back do not accept or finish the assignment. Ordinary travel rules
remain in force and the story consumes no encounter or galaxy-generation RNG.

Landmark inspection itself is screen-first: show its story and unclaimed reward,
then let the pilot Investigate or Back. Existing salvage amounts and seeded sites
remain unchanged; a direct repeated or remote claim is rejected.

Long-range scanning is a deliberate area survey. With a scanner installed, the
chart's Scan action opens read-only terms showing two fuel required, remaining
fuel, range and the number of uncharted contacts. Survey charts every new system
within 2 + scanner tier + navigator bonus connection hops, in stable distance/ID
order. It advances no day and consumes no encounter RNG; no contacts or insufficient
fuel means no charge. Valid survey contracts complete through ordinary discovery
rules in the same checkpoint as fuel spending and chart updates, but a contract a
scan completes pays half its reward (`REMOTE_SURVEY_PAYOUT_PERCENT`); arriving
pays it in full. At full pay a scanner made surveys close to free income -- two
fuel, no jump, no day -- and the contract asks for the trip (issue #648). The
contract details and the scan terms both state the half-pay figure.

The report retains each discovered system's name, station, economy and danger,
plus mission outcomes, using height-aware pages. It creates no remote price
observation. Back before surveying writes nothing and preserves the chart's prior
result. No galaxy generation or existing discovered state changes on load.

Derelict and distress decisions page complete terms with credits, fuel and actions
available on every page. Browsing and invalid input have no effects. Derelict
boarding discloses its 70% salvage / 30% ambush split, credit range and opponent
tier range; new salvage and ambush generation use the destination sector danger.
Cached opponents retain their stats. Distress calls disclose the existing capped
2-4 fuel cost, 60-180 credit reward and up to +3 Concord standing (capped at
100), including an empty-tank warning. Ignoring either encounter continues the journey without a penalty.

New bounty interceptions offer identification in the combat screen before engaging.
Verify costs one fuel and reveals whether the posted identity matches; Withdraw
continues the journey while keeping the contract. A verified mismatch can be closed
without combat, bounty payout, mission credit or notoriety. Firing unverified or
knowingly at a mismatch retains the full bounty but carries the stated notoriety
and Concord-standing consequence. Once engagement begins, identification and free
withdrawal are unavailable. No automatic, undisclosed post-kill identity punishment
is applied to a target already selected under the older rules.

Warrant truth is deterministic per career/contract, using a separate versioned RNG
namespace, and is cached with checked/engaged flags. It never rerolls on inspection,
withdrawal or reconnect, and it consumes no encounter RNG. The historical bounty
completion RNG slot is still consumed after a win for sequence compatibility.
Verification fuel, flags and retained result checkpoint before acknowledgement;
closing a mismatch checkpoints its terminal result before the parent removes the
contract. Validate warrant versions and reported-outcome consistency on load.

New two-raider encounters use a versioned coordinated formation. Before the first
combat decision, Target switches which raider to engage first without spending a
turn. Both opponents and the covering-fire contribution are disclosed. While both
remain, the other raider adds 2 + twice its tier to a surviving target's return
fire, after shields and before Guard reduction. Killing the target prevents that
exchange's return fire and ends covering fire for the remaining duel. Guard
therefore protects against the pair, while target selection can remove a fragile
or dangerous partner first. No healing occurs between foes; successful evasion or
bribery breaks contact with the whole squadron, as before.

Formation metadata is attached when a new pair is generated, and every saved
squadron carries it. Target selection checkpoints
order and combat state before acknowledgement and closes after any valid combat
decision. Formation creation and target changes consume no encounter RNG.

New Voidrunner fights use a versioned tactical ruleset with three deterministic
opponent patterns: Raider (attack, volley, recover), Bulwark (cover, volley,
recover), and Skirmisher (harry, attack, volley). The current intent and incoming
damage range are visible. Fire deals full damage and recharges Guard; Guard fires
a reduced shot and cuts incoming damage to a quarter, then requires Fire before
reuse. Cover/harry reduce outgoing damage, recovery exposes the enemy, and harry
reduces escape chance. Failed evasion/bribery receives and advances the same intent.
New damage curves smooth starter tier-2 fights and make high-tier fire consequential
for heavy hulls; enemy HP is not inflated to lengthen fights. Ruleset version 2
(issue #406) changes the per-tier threat bonus from 0/3/6/20/55 to 0/3/6/8/34:
version 1 dropped a bracing starter Shuttle from a 99% win at tier 2 to none at
tier 3 between adjacent danger ratings; under version 2 that Shuttle wins about
half its tier-3 fights with Guard (and almost none without), a Cutter guards
through tier 4 about half the time, and a maxed Carrier still loses about 40%
of its hull to a tier-4 squadron, so heavy hulls keep paying for fights.

Ruleset version 3 (issue #647) keeps version 2's damage and adds a way out of a
fight the ship cannot win. A raider *outclasses* a ship when two unguarded
volleys would break its full hull; for a Shuttle on its factory hull that is tier
4 and nothing below it, and hull reinforcement is a real answer to it. An
outclassing raider is after the cargo, not the wreck: Dump gives up half the hold,
chosen at random, and breaks contact three times in four, and Evade has a floor
of 30%. Harry still takes ten points off either. The combat panel marks the
contact OUTCLASSED and prices the Dump it will actually make, and the chart's
departure prompt says "Raiders there can outclass this hull" when the
destination's worst raider (its danger plus one) would. Found in play: the first
profitable market of a career sat in a danger-4 system one jump from the First
Flight destination, and under version 2 a starter Shuttle there had Evade at
5-14% and Dump at 24-34% against an attack worth two thirds of its hull and a
volley worth all of it, so the only available lesson was never to go. The rules
are for raiders: a Concord patrol is not after the cargo, takes no Dump and has
Surrender as its way out, so its odds are unchanged and its panel is not marked. In trials a Shuttle with a full hold that
dumps and runs now survives a tier-4 contact 94 times in 100, giving up thirteen
units on average, against 48 under version 2; with an empty hold it is still a
coin toss, which is what the departure warning is for. Rejected: lowering tier-4
damage (it is what keeps a Carrier honest), and moving dangerous systems away
from the opening neighbourhood, which needs a new galaxy version and would make
the risk rarer without making it any more survivable.

A fight keeps the ruleset it started with; every listed version loads, others
are unsupported. Automated trials establish the curve; human playtesting still decides its feel. Existing rewards,
ship upgrades, faction consequences and squadron sequencing remain in force. Newly
generated raiders use destination danger for both squadron chance and tier; stored
opponents retain their stats, and tier/name RNG draw ordering stays unchanged.

The tactical pattern step and Guard readiness checkpoint with opponent HP and the
last exchange. Pattern selection consumes no extra RNG. Every fight uses the tactical
rules and every saved fight carries its tactical state. Reject malformed or
unknown tactical versions through preserving recovery. Automated probes establish bounded fight lengths and
mechanical tradeoffs; human playtesting remains required for engagement/balance.

Voidrunner customs inspections show complete surrender/bribe terms in height-aware
pages: detected contraband, current credits, the conditional bribe payment and
60% acceptance chance, confiscation/fine on refusal, and standing/notoriety effects.
A fine is capped at credits on hand and creates no debt. Unaffordable bribery is
unavailable; typing its key is harmless and retains the inspection without RNG,
cargo, credit or reputation changes. Valid decisions keep the existing outcomes
and checkpoint their effects and completion before acknowledging them. Browsing
and invalid input preserve the pending inspection across disconnect/restart.

Voidrunner combat uses height-aware pages with numeric opponent/hull, fuel and
cargo telemetry and current credits in the heading. The last checkpointed exchange
remains available while paging or toggling tactical details. Browsing consumes no
combat turn or encounter randomness. Escape odds, conditional bribe payment and
refusal retaliation, random one-unit cargo sacrifice and patrol surrender terms
are visible before choosing an action. Existing action hotkeys work across pages;
browsing preserves encounter RNG and resumable state. The combat action bar
labels every verb like the other detail screens (`[F] Fire [G] Guard [E] Evade
[D] Dump [P] Pay bribe ... [I] Info`) instead of a bare letter list, and Dump appears
only with cargo aboard; with an empty hold `D` is not a displayed action and
does nothing (issue #414). Every verb is named at every supported size: the
compact letter list this kept below 40 columns went with those terminals
(issue #495).

Every path that ends an active contract without payment records it (issue #403):
failed escort or bounty fights and abandonment count as failed, deadline expiry
as expired, each once and in the same checkpoint that removes the contract, with
a log line naming the forfeited reward; contracts still active at retirement
count as abandoned in the dossier and are named in the new career's log, the
finale screen says how many, and the retiring save is not mutated so a
cancelled retirement leaves nothing behind. Closing a verified-mismatch warrant is neither. The pilot record shows completed, failed and expired; dossiers written
from this version carry both counts (older dossiers carry neither and still
load). During an escort fight the Evade, Dump and Bribe lines say the contract
fails.

Destruction charges a salvage fee of 200 credits plus four per point of maximum
hull, capped at credits on hand so it never creates debt; it loses all cargo and
tows the ship to Freeport (issue #402). A fee paid in full restores full hull; a
pilot who cannot pay it all gets a quarter of maximum hull plus the paid fraction
of the rest, which stays below full hull until the whole fee is paid, so an
empty account buys a flyable ship rather than a repair. That floor never rises
above the hull the ship carried into the fight: the tug patches, it never
upgrades, so a wreck cannot hand a broke pilot hull the yard would have charged
for. The fee is always dearer than repairing before the fight, so losing is
never the cheapest repair at any balance.
A Concord patrol collects the outstanding notoriety fine on top of the salvage
fee and closes the file only when both are paid; an unpaid fine leaves the
wanted status standing, and a raider kill never touches notoriety. Surrender
therefore remains the cheaper way out of a wanted status at every notoriety
level, because it costs the fine alone and keeps the cargo. The combat page
names the fee beside its low-hull warning, the Info view states both rules and
the fine a patrol will collect, and the deck's critical-hull line names the fee.

The title splash and the registration box follow the portraits' rule (issue
#404): the large composition with the block logo appears only when it fits the
negotiated width; otherwise a complete compact composition (wordmark, wrapped
subtitle, stacked node/pilot/galaxy fields) is shown, and every box row has one
display width, including for callsigns with wide characters. The registration
greeting is drawn in one color for the whole of its text, with the callsign the
only part picked out: a sentence that wraps must not change color between its
rows, and body text inside a box is never left in the terminal's default
foreground, which on a caller's client can be the color the box border itself
is drawn in.

Every paged screen draws inside the tactical HUD's box (issue #486). Making the
screens responsive to a negotiated terminal had spent the frame, the cockpit's
status band and its gauges, which no issue had asked for; the box is back in the
one place all twenty-four paged screens draw through. Its cost is part of the
page-capacity measurement -- one row for the bottom border, and four columns for
the sides, the indent and a right-hand gutter -- so a framed page still fits the
height it was negotiated for, and a keyed entry is wrapped narrower again to
leave room for its `[K] ` prefix. The title is drawn into the top border with the
page counter. A title is never cut: where the border cannot hold the header, the
page draws a plain border and puts the whole header in its first row instead,
and that row is charged to the capacity like any other. A screen whose title
will not fit a 40-column border names itself more briefly rather than spend a
body row on a header -- the Hall of Fame's `Completed careers` becomes `Fame:
Completed careers` -- measured against the widest counter it can reach, so the
title cannot change under the caller. The deck's hull/fuel/hold gauges and the
fight screen's opponent and hull gauges are back with the frame, and give way to
plain numbers -- never the other way round -- on a row too narrow for both.


**Achievements (accolades in the code).** Sixty-six goals in twelve groups:
ladders (10/100/1,000 jumps; first, 10, 50 and 100 victories and contracts;
market margin; peak credits; charted systems; contraband milestones), one per
rank above the first and per career ending, faction commissions and stories,
ship milestones, encounter deeds, combat feats, and a hidden Misfortune group
of wry ones. They are distinct from the Hall of Fame's achievement views,
which rank careers against each other; these are goals a pilot completes.
They belong to the account, not the career: kept through retirement with
their own counters, and measured across every career at once -- running
totals add each retired dossier to the current career, bests take the best of
any, and "in one career" goals take the best single career. An achievement
unlocks in `World.commit`, written by the save that earned it and announced
only once that save succeeded, so it can never be shown and then lost. A career
that already did a thing unlocks it at its first commit on a build that knows
it; what only a new counter can know counts from that build on. The deck names
up to three unlocks and plays one medal scene, struck in bronze, silver or gold
for the best of them; more than three, as a returning veteran catches up, are a
single count. A rank's achievement is the promotion's own moment and does not
play a second scene. Pilot Record `[A] Achievements` lists them all by group:
earned ones with the career that earned them and how many of this board's
pilots hold them, the rest with their progress. Progress is drawn as a gradient:
the goal in its medal's color (bronze, silver or gold) and the count so far a
step closer to that color from plasma for every tenth of the way. Hidden ones
are only a count until earned. The full action bar needs 96 columns, so a narrower terminal gets
`[<] [>]` for paging and `[A] Awards`, which keeps the bar on one row at 80. Rarity reads the score records the Hall of Fame already keeps;
a record written before achievements existed is left out of it rather than
counted as a pilot who earned nothing.


**Whole careers, flown (review).** Each rule the review added was
measured or bounded on its own, and none of that says what they do together:
what a trait is worth depends on the hold that carries it, which depends on
what the contracts paid, which depends on the rank. `tools/career_sim.py` flies
whole careers through the door's own journeys -- `screen_travel` with its
encounters, fights, customs and completions, and the market, board, yard and
stake functions -- with a pilot that presses the keys. There are four: a trader,
a smuggler, a contractor and an explorer. They are plain on purpose. They see
one jump ahead and a neighbour's prices whether or not they have docked there,
keep a bare Shuttle out of the most dangerous harbors, and turn to the board
when they are broke. `--set NAME=VALUE` changes a constant first, which is how
one rule is switched off, and `--door` flies an older build with the same
pilots. A career's luck follows its seed, so a run repeats.

Two hundred careers a pilot, a hundred days each, median net worth on day 100
(credits, cargo at cost, and what went into upgrades, hulls and stakes):

| | trader | smuggler | contractor | explorer |
| --- | ---: | ---: | ---: | ---: |
| v1.7.2, before the review | 313,000 | 307,000 | 159,000 | 289,000 |
| after the review's first round | 347,000 | 375,000 | 180,000 | 331,000 |
| without system traits | 340,000 | 370,000 | 157,000 | 316,000 |
| without the contraband premium | 347,000 | 342,000 | 180,000 | 331,000 |
| without the rank perks | 347,000 | 375,000 | 215,000 | 330,000 |
| without stakes | 344,000 | 369,000 | 205,000 | 331,000 |
| without the dispatch | 333,000 | 364,000 | 161,000 | 316,000 |

What it says. The review's rules together make a career a tenth to a fifth
richer by day 100, and no one of them is worth more than about an eighth, so
nothing has run away. Ships lost fall from about one a career to one in two,
and careers still in a Shuttle on day 100 from one in ten to one in thirty:
those are pilots who lost a ship with everything in the hold and came home to
no credits and a quarter of a hull, which is a hard place and was a harder one.
Smuggling is the best living by about a twelfth, where it was level with honest
trade. A stake neither makes nor loses a trader money inside a hundred days: it
is a place to put credits, as intended. And contracts are the slow road: a
contractor ends with about half a trader's worth in either version, and the
rank's extra slots made this one poorer, because it took the work.

**What a contract pays (review).** The careers flown above put a pilot
who lives off the board at about half the worth of one who trades, in v1.7.2 and
after the review alike, and from the first week on: a hold's margin grows with
the hold, and a contract's sum did not grow at all. A survey paid 200 and 80 a
jump while one Shuttle-load cleared 700. The rank's premium, at a tenth and a
fifth, did not register, and the extra slots made the contractor poorer for
taking the work. So every sum is doubled -- a survey is 400 and 160 a jump, a
bounty 600 and 500 a tier, an escort 500 with 300 a jump and 300 a tier, and
a delivery pays the goods' base value and three tenths more a jump, with 100
on top -- and the premium is half as much again at Merchant Captain and double
at Legend of the Frontier. Flown again, a contractor ends on about three
quarters of a trader's worth where it was half; the first ten days move by an
eighth, so the opening is not sped up; and nothing changes for a pilot who
never opens the board. The board is still the slower road, on purpose: it is
also the one with standing, kills and a record on it. The figures are constants
(`DELIVERY_PAY`, `SURVEY_PAY`, `BOUNTY_PAY`, `ESCORT_PAY`) so the simulator can
move them. An offer already posted keeps the terms it was posted with.

## Terminal floor and presentation review

**Voidrunner requires a terminal of at least 40 columns by 12 rows, and has
exactly one layout above it (Thiesi/NetBBS#495).** A launch on anything smaller
is refused, by name and with the size the terminal reported, before any save is
opened. The door used to carry a second, stripped presentation for terminals
down to 20 columns, and that is what flattened it: art, gauges and rules were
dropped so content would fit a caller nobody dials in from, and the stripped
result was then what an 80-column caller saw as well. A narrow case may never
set the ceiling again -- which is why there is no second layout to leak upward,
and why a screen that will not fit 40 columns is redesigned rather than given a
compact variant.

A wide terminal widens that one layout; it does not get a second one (issue
#39). Up to 129 columns the console is 79 columns wide. From 130 it grows, to
112 columns at most, the widest a line of prose reads well at, and always
leaves the canopy 30 columns of window. Below 130, widening would only squeeze
the picture into a strip, so a 120-column caller keeps the classic console.
Screens use the room through the same components that fit 40 columns:
- **Tables** fit optional columns they would otherwise drop.
- **Data sheets** (`sheet_columns`) put their columns side by side, and stack
  them on a narrow terminal. Nothing is dropped.
- **The contract sheet** adds the route, leg by leg, as a third column when
  there is room. It is the only screen that shows more on a wide console, and
  the same route is one key away on every other.

The data sheets replace pages of sentences with what a pilot can take in at a
glance. A row a CHECKS column judges ends in a mark: ● fine, ▲ a problem, ◆
worth knowing, ? unknown. A row that only informs has no mark. A MONEY column
adds a payout and its costs down to a NET. The contract page, the Archive and
the crew roster are built this way.

Door presentation is reviewed by looking at rendered screens.
`tools/door_gallery.py` drives every screen in a subprocess at 80, 64 and 40
columns in each display preset and writes an HTML page through
`tools/ansi_to_html.py`; a change to a screen comes with that page. The test
suite can only assert that a screen fits -- never that it looks like anything --
which is how an entire visual design was lost with every slice passing review.

## The Voidrunner presentation contract (issue #493)

Voidrunner is the showcase for what a NetBBS door can look like, and after the
#310 overhaul it was a sequence of grey text walls behind hotkeys. The
presentation half of that overhaul is this contract. It is normative for the
door; Retro Trivia is the floor it must clear, not the target.

**Color reaches the body.** Every body row of every paged screen carries
styling. The single mechanism that deleted the game's color was the shared
paginator: `wrapped_group` wrapped each row through an ANSI-stripping helper
before it was printed, so the frame was the only styled thing a page could
have. It now wraps styled text, carrying the active color across a break, and
`draw_page` colors by role anything that still reaches it plain -- a screen
that builds its own rows cannot opt out. This is asserted, at 80 and at 40
columns, on the deck, market, yard, record, board, chart, crew, display,
customs and combat screens.

**Ten roles, not ten colors.** What a token *is* decides its color. `hull`
`#7fa3bf` frames, section headers and station names; `deep` `#2f3844` frame
shadow, gauge tracks and separators; `plasma` `#ff5abe` the brand, the rank and
the cursor; `gold` `#ffc83c` hotkeys and credits and nothing else; `ink`
`#e8f0ff` values -- the thing the caller reads off the row; `slate` `#b39b7d`
labels and units; `text` `#bcc4d0` running prose; and `mint` `#6cf2a0` / `amber`
`#ffb347` / `alarm` `#ff5c6c` for good, caution and danger on gauges and
severity glyphs. A hotkey is always gold and bold; a value is always ink; a
label is always slate; a sentence is text; chrome is never the color of content;
one accent carries the eye per screen. That the hotkey, label, value and frame
colors differ, and that all four appear on a drawn screen, is asserted rather
than eyeballed.

The label role is deliberately the one drawn from outside the cockpit's own hue
(issue #519). It was `#7f8fae` -- a desaturated *blue* on a blue screen -- so a
label read as the same color one shade down rather than as a different kind of
thing: measured on the command deck, `deep`, `hull`, `ink` and that label color
were 78.7% of visible characters in one band. Warm rather than neutral because a
label has to separate, not merely differ, and desaturated so it cannot be
mistaken for `gold` or `amber`, which mean money and hotkeys. War Dialer's own
label role made the same mistake in green and was moved the same way.

Chrome recedes (issue #519, the second half). Moving the label role changed
8-11% of the screen; the remaining mass was the frame. `hull` was `#5fd7ff`, a
saturated cyan, and `deep` was `#1d3b57`, a saturated dark blue; together they
were 49.7% of the command deck's visible characters, 85% and 99% of them
box-drawing. Chrome that bright competes with the values drawn on it. `hull`
is now steel -- the same hue at half the saturation and a step down in
brightness -- and `deep` is a near-neutral dark, so a gauge's filled half is
the only colored thing on its row. Both remain distinct from every content
role; the sixteen-color preset reads them as dark cyan and bright black. The
before/after is judged from `scripts/door_gallery.py`, not from the hex; the
command deck and the market, before above and after below, are kept as
`docs/images/door-chrome-519-voidrunner-deck.png` and
`door-chrome-519-voidrunner-market.png`.

Prose is not a label (v1.2.2 play-test). Everything `style_body_line` could not
place used to fall to `slate`, so a screen made of sentences -- the Pilot Guide,
the viewport, a contract's terms -- was nearly all the label color, and the
labels it exists to mark disappeared into it. Prose is now `text`, a cool light
grey a step below `ink`. A row shaped `Label: value` is read as one: a label of
up to four words, opening the row or a clause, is slate, and the clause it
introduces is ink up to the next full stop or semicolon, because what follows
is usually a hint (`Deadline: none. Jumps advance the day.`). Five words before
a colon is a sentence (`Estimate is not total profit: ...`). Tables and composed
rows were never affected; they choose their own roles.

A preview count inside a label is a *value*, not part of the label: the service
menu writes `Board: 4 offers` with the count in `ink` between two `slate`
fragments, because the count is what a caller opens the menu to read. Without
the colon the label read as a sentence -- subject "Board 4", verb "offers" --
and a caller asked what the numbers meant (issue #518). Counts agree in number
with their noun.

**A value is a value whether or not it is a number** (issue #532). The rule
above is the shape of a recurring mistake, and the count in a menu label was
only its first instance. `style_body_line` assigns color by token *shape* --
digits, credit figures, gauges, severity words, `[K]` -- and anything it does
not recognise falls to the prose role. So a value that happens to be a word had
nothing to match and came out the color of its own label: `HULL ... 60/60
Intact`, `Concord Navy ... +0 Neutral Not joined`, `Crew none`. Two style lists
made it worse by declaring those columns `label` outright. A column that holds
what the caller reads off the row is a value column, whatever its cells look
like; absent severity means *value*, not *label*, and only the bar carrying that
same absence stays chrome.

**A table's headings are structure, not labels.** They take the `heading` tone,
which is `hull` -- the role that already means section headers -- so a table
announces itself as one instead of being the color of the sentence above it and
the footnote below it.

**The action bar wears the roles of the menu it mirrors.** A footer is a row of
`[K] Label` pairs, not a sentence with keys in it, so `out_prompt` styles it the
way `key_label` styles the service menu: gold key, value label. It is done in
`out_prompt` rather than at the thirty call sites that print a prompt, and a
prompt that styles itself is left alone -- the same rule a composed body row
follows. Before this, the action bar was the only row on a Voidrunner screen
carrying no palette role at all, and it is the row a caller has to read to know
what to press.

**A screen of figures is not a screen of sentences.** The Trading Ledger was
fifteen prose rows with `HOLD -`, `TRAVEL -` and `LOCAL MARKET -` as headings
wearing a hyphen; 73% of its characters were the prose role and 0.4% were
values. `section` and `table` exist for exactly this, and every fact it carried
survived the change of shape. Where a table's rows each hold a single figure,
no column may be `optional`: dropping one leaves a row with nothing on it, which
is what a first cut of that table did to `Cargo lost or surrendered` at forty
columns. With nothing droppable the table stacks instead, and a stacked row
still carries its figure.

**A menu is built, not pattern-matched.** The Hall of Fame wrote its view
switcher as the sentence `Views: [1] Wealth, ... [5] Completed careers.`, and
`Completed` matched the good-tone severity pattern, so one view name rendered
green for no reason. A component's decision beats a pattern's guess -- the rule
that settled the preview counts -- so the switcher is a `menu_grid` under a
`section` rule.

**A screen replaces the one before it** (issue #516). A door owns the terminal
for its whole session, so every paged screen clears and repaints rather than
printing underneath its predecessor: a session was one long scroll, and a
caller's terminal history filled with superseded copies of the command deck.
The clear lives in `draw_page`, the single path every paged screen already goes
through, not sprinkled per screen -- a per-screen rule applied to most screens
and not the rest is how the color was lost one slice at a time. It is
unconditional rather than following the host's `redraw_in_place` preference,
which is opt-in because clearing a *menu* costs scrollback a caller may still
want; a door's own screens are not that, and War Dialer has always cleared.
The hand-off into a door does follow the preference: the host clears before
launching for a caller who redraws in place, because the door is a new screen
and its title card otherwise arrived under the remains of the door picker
(issue #648). A caller who scrolls keeps the picker in their scrollback.

What that replaces has to survive it. The launch banner is wiped by the first
deck the caller lands on, and everything it said is on that deck already -- the
station, the day and the credits in the status band, the tracked contract in the
alerts -- except a futures order that has come due, which was the one thing on
it a caller had to act on. That is an alert row now, where the contract says
something a caller must answer belongs.

**Truecolor is the design target**, degrading to 256, to 16 (`basic`), to
monochrome, to plain ASCII, in that order, each deliberate rather than
accidental. Truecolor buys two things outright: the title splash's gradient
rule, which degrades to a single role color rather than being approximated,
and the canopy's sky (below), which is black at 256 colors, because the
256-color cube has no dark tones but greys -- its darkest red is already
95,0,0 -- and a dark gradient turns into bands of black and brick there. Dark
grounds at 256 colors (the console's glass and strip) are taken from the
greyscale ramp for the same reason.

**One glyph vocabulary, every glyph with an ASCII substitute.** `╭─╮ │ ╰─╯
├─┤` frames; `━╾─` gauges (a heavy reading to half a cell on a light track);
`━` the header's lane streak; `◢` a station's running lights; `⟦ ⟧` chips; `◈` credits;
`▲ ◆ ●` severity; `◤` the brand; `●○` crew pips; `→` a delta. A screen asks for
one by role -- `glyph("danger")` -- rather than typing the character, so the
`plain` preset is a designed rendering and a new glyph cannot arrive without
its substitute. No Unicode from the vocabulary may reach a `plain` terminal.

**A component library, local to the door.** Voidrunner ships as a single
self-contained file a SysOp can point straight at, so this is the game's own
vocabulary rather than something shared: `gauge`, `chip`, `badge`,
`table`, `menu_grid`, `alert`, `status_band`, `portrait`, plus `section` for a
named rule across the page frame. Every screen is built from them, which is what
makes the contract enforceable -- a gauge is the same gauge on the deck, in the
yard and in a fight, and a later slice cannot flatten one screen without
flattening all of them.

**Tables are tables.** A column starts on the same display column on every row
(right-aligned columns end on one), asserted by measuring the rendered rows.
When a table will not fit, it drops the columns the screen has named as
droppable, worst first -- so a narrow table can carry fewer facts than a wide
one, and a screen naming a column droppable is saying that figure is available
elsewhere (the market's depth figures are on the commodity's own trade screen).
When dropping all of them is still not enough it *stacks* -- each record's first
column on a row of its own, the rest aligned and indented beneath, and on a
further row where one is not wide enough -- rather than overflowing and wrapping
into rubble. Stacking never drops anything: every column that survived the
dropping step is on the record somewhere, so the narrow caller reads those facts
in two or three rows where the wide one reads them in one. The two steps are
different promises, and a screen chooses between them by what it marks optional:
mark a column optional only when its figure is a keypress away (the market's
depth is on the commodity's trade screen; the chart's sector and economy are on
the star map's Info; the yard's post-refit hold is on the commissioning
preview), and leave it un-optional when it is not -- the Hall of Fame's rank,
job and run counts are on no other view, so that table stacks instead. A stacked record stays one paginator entry and moves between pages
whole. A table's column headings are repeated at the top of every later page
that carries one of its rows, and only there.

**Layout.** Three menu columns at 72 or more usable columns, two at 52 or more,
one below. Numbers right-aligned. One blank row between logical groups. The
action bar outside the frame, where the cursor waits.

**Motion is in, and it replaces the old "no animation delays" rule.** Reveals,
gauge drains, counter ticks and rank climbs are permitted under three
conditions, none of them negotiable: any keypress ends the effect immediately;
no effect may delay a commit or hold up input; and every effect is absent from
the presets that exist because a caller wants less -- `fast`, `mono` and
`plain`. A reveal belongs to *arriving* at a screen, never to redrawing one: a
key that changed nothing redraws the same page and costs the caller nothing. An
effect with no live terminal on the other end -- a scripted session, a screen
drawn before stdin is open -- is skipped rather than slept through, because an
animation nobody is watching is only a delay. `fast` is a display preset beside
`auto`: the same palette with every effect off.

**The launch splash is motion too.** Once per launch, after the career's
preset is applied and before the title card, the door plays a full-screen
splash of about two and a half seconds: a parallax starfield, a ringed planet
drawn two pixels to a cell in half blocks, a ship crossing on a cooling plasma
trail, and the wordmark resolving in over it. It follows every rule above but two.
Left to run to its end, it holds its last frame under a "press any key to
launch" prompt until the caller presses a key, or input ends, or the terminal
is resized, and after two seconds of rest that frame comes alive -- attract
mode (Thiesi/Voidrunner#30): the stars keep drifting, the ship comes round
again every few seconds and a glint crosses the wordmark, for a minute at most
so an idle caller does not cost bandwidth forever. Each tick is a pure function
of its number, drawn by changed cell like every other frame: a title card that vanished the moment it was complete was gone
before anyone had looked at it. And it is the one effect that takes the key
that ends it: whatever follows is a new
screen the caller has not seen yet, so a key pressed to skip a title card must
not act on it. Keys typed before the splash appears are left for the game, and
a launch that has already shown a refusal or a recovery screen skips it. It
draws only the cells that change between frames, never the bottom-right cell,
and composes a complete picture at every size the door accepts (the large face
from 72x20, a 39-column compact one below). At sixteen colors each color is
read by hue family rather than nearest distance, which kept the planet magenta
instead of grey.

**The voyage has scenes too.** The splash's machinery plays at the moments a
voyage turns on: the jump out (the drive spools up, the stars stretch into
streaks, a flash, the tunnel), a contact (raider, squadron, Concord
interdiction, bounty target or convoy ambush, each with its own alert and
caption), a kill, the loss of the ship, a clean escape by Evade or Dump, a
customs sweep, and the approach to a station drawn by its economy in front of
its banded world. A contract finished on arrival is paid in the docking
caption, ahead of the system's name, rather than in a scene of its own that
would lengthen the hop. Quieter moments get scenes of their own: a derelict
salvaged by tractor beam (or waking up as an ambush), a distress call
answered as escape pods cross the gap, a trader's data burst, a landmark
investigated, a stranded pilot towed home, a hull commissioned in drydock under
a welding seam, a retirement that sails for a rising sun under the
finale's name, and the milestones a career is measured by: a promotion's
chevrons (one per rank held, shown once the save that earned it has
succeeded) and the emblem of a faction joined, the Concord's shield or
Blackwake's diamond. The pilot's own hull class flies in every one. Passing a
derelict or a distress call by plays nothing. A scene
is about two seconds and ends on a captioned frame held for under a second,
then play goes on: unlike the splash it never waits for a key. Otherwise the
splash's rules apply, including the stricter two. A scene takes the key that
ends it, because the screen that follows is one the caller has not seen, and
keys typed before it starts are left for the game. Each scene plays after the
commit it shows, so a resumed session never replays a moment that has passed:
a resumed fight does not announce its contact again, and a kept outcome does
not explode twice. A bribe, a surrender and a withdrawal play nothing. They are
a conversation, not a spectacle. Nothing a caller needs is only in a scene.
Every caption repeats what the hop report or the next screen says. Sixteen
colors may read red here, which the splash never does: a raider, an alarm and a
fireball are red. Pixel colors are snapped to a coarse step, and gradients
cool in steps, so a frame sends only what visibly changed. Each scene stays
under 100 KB at 80x24 truecolor.

**The canopy (Thiesi/Voidrunner#30).** The pilot is always in the cockpit and
the void is always outside it. On a live terminal in a full-palette preset
(`auto` or `fast` -- the picture does not move, so `fast` keeps it), every paged
screen is drawn on a full-screen picture of where the ship is: docked, the
system's world banded by its economy and its station with running lights in its
trade's color, as the docking scene drew them; in a fight, the contact under a
red lock; between, the lane; before a career exists, the title's violet world
with the Shuttle every career starts in. The page is the console, printed over
it row for row as it always was on a tinted pane of glass, and its action bar
sits on a strip of its own. Whatever the console leaves uncovered is the
window: a column beside it on a terminal wide enough (the console stays 79
columns; on 120 the window is 40), a band along the bottom of a narrower one.
The light is the system's danger: a calm system's sky is a cool indigo with a
haze and the galaxy's band across it, caution warms it, danger red-shifts it,
and a fight is red alert -- the console's glass and its header's streak go red
with it. The in-flight scenes and the Viewport are lit by the same sky, so a
scene and the page after it are one place.

A terminal both wide and tall gets a stage. The side window was composed for
120 columns by 36 rows: the world in the corner, the station above it, all of
it inside the column beside the console. At 160x48 that column is still under
fifty cells wide while the console's pages leave over a hundred columns by
twenty-six rows of open sky beneath them, so the bigger and better the
terminal, the more of it was empty. From forty rows (`CANOPY_STAGE_HEIGHT`) the
lower screen is the stage: the world is drawn across it at more than twice the
size, running off the right and bottom edges, with its moons out over the open
sky to the left; a fight is flown across it, the pilot's hull on the left and
the contact under its lock on the right, as the band of an 80-column terminal
has always had them; and the column keeps the station, the moored ship and the
name. A long page covers some of it, as a page always may. The pages a pilot
lives on -- the deck, the market, a fight -- do not.

**The purser's slate (review).** The wide layout's panel is up to 112 columns
and the deck's cockpit -- the career row, the gauges, the hull beside them --
used the left sixty: on the screen a pilot looks at most, the right half of the
console was blank. It now holds a slate, four rows beside the four the cockpit
already had, so the deck is no taller:

- `CARGO`: each lot in the hold with what it would bring here against what it
  cost, dearest first. A lot wholly promised to a contract says so instead of
  showing a price, and contraband where it cannot be sold says `no sale`.
- `CHEAP`: what this station sells in the bottom third of the galaxy's range
  for that good, cheapest first, at its asking price.
- `PAYS`: what it buys in the top third, at what it pays.
- `LEAD`: the first of the ledger's ranked runs from here, with its margin.

Every figure is one the pilot can already open a page for -- this market,
their own hold, the ledger -- so the slate tells nobody anything they could not
know; it saves the three pages a trader opens at every dock. `CHEAP` and `PAYS`
use the market's own words and thresholds (`price_standing`), and `LEAD` is
`trade_opportunities`, kept until the day, the station, the credits or the hold
change, since the deck is redrawn after every action and a long career's ledger
is forty markets (about 40 ms to rank). A row shows whole items or none, and
counts the ones it had no room for.

The slate stands where the hull's silhouette stood. Both do not fit beside the
gauges, and a terminal with room for the slate has the ship itself in its
window at many times the size. Beside the slate a full crew reads `all aboard`
rather than its three roles, which the pips and `3/3` already say. Where the
panel is 80 columns -- every terminal under 130 -- there is no room for a slate
worth having (`DECK_SLATE_MIN`), and the deck is the deck it was, silhouette
and all.

Sixteen colors do not get it, and that was tried (review). Read through
the scenes' own sixteen-color rule the sky's haze and the galaxy's band become
solid blue and magenta shapes larger than the world they are behind. With
everything dark dropped to black first -- sky, band, the fade at a world's limb
-- what is left is a starfield, a ship that reads well, a station that breaks
up where its shadowed half was, and a world that is two or three flat slabs:
its bands, which are what make one system's world its own, are gone. And a
half-block pixel needs a background color, of which a sixteen-color terminal
can be relied on for eight. For that a `basic` caller would give up the ten
rows of every page the picture takes, on the links least able to carry it. So
`basic` keeps its black sky and its full page. The pictures of both attempts
are on the `evidence/sixteen-color-backdrop` branch.

It is a picture, not information: everything in it is on the page (the status
band names the station, its economy and its danger), and it is drawn only
where someone can see it -- a scripted session or a transcript is the same
with it or without it, which is also why the suite's in-process screens are
unchanged by it. It is painted first by cursor address, never into the
bottom-right cell, and the page goes over it. One picture serves every page of
a place, because the composition never depends on the console's height: a page
turn with the sky intact (nothing written since but the echoed key) clears
nothing and gives back only the rows the last page covered. A full canopy is
about 15 KB at 80x24 and 30 KB at 120x36 (a plain page is about 2 KB); a page
turn under the same sky measured about 5 KB at either size, the rows it gives
back included. Pixels are quadrant blocks, two across a cell, where
the terminal is sent UTF-8 and NetBBS has not said the caller's font lacks them
(`quadrants: false`, as Lunar Lander reads it); half blocks otherwise, and
always over CP437. A SysOp can switch it off for everyone with `DOOR_CANOPY=0`,
or keep everyone to half blocks with `DOOR_PIXELS=half`.

**The window is budgeted, not left over (review).** At 80x24 the canopy's
picture is a band along the bottom ten rows, and "whatever the console leaves
uncovered" had come to mean four of them on the two screens a pilot looks at
most: the Command Deck was nineteen rows and a fight nineteen or twenty-two, so
the station, the world and the contact under its lock were drawn every time and
seen almost never. Those two screens now fit above the band. The deck is
fourteen rows: the station on one row, then the career row and the gauges as
one block with the hull beside all four of them (no SHIP rule, no blank row
under three gauges for a four-row hull), and the services in three columns of
five rather than two of seven, which every label is kept short enough for
(`Yard: 6 upgrades`, a landmark without its article). The services run row by
row from what a turn is made of -- Market, Chart, Board -- to the ship and its
books, the people, and last the pages nobody opens twice a session. A fight is
thirteen rows on its opening page and sixteen on a turn's, which carries the
last exchange: the contact's pattern is one row with the move it makes next
picked out of its cycle (`Skirmisher  harry > ATTACK > volley  incoming 7-12`),
and the options are a table of three columns -- the key, what it does, what it
costs (`[F] Fire  deal 9-14  take 7-12`; `[D] Dump  56% escape  one unit
overboard; else take 7-12`) -- where there were six sentences, most of them the
same clause about enemy fire. The shot it quotes is computed by the function a
round resolves with. The sentences, and the fuel, hold and day chips, are on
the Info page. Where three columns do not fit a row (forty columns), each
option is one line that wraps: a stacked table gave every option three rows, a
page for every two. The contact is composed low in the band so its lock clears
a turn's page. The same budget is a rule for any screen a pilot sits on: a new
row on the deck or in a fight is paid for with a row of window.

**Scenes have presence at 80x24 (review).** A scene's sprites were drawn
one pixel to an art pixel below a 52-pixel sky, which is every terminal under
about thirty rows: at 80x24 a seven-pixel ship was three and a half rows of a
twenty-row sky, and the quieter scenes -- a salvage, a distress call, a tow, a
data burst -- were two specks in a void. They are drawn two to one from a
36-pixel sky up, so 80x24 gets the size 120x36 had, and a ship is a third of
the sky. Every hull still fits; the Carrier is half the screen wide, as a
Carrier should be. It costs about a twentieth more on the wire, and the
budgets a scene is held to at 80x24 are 96, 70 and 50 KB where they were 90, 66
and 46. Sixty-four columns and the forty-column floor draw as they did.

**One Shuttle at the commission.** The registration card shows the starting
Shuttle beside the line that names it, and the canopy behind it drew the same
Shuttle again in front of the title's world. The sky there is the world alone.

**The star map is a picture there too.** Drawn in the canopy's pixels: charted
space glowing faintly in its trades' colors with the unknown dark between,
lanes as fine lines, the plotted route in the lane's gold-to-plasma, each
charted system a star in its economy's light ringed red at danger 4 or more,
the ship, the objective and the route's end ringed and named, an uncharted
bearing a hollow grey mark, and charted names beside their stars where there is
room. It is the grid's projection under the grid's rules -- an uncharted system
gives away no name (a contract's target excepted), no economy and no danger --
and the grid remains for every terminal the canopy is not drawn on.

The chart also draws the way on (review). It showed charted systems and
the lanes between two of them, so a career's first chart was two or three
stars with nothing to say there was anywhere to go, and a destination one jump
away in the next sector was simply off the picture. A lane that leaves the
window now runs to its edge; a charted system's lane to an uncharted bearing is
dashed, out to the bearing's hollow mark, which is drawn for every bearing a
charted system links to and not only for a route's. A bearing gives away what
the chart's list already does -- that there is a way on, and which way -- and
never a name, an economy or a danger. Ordinary names keep off a bearing's
mark; the ship, the objective and the route's end are named regardless. The
lanes are a shade brighter.

And it opens on known space (review). The map framed a fixed sixth of
the galaxy, the sector the ship was in, so a career's first chart was three
stars in a corner of an empty picture, and the text grid every other terminal
gets was the same three marks in the same corner. It opens instead on a frame
around what the pilot knows of: every charted system, the ship, the objective,
the route, and the bearings charted systems lead to, with two units of room.
The frame is never less than 24 units across and 12 down, so three systems are
a chart and not a diagram, and its edges sit on steps of five, so it holds
still from jump to jump and moves only when the pilot has pushed past it. Once
the galaxy is charted it is the galaxy. `[O]` goes out to the whole galaxy and
from there back; `[N/P]` step through the sectors as before, starting with the
ship's own. The text grid marks a bearing too, a `?` at the end of its lane:
it had shown only charted systems, which is why known space would have been as
empty there as the sector was.

**A system's world is its own.** Forty-eight systems shared five pictures, one
per economy, so arriving somewhere new looked like arriving somewhere already
seen. `world_look` makes a world from its economy and the system's name alone
-- no save field and no draw from the career's RNG, so a system is the same
world on every visit: the economy still decides the palette's family (a farm
world is green and blue, a foundry world rust), and the hue within it, the
banding, ice caps, a ring and up to two moons are the system's. The canopy, the
docking scene and the Viewport's station view all draw it. A horizon shows a
sliver of the disc, so its belts are drawn tighter there and a ring is left
out; a ringed world rides higher and smaller in the scenes so the ring crosses
its face. On a wide terminal the world fills the window's corner and may run
under the console's column below the rows a deck or a market covers.

**The pilot's hull is in the picture.** Docked, the pilot's own hull class is
moored off the station, so a refit shows in the window on every page from then
on, not only in the refit scene. **A raider's hull is how it fights:** the
Raider's swept wings, the Bulwark's armored block, the Skirmisher's dart, drawn
from the contact's name by the same rule that picks its pattern, in the fight's
picture and in the contact, kill, loss and escape scenes.

**The console's instruments.** Gauges are instrument lines read to half a
cell; full blocks on consecutive rows had fused the deck's hull and fuel into
one slab. The ship on the deck, the record, a refit preview and a career's
ending is the scenes' own pixel hull in half blocks, its damage scorched
plating (as many marks as the ASCII art's `x`s, which mono and plain keep). A
page's header carries the lane streak, which shoots out of the title on
arrival in `auto`. Combat's fuel, hold and day are one row of chips on its Info page, and its
identification paragraph follows the options it qualifies, so every option is
on the first page at 80x24 (#28). A market quote is a mark on the scale from the
galaxy's cheapest price to its dearest. The deck names a system's danger in
pips beside its word.

Voidrunner offers saved display presets from station Display Options: full palette
using the existing terminal color depth, the same palette with motion off
(`fast`), basic 16-color, monochrome artwork, and plain text with ASCII artwork.
Monochrome/plain suppress ANSI styling; plain maps the whole glyph vocabulary to
equal-width ASCII while retaining Unicode pilot text in the career. Encoding is
an independent saved preference: Automatic uses CP437 for classic drop files
and UTF-8 for standalone launches; UTF-8 and CP437 can be selected explicitly.
NetBBS always receives UTF-8 because the host converts output for its caller.
CP437 output preserves encodable characters and uses explicit, equal-width
substitutes for unsupported artwork. Other user text is transliterated for
display without changing the stored name. The encoding preference defaults to
Automatic in older saves, survives retirement, and checkpoints before applying
or acknowledging a change. Each preset previews
itself on the Display Options screen: the sample beside a preset's name is drawn
the way that preset would draw it, so the choice is made by looking rather than
by reading an adjective. A chosen preset checkpoints before acknowledgement;
browsing and reselecting the current preset write nothing. The validated additive
preference defaults to full palette for older careers and survives retirement.
Apply it after loading a valid career and before its normal title/welcome output;
recovery uses the default presentation until a valid career is available. Motion
is on in `auto` and `basic` and off in the other three, under the conditions in
the Voidrunner presentation contract above.

A pilot's own trading never moves a price in the pilot's favor (review).
A station's drift rises as the pilot buys there and falls as they sell, and it
used to be one price for both sides of the counter. Every order moved it by up
to 5% however small the order, and a whole lot traded at the price before it,
so five five-unit purchases followed by one sale of the lot paid a profit
without leaving the dock (about 1,000cr a station in a Freighter), and a hold
of imports sold for up to 41% more after a few small purchases of the same
goods. Each side now sees only the half of the movement that goes against the
pilot: buying raises what the station asks and never what it pays, selling
lowers what it pays and never what it asks (`price_for`, `sell_price_for`). An
untouched market quotes both sides exactly as before, and an economy event
moves both, since that is the market and not the pilot. Nothing is saved for
this; it is read from the drift a career already carries.

At the sell prompt, Return sells the spare cargo up to what the station will
take, as Return already buys a full tank at the fuel prompt: selling the hold
is what a trader docks to do, and it took six keys. Cargo a delivery is waiting
for is never part of it and still has to be typed and confirmed.

**Tactical ruleset 4: a contact may jump its pattern (review).** A
contact's pattern, the move it makes next and that move's exact damage were all
on the panel, so one rule solved every fight: Guard on a volley unless the shot
kills, otherwise Fire. The telegraph is the right idea for a door -- readable,
quick, no reflexes -- and it stays; what goes is the certainty. From tier 2 a
contact may *jump its pattern* and make the move after the one it is set up
for: an attack that turns out a volley, a volley that turns out a recovery
with the Guard spent on it. The panel says so in the row it already had:
`HARRY > volley > recover   incoming 9-13, or VOLLEY 17-24 (30%)`. Tiers 0 and
1 are read perfectly, so a career's first fights teach the pattern as they
did; tier 2 is read 80% of the time, tier 3 70%, tier 4 60%, and each
Long-Range Scanner tier reads a tenth more, which gives the scanner something
to do in a fight. A jumped move is rushed and lands at 85% of its strength.

The jump is rolled when the contact acts, never when the panel is drawn: the
event RNG's state is saved with the fight, so a resumed turn makes the move it
would have made, and the panel can be redrawn or paged without changing
anything. A contact read perfectly draws nothing, so every low-tier fight is on
the random sequence it had under ruleset 3. A fight keeps the ruleset it
started under, as before: one saved under ruleset 3 is certain to its end.
Nothing new is saved; the tactics record has the four fields it had.

The same ruleset gives the Skirmisher a recovery (`harry > volley > recover`;
it was `harry > attack > volley`). Which pattern a raider flies is a hash of
its name, and a starting Shuttle that Guarded correctly beat a tier-3 Raider 99
times in 100 and a tier-3 Bulwark 94, and a tier-3 Skirmisher twice: a fight
decided by the name the raider drew. Under ruleset 4 the same Shuttle wins
about 68%, 58% and 64% of those (1,500 fights each, the door's own functions),
which over the ten raider names is 61% where ruleset 3 was 58%. Tier 2 stays a
win for a starting ship and hull lost by an upgraded one is within a few points
of what it was. The contact's pattern is named beside its tier on its own row
(`Ashclaw ... tier 3 Skirmisher`), and the pattern row is the cycle alone.

**A system's own market (review).** A price was the commodity's base and
the economy's two multipliers and nothing else, so forty-eight systems were
five price tables: a pilot who had seen one Tech station had seen them all, and
charting a system told them nothing a trader could use. About three systems in
five now have one thing of their own, a standing surplus of one good (sold 30%
under its usual price there) or a standing shortage (bought 40% over it).
Always a good that economy neither makes nor wants, so a trait is a second
source or a second buyer for something -- a Mining world with Medicine to
spare, a Tech world short of Textiles -- and never a better deal than the
trade the economy already defines. Routes get geography and the neglected
goods get buyers; income is not inflated. Home has none.

A trait is drawn from the galaxy seed and the system's number with an RNG of
its own, so galaxy generation keeps its seed's call sequence, the galaxy
version stays 1 and nothing is saved. It is found by docking: charting or
scanning a system names its economy and its danger, and its market is a `?` in
the chart's MARKET column until the pilot has stood in it, which is the one
column on the chart that says "go and look". The first docking says what was
found among the arrival's results; after that it is a badge on the market's
header (`RAW ORE CHEAP`), the chart's column, the remembered market's heading
and the Viewport's station view, in the market's own two words. The price
ladder a quote is judged against is still the economies' own, so a surplus
reads `cheap` and a shortage `dear` there. A career begun before this build
simply finds its systems have traits; its remembered quotes are as stale as
any others. The chart's MARKET column takes the SECTOR column's room at eighty
columns; the sector is on the star map's Info.

**What a rank brings (review).** A rank was a title, a scene and a chat
line: none unlocked a ship, a contract or a price, so the ladder a career is
measured by changed nothing a pilot could do. Each rank above the first now
brings one thing, and all of them are about contracts, which is where a rich
pilot's turns had least to offer: a fourth contract slot at Independent
Trader, half as much again on every contract's reward at Merchant Captain, a
fifth slot at Void Baron and double pay at Legend of the Frontier (10% and 20%
until the careers were flown; see "What a contract pays"). Ranks are
retained, so a perk never lapses when the credits are spent. The premium lives
in `mission_reward_for`, the one payout rule every screen quotes a contract by,
on top of the Concord commission where that applies -- and deliveries and
surveys now pay through that rule too. They paid the bare reward while the
screens quoted the rule's figure, which were the same number only for as long
as nothing but the commission (bounties and escorts) changed it. A promotion's
scene, its result line and the Pilot Record's next-rank row say what the rank
brings.

**Station stakes (review).** By about day 45 of a trading career every
upgrade and both refits are bought, and the top rank is another seventy-five
jumps of the same runs with nothing to work toward (issue #405 lowered the top
rank for this reason and left the sink open). A stake is something to own: a
share in a station's yards, bought at that station's market (`[K] Stake`) in
three steps of 15,000, 30,000 and 60,000cr, at up to three stations --
315,000cr in all, which is the second half of a career.

What it buys is the one thing that throttles a route flown again and again. A
station's stock and demand pools refill six or three units a day, and a pair of
stations worked back and forth settles to a fraction of its first runs. With
one, two or three steps the pools at that station come back two, three and
four times as fast for the holder. A pair of staked stations is a lane that
keeps paying; it does not out-earn touring the galaxy, it is another way to
fly, and it gives the big hulls the pools used to cap something to carry. A
stake changes no price and no ceiling.

Nothing new is saved. A step bought is a flag, `stake_<system>_<step>`, and a
career's flags are a set of names an older build keeps whole. Only the pace of
refill changes, never a pool's ceiling, so every stored figure stays inside
what any build will load. That ruled out the more obvious design, deeper pools:
a stored stock above the old ceiling is a save an older build refuses. Stakes
belong to the career and end with it. The market's header wears `STAKE 2/3`,
the exchange quotes the faster pace, two achievements count the steps held,
and buying in is news on the wire.

**Options that were never the right key (review).** Five rules had an
option on screen that no pilot should have chosen, and an option nobody should
choose is noise on a small screen.

- *Dump* jettisoned one unit whatever the hold held, for twenty points of
  escape over Evade, so with cargo aboard Evade was never right. From ruleset 4
  a Dump at a raider the ship can fight costs an eighth of the hold, one unit
  at least; Evade is the free one. Against a raider that outclasses the ship
  it is still half the hold.
- *The customs bribe* risked the cargo, a fine of its value and more, standing
  and notoriety, to save half the cargo's value three times in five: it lost
  to surrendering for every hold. It is now taken 75% of the time, which makes
  it the better bet for a hold worth more than about 900cr and still the worse
  one for a few units.
- *Contraband* sold at its base price away from a Haven, which left Narcotics
  64cr a unit against 96cr on legal Electronics with no customs to pass. It
  now fetches half as much again (`CONTRABAND_STREET_PREMIUM`): 156cr a unit
  on Narcotics, the best margin in the galaxy for a pilot who gets it past an
  inspection, and enough that the Cartel's standing, which follows contraband
  profit, is reachable.
- *Textiles* were made on every farm world and wanted nowhere. Tech stations
  want them.
- *The outclassed rule* asked whether two volleys would break a full hull. A
  stock Freighter's 140 against a tier-4 raider's 138 was two points the wrong
  side: not outclassed, so no half-hold Dump and no Evade floor, and dead about
  as surely as the Shuttle the rule was written for. From ruleset 4 a raider
  outclasses a hull that two volleys would leave under a twentieth.

`economy_price_factor` is the one rule a quote and the price ladder it is
judged against both use.

**The staged opening (review).** A first career's first deck listed
fourteen services at one weight: a ledger with nothing in it, an archive, two
factions and a hall of fame beside the four things a first flight is made of.
The rules are gentle -- losing the ship is a tow, the first contract is
hand-held, nothing is permanent -- and that screen was not. A first career now
opens on Market, Chart, Board, Yard, Status, Guide and Display, three rows of
services and twelve rows of deck at 80x24. The Ledger, the Viewport and
the Hall of Fame arrive after the first jump, and Contacts (below) after the
third; the arrival that brings them says `New on the deck:` among its results. Whatever a pilot is already involved with is on the deck
whatever the day -- a faction they have standing with, an archive errand begun,
a ledger with a trade in it. A service that has not arrived still answers its
key, and the Pilot Guide names them all, so nothing is locked. A pilot who has
retired once sees everything from day zero. It is derived from the career's day
and what it already records; nothing is saved for it. Disembark is not in the
grid at all: the action bar under it always says `[Q] Exit`, and as the grid's
last entry it was, on the days the count came out one over a multiple of
three, a row of window to itself.

**Contacts (review).** The deck listed Concord, Blackwake and the Archive as
three services among fourteen, at the weight of the market and the chart, and
a pilot opens each perhaps five times in a career. They are three people, and
one entry now. `[N] Contacts` lists each with the one thing a pilot opens their
page to learn -- how far the commission or the Cartel's regard is, or whether
the membership's perk is active; what stage Mara's assignment is at and how
full the sector files are -- and a key to that page: `[P]`, `[W]`, `[A]`. The
three rows are a table at 80 columns, which is why the Archive's row says
`record to recover` and leaves where to Mara's own page. The pages themselves
are unchanged, and `[P]` and `[W]` still open theirs from the deck for fingers
that know them. The deck is twelve services in four rows where it was fourteen
in five: a full deck on day three is fourteen rows at 80x24, which is exactly
the console's part of the screen. Contacts arrives on the third day, or sooner
for a pilot with any standing, an errand begun or a sector's story heard.

**The guide in two (review).** The Pilot Guide opened on how to press Back
and was then rewritten to open on what the game is; after that it grew a
paragraph for every rule this review added, to thirty paragraphs and about
1,070 words, met all at once behind `[G]`. It is two things now. **First
Flight** is what a first turn needs and nothing else: what the game is, the
optional first delivery, the five steps of a trade (buy, fuel, fly, sell,
upgrade) and where the rest is -- about 170 words, one page at 80x24 whatever
stage the first delivery is at, and what `[G]` opens on for a career's first
five days. The **Reference** is what a pilot looks up later, a few lines to a
topic under five headings (trading, flying, fighting, work, trouble): about
500 words on three pages at 80x24, and what `[G]` opens on after day five or
for any pilot who has retired once. `[R]` and `[F]` turn between them; the
First Flight offer is on First Flight only. The whole guide is about 680 words.
Nothing a pilot needs is only in the guide: each rule is also on the screen it
governs, which is what let two thirds of the old sentences go.

**The exchange, seen.** A fight's picture was still: two hulls and a lock, the
same from the first turn to the last, while everything that happened was a
sentence and two bars. The shots now cross the window. The pilot's bolt goes
out and the contact flares white where it lands; then the contact's comes back
and the pilot's own hull takes it. Only what happened is shown: a guard that
took nothing draws no return, a failed escape draws only the one that came
back. It is drawn over the canopy cell by cell and every cell is put back as it
was, so the place is still one picture painted once, and never on the console,
its action bar or the bottom-right cell. It plays on the next page, before the
bars drain, under the rules every effect keeps: `auto` only, any key ends it at
once with the window restored, and all of it is under half a second. The
picture and the shots ask one function where the two ships are
(`combat_stage_points`), in all three layouts.

**Rivals.** A raider was a name from a list of ten, a tier and a hull: met,
dealt with, gone, and the next one owed nothing to the last. A raider that got
the better of the pilot -- one they ran from, one they paid off, one that broke
their ship -- now remembers. From two days later and for forty, one raider
contact in two turns out to be that ship, a tier stronger for what it took, and
the fight opens by saying so: "The Ashclaw again. This is the ship that broke
yours." Destroying it settles the score: its salvage over again, an
achievement, a line on the board's wire, and it does not come back. Getting the
worse of it a second time keeps the score open at the tier it has reached. A
career keeps three scores at most, the newest, and Status lists them with what
each one did and how long it will remember. Which contact is the rival follows
from the seed and the day, so the encounter's own draws are what they were. The
scores are a field of the save (`rivals`), absent until there is one, and a new
career starts with none.

**The prize (review).** Winning a fight ended it: the raider blew up, a sum of
credits appeared, and the one moment in a fight when the pilot holds every card
had nothing in it to decide. A beaten raider is now dead in space -- the scene
says `TARGET DISABLED` and its hull is still there when the light goes -- and
what becomes of it is a choice, each paid in a different coin:

| Key | Choice | Pays | Costs |
| --- | --- | --- | --- |
| `S` | Strip it | the scrap's credits, `40 + 60 x tier`, as a kill always paid | nothing |
| `C` | Take its cargo | one good, worth 2.5 times the scrap at its usual price | the scrap; hold space; a market; two goods in nine are contraband |
| `H` | Hand it to the Navy | Concord +5 where a kill is +2, and a point of notoriety forgiven | the scrap |
| `L` | Let it limp home | Blackwake +3, and a favour: the next raiders met are waved off | the scrap, and the Navy's +2 |

A trader with a full hold strips it; one with room takes the cargo and carries
the risk; a pilot working toward the commission or shedding a wanted flag hands
it over; one hauling something precious through bad space buys the next
passage. What the raider carried follows from the seed, the day and its name,
so it draws nothing from the event RNG and is the same however often the page
is opened. A favour is called in at the next raider contact inside forty days,
whatever its size -- a squadron is turned as readily as one ship -- except that
a rival with a score to settle is not turned by anyone's debt. A career holds
three favours at most, and Status lists them.

Three fights leave no choice or less of one. A warrant's target is the Navy's
already: it is stripped or emptied, not spared and not handed over twice. A
squadron's first ship is stripped as it always was, since its wingman is still
shooting. A patrol is no prize at all.

Flown through the simulator, 200 careers a pilot with every pilot making the
same choice at every wreck, no choice wins on money. Stripping is what the game
was, to the credit. Taking cargo is within 2% of it either way: the goods are
worth more than the scrap, and the hold they fill is not carrying trade.
Handing over costs a contractor, who fights for a living, 7% of a career's
worth and nobody else anything that shows. Letting raiders go costs the same
contractor 5%, halves a trader's fights, and takes ships lost per career from
0.51 to 0.34 across all pilots. Standing, which the simulator's pilots do not
spend, is what the last two are for.

The question is part of the fight's saved record (`prize`: open, then the key
chosen), committed with the win, so a connection lost on the page comes back to
the page and never to a second answer; the kill is counted when it is won, not
when the wreck is decided. While it is open the window shows the two ships with
the alert over: the contact dark and adrift, embers falling away from it, no
lock. Favours are a field of the save (`favours`), absent until there is one;
a fight in progress from an earlier build finishes with the question like any
other.

**Dock work (review).** Losing a ship was never a dead end, and for a few
careers it was the next thing to it. The tug takes its fee out of whatever is
on hand, so a pilot wakes at Freeport with nothing, a quarter of a hull and an
empty hold. Trading wants capital and a delivery wants its goods bought; what
is left is to fly the quarter-hull out for a survey or a bounty, lose it, and
wake at Freeport with nothing. Flown through the simulator, seven careers in
eight hundred were in that loop for most of their hundred days, towed home
twenty-six to fifty-six times each. Freeport's foreman now has a shift for any pilot there
with less than 600cr, the price of a Shuttle's hold: `[F]` on the deck, named
by an alert while it is open. A shift costs the day -- contracts run down,
prices and seasons move, the crew is not charged -- and gives three things:
200cr, a hull patched to half by the yard hands (never past it), and what the
dockers were saying, which is a rumour whenever there is one left to tell.
Three shifts are a hold of cargo, a ship that can take a hit and a lead on
where to carry it. It is a floor and not a wage: a Shuttle's ordinary day of
trading pays several times as much and a day is the one thing a door game
rations, so nobody who can fly does this instead; and it closes the moment a
pilot can trade. With the simulator's pilots taking the shift when they have
nothing, no career is towed home at all, every trader and explorer ends in a
Carrier, ships lost per career fall from 0.59 to 0.51, about one career in ten works the docks at
some point, and none works them more than seven times. The wreck's own message
says where the work is when it leaves a pilot under the line, the guide has a
line for it, and a first shift is a hidden achievement. Nothing is added to
the save but the counter that achievement reads.

**The crew take stations (tactical ruleset 5).** A fight was one resource and
two verbs -- Guard the volley, Fire the rest -- and a specialist was three
points of damage or nothing at all. Each specialist aboard now has a station,
used once a fight, and when to spend it is the fight's other question. The
gunner's Called shot is a Fire at half as much again that cover and harrying
cannot blunt: best into a recovery, or held to finish. The engineer's Mend
gives back a quarter of the hull for the turn's shot, with the contact still
firing: best while it recovers, worst into a volley. The navigator's Slip is a
Fire at full strength that the contact's own move only grazes, a quarter of it
landing: it wants spending on the volley, and a contact that jumps its pattern
can make a pilot spend it on a recovery instead, which is what a better read
is worth. The panel has a row for each station still to hand, quoting what it
deals and takes like every other option, and the exchange names who did it.
A ship without crew fights exchange for exchange as it did, and a fight begun
under ruleset 4 keeps that ruleset to its end. What a fight has spent is in
its saved state (`tactics["spent"]`).

The sizes are from fights flown with the door's own functions and a sensible
pilot at the keys. A starting Shuttle against tier 3 wins 56 in 100 alone, 98
with a gunner and 96 with a navigator. A Shuttle with one tier of weapons,
shields and hull against tier 4 wins 19 alone, 64 with a gunner, 57 with a
navigator and 97 with all three aboard, losing over half its hull doing it. At
double strength and a clean miss the same full crew won every time and lost a
third, and tier 4 has to stay a fight. Whole careers do not move: ships are
lost in a career's first days, before there is a crew to lose them with.

**Faction contracts (review).** Joining a faction gave a perk and a
story, and after the story nothing: membership never again put anything in
front of a pilot. A member in good standing -- the same test the perk uses --
now finds the faction's own work on about one board in two. The Concord Navy
posts a warrant wherever its writ runs, which is every station but a Haven: a
bounty at the usual pay, on a raider of at least tier 1 near a charted system
within three jumps, worth 3 Concord standing when the ship destroyed is the
right one. An ordinary bounty is worth none, and a wrong kill still costs what
it always did. The Blackwake Cartel posts a run at a Haven, where its goods are
sold: contraband to a station that is not a Haven, two to four jumps out, for
half as much again as a delivery of that value, and 3 Blackwake standing. A run
earns nothing with Concord, where every other contract earns 1. The goods are
handed over before the far station's customs look, so it is the harbors on the
way that make it a run, which is why it is never the next jump out. A faction's
offer comes from its own draw and takes a full board's last place, and never
starts a chain. Whose work a contract is is a field of the contract
(`Mission.faction`); see the next paragraph for why it was not one at first.

**Contract chains (review).** Every contract was a single errand: taken,
flown, paid, forgotten, and the next had nothing to do with it. One delivery in
three is now the first of three. On the dock where it is handed over the client
posts a second leg on that station's board, and after the second a final one.
A leg goes one or two jumps on, carries something this station makes where it
makes anything -- so it can be bought where it is taken -- at half to all of
the largest delivery the hold is offered, and pays a quarter more than a
delivery of its size, then half as much again. It is an offer like any other:
it wants a free slot, it can be left, and it goes when the board turns over.
Carrying all three is an achievement. A leg is drawn by its own generator, so a
board's ordinary offers are what they would have been, and it takes a full
board's last place. A promised leg is a flag until the board is next
prepared, which is the same docking. Flown through the simulator, chains leave
a contractor's worth where it was, to within 1%: they are something to follow,
not a raise.

**A chain has a client, and a contract says what it is (review).** Chains and
faction work were first built so that no contract gained a field: a leg was
known by how its description began (`Second leg:`), and so was a warrant or a
run. That kept the save's shape for the sake of an older build reading a newer
save, which is not something this door supports or needs -- a SysOp replaces
the file and the new build reads the old saves -- and it cost the game
something real: a rule that reads prose cannot be validated, and a chain that
does not know where it began cannot be anyone's. A contract now carries `leg`
(2 or 3), `chain` (the number of the contract the chain began with) and
`faction`, each absent from the record of a contract that has none, and each
checked when a save is read: a leg is a delivery, a warrant a bounty, a run a
delivery, and no contract is two of them. With the chain's first contract on
record the chain has a client -- one of sixteen freight houses, by the career's
seed and that contract's number, the same on all three legs. It is who "has
more work" on the dock, it is on the contract's sheet (`CLIENT Halloran
Freight, leg 2 of 3`), and it is who remembers the ship that carried all three.
A contract posted by the builds in between has no fields and is read by its
description once, when it is loaded.

**The jump is its destination's (review).** Every jump was the same
violet tunnel, and a career plays it every turn. A charted destination now
lights the tunnel in its own trade's light -- the core, the streams and the
hoops take half of it -- and its world, the one its dock and its atlas page
show, comes up out of the core at the far end in three steps and holds. An
uncharted destination keeps the violet and shows a dark disc with nothing on
it, which is all a pilot knows of it; the scene is never handed more than the
chart has. A hop that burns one unit of fuel plays twenty frames where a longer
burn plays twenty-six, to the same last picture. The far end is drawn over the
streams, so the middle of the tunnel is still once it has arrived. At 80x24 in
truecolor a charted jump is about 83 KB where an uncharted one is 79, inside
the budget every scene is held to, and a one-unit hop is 64.

**The atlas (review).** The Viewport showed the ship, the station the
pilot was docked at and one landmark: three pictures of things already on the
deck, and nothing to come back for. Every system has had a world of its own
since the review's first pass, and each was seen only from its own dock. The
station view is now an atlas. The Viewport opens on it, at the world outside,
and `[N]` and `[P]` turn through every system the pilot has charted, by sector
and then by name, each drawn as itself with what is known of it: sector, trade
and danger; what its market is known for, or said to be, or that it has not
been seen; when the pilot last docked there; a workshop, a stake; and how much
of the galaxy that is (`world 7 of 14 charted; 9 of 48 docked`). It is a record
of where a career has been and the place to look a system up without flying to
it. The same facts are the text portrait's sentences in `mono` and `plain`
(`atlas_facts`). The ship is view 1, as it was, and is what the yard's `[V]`
opens. Two achievements count the harbors of one career, at twelve and at
thirty-six. Nothing is saved for any of it.

**The futures exchange is closed (review).** A futures order held today's
price for an 8% fee, to be collected at the same station five, ten or twenty
days later. Seasons (the next paragraph) were added partly to give it a point:
a price a pilot could see rising. Then the simulator's pilots were taught to
use it -- an order at a station they had docked at before, whenever the season
promised more than 14% by collection day -- and every one of them ended a
hundred days poorer:

| Pilot | Without futures | With | Orders collected | Saved per career |
| --- | --- | --- | --- | --- |
| trader | 355,028 | 348,591 (-1.8%) | 299 of 678 | 128cr |
| contractor | 256,709 | 243,070 (-5.3%) | 210 of 587 | 85cr |
| careful | 357,552 | 348,273 (-2.6%) | 281 of 662 | 119cr |

A price swings an eighth either way and the fee takes most of that; fewer than
half the orders were ever collected, because a pilot's route moves on; and the
credits an order ties up are not trading. The best a perfectly timed order can
do is about a fifth of the goods' price, on one hold, every few weeks. It was
four screens, a row of the deck's alerts and a clause of every recap for
something that cost its user money, so it is gone: `[X]` is no longer on the
market, and seasons remain as what they are for the spot trader. An order in a
save from an earlier build is refunded in full, fee and all, the moment the
career is opened (`close_futures_desk`); its reserved stock goes back to the
station; the first deck says so once; and the save's futures keys
(`active_futures`, `next_futures_id`) are read and never written again. The
measurement can be repeated against an older build:
`python tools/career_sim.py --door <v1.7.2 voidrunner.py> --futures`.

**Economy events are folded into seasons (review).** An event was a boom or a
crash in one good at up to three stations of one economy: 30% either way for
eight to fifteen days, with one running about a third of the time. It was the
fourth thing moving a price -- after the economy, a system's own trait and the
season -- and the only one a pilot could not see coming or plan for: a price
that was simply wrong for a fortnight, with a badge on it. Switched off in the
simulator (`--set ECONOMY_EVENT_CHANCE_PER_TURN=0`, 200 careers a pilot) it
moved no pilot's median by more than 1.4%, the careful pilot's by 0.3%.
Seasons do the same job on a calendar a pilot can read, so the event is gone:
no badge on the market, no alert on the deck, no line in Status, nothing in
the save. The ledger's bulletin, which reported the event, now reports the
seasons of the sector the pilot is in -- each legal good rising or falling,
for how many more days, and how far from its usual level -- which is what the
market's TREND column says of one station, said once for the sector. A save
with an event running is read and simply has none; the prices it held drift
back to rest like any other. The one random draw a day that the event's chance
took is still drawn, so a day on which no event would have begun leads to the
encounters it led to before. From the first day one would have begun -- about
one day in twenty -- a seed's luck differs, as it does after any rule change.

**The flight allowance (review).** A jump cost fuel and nothing else, so a
career was as long as an evening. The simulator's trader has bought everything
the game sells by day 138, and nothing stopped a caller flying those 138 jumps
in one sitting and having no reason to call again. A door game is paced by
what it rations, and this one rationed nothing.

A caller now has twelve jumps a real day (`FLIGHT_PER_DAY`). Unflown jumps
carry over up to two days of them (`FLIGHT_BANK_DAYS`), so a missed day is
not lost and a weekend can be saved for; a new pilot starts with one day. At
twelve a day the 138 jumps to everything are about eleven and a half days of
calls, and a career to day 300 is twenty-five.

What it rations is the jump and only the jump. Trading, the yard, the board,
the ledger and every page of reading cost nothing, so a caller with no jumps
left can still sell, buy, take a contract and plan the route for tomorrow. A
shift on Freeport's docks is a day, and spends a jump like one. A journey that
was interrupted after its jump was spent is finished without a second.

It is said where it matters. The deck's career row carries `Jumps N`, the
chart's header carries the same figure beside the day and the fuel, the
departure question adds `Your last jump today.` to the last one, and with none left the deck has an alert and the
chart refuses before it asks, both with the time until midnight on the node's
calendar. The Reference has one sentence on it. Where flying is not rationed
none of this is drawn.

The allowance belongs to the caller, not the career: it is one small save
field, `flight` (the calendar day it was last reckoned on and the jumps left
then), and retiring carries it into the next career, so retiring refills
nothing. A clock that runs backwards earns nothing. A save without the field
is a caller with one full day. A SysOp sets the figure with `DOOR_JUMPS` (1 to
999), and `DOOR_JUMPS=0` is no limit, which is also what a domain-only world
has: the executable binds the calendar (`World.flight_clock`) and the figure,
as it does the dispatch's. `DOOR_JUMPS_DAY` pins the day for the gallery, whose
cached careers would otherwise have more jumps to show tomorrow. The suite's
launched doors run with the allowance on, as a caller's does; a walk that
needs more than twelve jumps has to set `DOOR_JUMPS=0`.

**The Regatta (review).** One galaxy a month for every pilot on every board,
flown in a second career beside a caller's own, ranked by net worth. The whole
of it is in [month-galaxy.md](month-galaxy.md); what matters for the code is
here.

A second career sounds like a second save system and is not one. Every
function of the storage layer takes the directory it works in, so a Regatta
career is the same file in another directory, `regatta/<month>/` under the
save directory, with its own score records beside it. Nothing in the storage
layer changed. The session holds the caller's one lock, which is in the save
directory itself, for both careers; the door keeps the caller's own world in
memory and swaps which one the deck is drawn for (`own`, `active_dir`). The
checkpoint of each world is bound to its own directory when the world is made,
never to a variable that changes.

The allowance of jumps is the caller's. Each career file keeps its own record
of it and reads the other's (`World.flight_sibling`); the allowance is the
lesser of the two, which is always the one written last, since a record read
later says what would be left had nothing been flown since. Neither career
writes the other's file, so no save is ever written for a career that is not
being flown. When the door is launched, the records of all the caller's
Regatta careers are read from their files without opening the careers
(`regatta_flights`, `peek_flight`), and the caller's own career, which is
being opened anyway, takes over the strictest (`settle_flight`). Every month's
is read, not only this month's: the last jumps of November are in November's
file, and on 1 December nothing else says they were flown (#125). The same
holds where a SysOp has switched the Regatta off since.

The galaxy is the month's: its seed follows from the month alone
(`regatta_seed`), and a save that claims a Regatta month with another seed is
refused. Net worth (`career_worth`) is derived from the save, not counted as
it is spent: credits, cargo at cost, the price of every module tier fitted,
the yard's price of the hull, and the stakes held. A Regatta career's score
record carries the month, that figure and the day, updated at every save
while the month lasts and left alone after it.

A career whose month is no longer the month is over (`regatta_over`): the
main loop returns the caller to their own career at the next deck. Retiring is
refused in one. Game events for NetBBS are bound to the caller's own career
only. The suite and the gallery pin or switch off the month with
`DOOR_REGATTA`, as they do the dispatch's day.

**Epilogues, and the last site (review).** Two of the game's stories stopped
a step early.

A faction's case ended on its closing line and was never heard of again: the
choice between two people's needs had one sentence of consequence. Twelve days
after a case closes (`EPILOGUE_DAYS`), word of what came of it reaches the
pilot at whatever dock they are at, once, as `Word from Edda Ro: ...`, and
stays on the case's page under `SINCE THEN`. Each of the four endings has its
own. None says the pilot chose wrongly: each says what that choice cost and
what it bought. The prosecution got its plea and the clinic its medicine
eleven weeks late; the clinic that was put first has not run short since, and
the official still has a desk. A closed case's record gains the day it closed
and whether its word has come (`day`, `epilogue`); a case closed by an older
build has neither, and its word is simply due. Word of a case counts as
something said, so the dock itself stays quiet on that arrival.

The first site's record leads to a second, and there the trail stopped: a
pilot with a finished ship had no place left to go to. The second site's
record now carries one more bearing, to a place that is not one of the four:
the Last Beacon, a relay buoy past the charted lanes, in the most dangerous
system the galaxy has that is not already a site and, where there is one, in a
sector neither earlier site is in. Over a hundred galaxies that was danger 4
in 64, danger 5, where the elite raiders are, in 25, and danger 3 in 11: it is
a destination for the ship a career ends in. It
pays 15,000cr, has its own achievement, and its record is the last and reads
whole on the spot: a log of one line a day for sixty-one years, in a dozen
hands, with the next date written under the last entry and the line left
blank. It has every picture a site is drawn in: a portrait for terminals
without pixels, and in the Viewport a buoy with a band of hazard paint, solar
wings, a mast on two stays and a lamp that turns. Only the second site's
record leads to it, and the route planner takes its bearing uncharted, as it
does the second's. One more flag is saved (`landmark3_investigated`).

**Dock voices (review).** An arrival reported what it cost and what it paid.
Unless a crew member spoke, a rumour was going round or the sector had a part
of its story to tell, a station said nothing, and one Industrial dock was the
next Industrial dock. On about one quiet arrival in three a pilot now gets a
line of what the dock is like: eight for each of the five kinds of economy,
forty in all and about 520 words, written and not generated. A Mining dock has
ore dust on the dockmaster; a Tech berth tells you your landing was within
tolerance; at a Haven the receipt is a nod.

A dock speaks only when nothing else did, so a line of colour never takes a
row from something a pilot can act on. Whether it speaks and what it says
follow from the seed, the day and the station, and it draws nothing from the
event generator, so no encounter changes because a dock had something to say.
Every line is one row of an 80-column deck or two, and tests hold them to that.
Nothing is saved.

**Legacy (review).** Retiring began a new career that owed the old one a few
hundred credits and a module tier. Everything a pilot had built became a line
in a dossier, and the second career was the first one again. A retiring pilot
now passes one thing on, chosen with `[L]` on the Career Finale page, and the
next career begins with it:

- a stake: the first step of a stake at Freeport, where every career begins;
- a veteran: one specialist aboard signs on again, as who they were and at
  the service level they reached. Their errand, if they had one, belonged to
  the old galaxy and stays there;
- a name: the faction that thought best of the pilot remembers. Half that
  standing, up to 40, and none below 20. It opens no membership by itself.

One thing, not all three, and none of it is credits: the next career still
starts in a Shuttle with a rookie's purse. Nothing is passed on unless the
pilot chooses; `[L]` goes round what this career has to give, so a career
with no crew and no standing is offered a stake or nothing. The plan's third
option was a charter unlocked. The hard charter was built open to everyone,
so there was nothing to unlock, and a name took its place.

The dossier records what was passed on (`legacy`, absent for nothing), and
says it. A dossier written before this has no such field and reads as it did.
The board's score record does not carry it.

**A rule for each sector (review).** A sector was a name, a filter on the star
map, a season, and, since the sector stories, something its docks say about
themselves. Nothing was different about flying in one. Each of the six now has
one rule of its own, taken from its story, that changes what is worth doing
there:

    Coreward Verge    patrolled         raiders half as common, customs twice as
                                        strict, one more Concord standing for a
                                        contract finished there
    Auroral Span      restless seasons  seasons swing twice as far
    Farrider's Edge   far out           a survey into the sector pays double;
                                        its yards charge half as much again
    Hollow Reach      old workings      yards repair at half price; raw ore and
                                        refined metals are always in glut
    The Long Dark     the lamp          a jump into the sector burns one more
                                        fuel; a dock there gives a jump's worth
    Outer Fringe      lawless           no customs anywhere; raiders a tier
                                        stronger

A rule is the sector's and not a station's, so it is learned once. The docks
say it with the first part of the sector's story (`sector_tale`), the sector
file keeps it, and wherever it moves a figure the page that shows the figure
says why: the price's own reasons name `Hollow Reach's old workings`, a
contract's sheet has a `SECTOR` row for a doubled survey, the yard's header
says `repairs at half price`, the chart warns of the Fringe's raiders as it
warns of any, and the dock in the Long Dark reports the fuel it left. Nothing
is saved: a system's position gives its sector. The Reference spends no words
on it: the sentence about sector stories now says each sector has a rule and
a story.

How each is done, where that is not obvious. In the Verge half the raiders
never come, and it is the same one draw that decides it: the encounter that
would have been a raider is nothing half the time (`encounter_kinds`), so the
event sequence is the length it always was and everything else is exactly as
likely as it was. In the Fringe the customs roll is still taken and can never
succeed, for the same reason. The Fringe's extra tier stops at the top named
tier, as the hard charter's does, and the two together still do; elites are
danger 5's and no sector's. The Long Dark's unit is added after an engineer's
saving, and the lamp gives the cheapest jump out of that station, as far as
the tank has room.

Three proposals changed in the building. The Edge was to have dearer fuel:
the fuel price is one constant read in more than twenty places, most of them
planners and estimates, and a price that differs by station would have made
those wrong, so its cost
is in the yard instead, the mirror of the Reach. The Fringe was to sell
contraband at every station: prohibition is checked in about twenty places, and
contraband already sells at half as much again outside a Haven, which with no
customs is the rule a smuggler wanted. And the Reach's glut is the same 0.7 a
station's own standing glut is, not a new figure.

Measured over 200 careers a pilot to day 100, with all six rules. The day-100
medians are within 2% of where they were and `tools/check_careers.py` reports
0 problems. The simulator now reports trade margin a docking by sector, which
was this change's own check (no sector more than 25% above the average):

    Auroral Span      3,594   +9%
    The Long Dark     3,547   +8%
    Outer Fringe      3,239   -2%
    Coreward Verge    3,174   -4%
    Farrider's Edge   3,128   -5%
    Hollow Reach      3,091   -6%

Before the rules the spread was +7% to -9%, so the rules did not make any
sector the place to trade. Freeport can be in any sector, so the sector a
career starts in is now a difference between careers. It is a small one: by
starting sector the day-100 median runs from 370,327 (Hollow Reach) to 383,780
(the Long Dark), the day-20 median from 34,206 to 45,866, and ships lost from
0.38 (the Verge) to 0.63 (the Long Dark). A start in the Fringe, where raiders
are a tier stronger from the first jump, is not the worst of them.

The suite has a fixture, `plain_sectors`, that puts every system in the Span,
whose rule moves only seasons. It is for tests that pin raiders, customs,
fuel or standing in a fixed galaxy and are about something else; the station
such a test stands at may now be in the Fringe or the Verge.

**A trait for each line (review).** A hull was three numbers, and the numbers
did not do what they said. A station holds 48 or 96 units of a good, so a hold
past a hundred and sixty could not be filled, and more hull only made the same
fight last longer. With the two new flagships that was measured: the Argosy
earned a hauler about what a Carrier did, and the Frigate cost a contractor a
tenth of its income. Each line now does something the others cannot.

A hauler is dealt more of a station than the public floor (`HULL_REACH`): a
tenth more of its stock and demand for a Freighter, a quarter more for an
Argosy. The pool is deeper and refills at the station's own rate. The market
says why its figures are larger with a `HAULER x1.25` badge beside the hold.
A Freighter that becomes a Carrier gives the reach up, and the refit preview
says so. A saved pool is checked against the longest reach there is, because
a pool is the hull's that filled it and the career may since have changed hull.

A warship's crew can be called on a second time in a fight (`HULL_ENCORES`):
one station for a Cutter, two for a Frigate, the pilot's choice which. The
panel says `once or twice` of a station that still can be, and `once more` of
one already used. That is tactical ruleset 7, which is ruleset 6 with a
station allowed twice among those a fight has spent; damage is unchanged, a
ship that is not a warship fights as it did, and a fight begun under an older
ruleset keeps one call each. The Shuttle and the Carrier have no trait, which
is the Carrier's price for doing both jobs.

The reach is small on purpose, because income follows stock almost one for
one. A simulated trader in an Argosy ended 57% richer than one in a Carrier
at twice the floor with the rates raised to match, 38% at twice the floor with
the rates left alone, and 22% at half as much again. At a tenth for the
Freighter and a quarter for the Argosy, over 100 careers a pilot to day 100,
it is:

    pilot        in a Carrier   in its own flagship
    trader          390,978     434,790  Argosy   +11%
    smuggler        433,818     492,070  Argosy   +13%
    explorer        374,789     418,525  Argosy   +12%
    careful         391,338     444,650  Argosy   +14%
    contractor      292,283     274,968  Frigate   -6%

The Frigate still costs income: it is bought for the fight. Its hold went from
64 to 96 here, which took that cost from 10% to 6%. Against an elite, staged
900 times a row with every module at its top:

    flagship   alone   gunner        full crew
    Carrier     53%    93% for 67%   99% for 59% of its hull
    Argosy      27%    63% for 63%   90% for 67%
    Frigate     78%   100% for 50%  100% for 29%

So the three flagships are three answers. The Argosy earns the most and is the
worst place to meet an elite; the Frigate earns the least and is the one ship
that can meet two; the Carrier is between them on both counts and needs no
plan. A pilot who goes by the Carrier still gets a small part of the hauler's
reach while in the Freighter, which moves the default simulated careers by 2%
or less and leaves `tools/check_careers.py` at 0 problems on its baselines.

**Three flagships (review).** A Shuttle became a Freighter or a Cutter, which
was a real choice, and then either became a Carrier, which undid it: every
career ended in the same ship. Each line now has a flagship of its own beside
the Carrier, at the same 45,000cr, so the second refit is a choice too.

    hull       hold   fuel   hull    from
    Carrier     160     60    260    Freighter or Cutter
    Argosy      240     50    200    Freighter
    Frigate      96     72    340    Cutter

The Argosy is a Freighter carried to its end: half as much hold again as a
Carrier on three quarters of its hull. The Frigate is a Cutter carried to its
end: a third more hull than a Carrier and three fifths of its hold (it was 64
until the traits note below). Nothing follows a flagship. The four hulls there were are what they
were, and a save needs nothing new: two more hull names are valid.

Each has every picture a hull is drawn in: the pixel sprite every scene, the
deck and the Viewport fly (`_SCENE_HULLS`), and a large and a compact portrait
for a terminal without pixels (`PORTRAITS`). A sprite is no wider than the
Carrier, twenty pixels, because a scene draws a hull at twice its size and
gives it half an 80-column sky; the first Argosy was twenty-two and a test said
so. The Argosy is five holds a side on one spine; the Frigate keeps the swept
fins of the Cutter and gains a gun mount above and below and a third engine.

What they are worth was measured both ways. In staged fights against an elite
(`tools/fight_sim.py`, 900 each, every module at its top): alone, the Frigate
wins 78%, the Carrier 53% and the Argosy 27%; with a full crew, 100%, 99% and
90%. In whole careers (`tools/career_sim.py --flagship line`, 100 a pilot, day
100) a hauler in an Argosy ends within 4% of one in a Carrier either way, and
a contractor in a Frigate ends 11% poorer. The hold of the Argosy is more than
a station has stock to fill, and the hold of the Frigate is too small for
most deliveries. On these figures alone the Carrier is still the better buy
for income, the Frigate is bought for the fight, and the Argosy is not worth
choosing: that is what the trait of each line is for (the note above).

`all_hulls`, flying every hull class, now means six and takes three careers;
a pilot who earned it when there were four keeps it. Sentences that name a
hull take the article the name takes (`a_or_an`): an Argosy, and, where a rank
is named, an Independent Trader, which had been wrong before this.

**Elite raiders (review).** The strongest raider was tier 4, and a finished
ship does not have a fight with tier 4. Staged with the door and flown by
`tools/fight_sim.py`, a Carrier with every module at its top beats a tier-4
raider every time for 13% of its hull with nobody aboard and 9% with a full
crew. The last third of a career, the part flown in that ship, had no fight
left in it.

Danger 5, which is less than one system a galaxy, now also sends elites
(`ELITE_TIER`, tier 5). A lone raider met there by chance is one 35% of the
time (`ELITE_CHANCE`); a squadron never has one, a bounty or any other raider
whose tier is given never is one, and no other danger rating sends one. The
hard charter does not make more of them. That roll is one more draw on the
event sequence and is taken only in danger 5, so every encounter elsewhere is
on the sequence it always had.

An elite is known by its name, as the pattern and hull of every raider are:
six captains (`ELITE_NAMES`) who are not on the ordinary list, and
`tactical_profile` reads `Ace` for them. Nothing is saved to say so. The Ace
pattern is the volley, the volley again, then a recovery. One Guard covers one
volley and is not ready again until a shot has been fired, so the second
volley has to be slipped, mended through or taken, and the recovery is where
the called shot goes. It is read at 50%, the floor, and 70% with the scanner
at its top. The pattern is kept apart from `TACTICAL_PROFILES`, which stay the
three any ship may meet and the three every fairness test is about.

Tactical ruleset 6 is ruleset 5 with a sixth threat figure and that pattern.
Tiers 0 to 4 deal exactly what they dealt. A fight saved under an older
ruleset finishes under it, as always, and none of them has an elite in it; a
save that claims an Ace under an older ruleset is refused.

The figures are from staged fights, 900 for each row, a sensible pilot at the
keys. Threat 90 against tier 4 at 34, and 60 hull more than its tier would
have (155):

    ship      crew     won   hull a win costs
    finished  none     53%   80%
    finished  gunner   93%   67%
    finished  all      99%   59%
    mid       any       0%   outclassed
    starter   any       0%   outclassed

A full crew is what the fight wants; alone it is a coin weighted by the
pilot. Softer figures
(threat 48) left a finished ship winning every time; harder ones (threat 100
and 100 hull more) had a full crew losing a third. A ship that is outclassed
has the way out it always had: dumping half the hold breaks contact three
times in four.

Beating one pays three times the scrap of its tier, 1,020cr, counts toward two
achievements (one, and five), and the silver one goes on the wire like any
other. An elite that got away comes back as a rival at the tier it already
is. The chart warns a ship it would outclass, a finished ship is not warned,
and the Reference has one sentence. Its hull in the glass is a trident with
two lit muzzles, the size of the other three. Flown through the career
simulator the medians do not move: danger 5 is rare, and this is a fight for
the end of a career, not a change to its economy.

**The hard charter (review).** The game is forgiving by design: a lost ship is
a fee and a tow, a broke pilot has the docks, and a raider is the danger of
its system give or take a tier. That is right for a first career and leaves a
regular with nothing to prove. A career can now be launched on a hard charter
(`SaveData.charter`, written only when it is not `standard`):

- raiders are a tier stronger wherever they are met (`harder_tier`: the rolled
  tier and one more, up to the top one; a tier that is given, such as a
  bounty or a rival, is what it was given). The chart warns of the raiders
  this pilot will meet, and a hulk states the same span;
- Freeport has no dock work (`dock_work_open`);
- the salvage tug charges double (`tug_fee`), and a pilot who cannot pay the
  doubled fee gets the hull its share buys.

It pays nothing extra. What it earns is a seventh Hall of Fame table, which
ranks careers flown on it by credits, and three achievements: Merchant Captain
on a hard charter, the top rank on one, and retiring one. A stranded pilot is
still rescued at no charge: the charter is harder, not a way to lose a career.

It is chosen when a career is launched and at no other time. The launch
question names a third key (`... or [H] for the hard charter? [Y/N, Esc=No]`);
`H` reads out the terms and asks again, and declining there returns to the
first question. `confirm` takes that one extra key as `other`, so every caller
that stubs or scripts the question with Y still launches a standard career and
no scripted flow gains a page. A pilot who retires chooses the charter of the
next career with `[H]` on the Career Finale page, which starts on the charter
the retiring career flew. The Pilot Record carries a `HARD CHARTER` badge and
the terms in one row; a dossier says `hard charter`.

A dossier and a score record carry `charter: hard` for such a career and
nothing for a standard one, so every record written before this reads as it
did. A score record with a field this build does not know is still treated as
a newer build and left alone.

Flown through the simulator (`--charter hard`, 100 careers a pilot, day 100):
a ship is lost in half of hard careers where a quarter of standard ones lose
one (a mean of 0.9 to 1.6 ships against 0.3 to 0.8), the median career ends
1% to 6% poorer, and the unluckiest tenth end 16% to 24% poorer; a ruined
contractor can end with almost nothing (23,635 against 90,104). The simulated
contractor also shows what the docks were for: without them it spends some
careers being rescued, 326 free tows in 100 careers. A caller has the board
for that, where a survey to the next system pays more than a shift did.

**What the dispatch pays (review).** An order paid 600cr and 400cr more a
rank: 600cr to a Rookie Hauler, 2,200cr at the top rank. Against what a jump
earns that is small change. The simulated careers make about 1,800cr a jump in
their first ten days and about 4,000cr a jump from day twenty on, so an order
was worth a third to a half of one jump. While a caller could fly any number
of jumps in a real day that did not matter. With twelve it does: an order that
takes a jump out of the way has to pay for that jump and then some, or the
right play is to ignore it and the door has no daily reason to call.

It now pays by rank (`DISPATCH_REWARD`): 1,000cr, 3,000cr, 5,000cr, 6,000cr
and 7,000cr, about what a jump and a half earns at that rank. The streak is
left as it was, a tenth more for each day running up to half as much again,
which is now worth most of a jump at its top instead of a few hundred credits.
The streak still ends with a missed day although unflown jumps carry over; it
counts days running, the Hall of Fame ranks it, and a run that forgave a day
would not be one.

The simulator now flies twelve jumps to a real day (`JUMPS_PER_REAL_DAY`, was
eight), which is what a caller has. Over 200 careers a pilot the day-100
medians are trader 385,462, smuggler 418,240, contractor 300,993, explorer
365,190 and careful 395,546, and the pilots fly six or seven orders in those
eight real days without planning for them. Over 100 careers with the dispatch
switched off the same pilots end at 351,138, 401,982, 223,022, 323,504 and
347,096, against 387,206, 424,970, 291,484, 372,114 and 394,174 with it: the
dispatch is 5% to 13% of a trading career and 23% of a contractor's, whose
income is the lowest and whom an early thousand credits helps the most. `tools/check_careers.py` carries the new
medians as its baselines. Contract deadlines, crew wages, dock pay and stake
income count game days and are unchanged.

**Laying up (review).** With the jumps of the day flown the door had an alert
and nothing more to say, and a caller logging off with jumps left was told
nothing about what they were leaving. `[Z]` on the deck is now the last page of
a call. Its first half is the next real day: how many jumps there will be to
fly after midnight and how long that is; a `BANK` row, in the tone of a loss,
when the bank is full and some of the jumps left will not carry over; the order
the dispatch gives the next day and what it will pay; and the streak, which
says when it is about to end because the order of the day is still open. Its
second half is what is worth settling before going: fuel, hull, the hold (where
what is aboard sold best, from the price memory, or that it is empty), the
contracts and the nearest deadline, and the tracked route with the fuel it
burns against the fuel aboard. Each row names the deck key that settles it,
and the page answers those keys (`M`, `Y`, `B`, `C`, `J`), so `[Y] repair`
goes to the yard. Every row leads with its mark, as an alert does: the data
sheet layout puts the mark last, and one long value sent every mark onto a row
of its own.

It is offered where there is a next day to speak of, which is a board with a
calendar. The alert a caller gets with no jumps left names `[Z]`, the chart
says so when it refuses, the Reference has a clause on it, and the Dispatch
page gains a `TOMORROW` row with the next order, so the page is not the only
way to learn it. Showing the next order is deliberate: it is the same for every
pilot, it is a reason to come back, and a caller can load for it the night
before. Leaving the door adds one line under the farewell: the jumps left and
the jumps the next day holds. The key is `Z` because `L` is a landmark.
Nothing is saved for any of it.

The plan also listed placing orders as something to do with no jumps left.
That was the futures desk, which is gone, and nothing replaces it here:
trading, the yard, the board and the route planner were already free.

A pinned `DOOR_JUMPS_DAY` stands at noon, so the gallery panels of this page
read `in 12h 0m` on every run.

**Danger pays (review).** A system's danger was a cost and nothing else: more
raiders, of higher tiers, for the same prices and the same contract pay as calm
space. The right way to play was to stay out of it, and the handful of
dangerous systems in a galaxy -- about four of forty-eight are danger 4 or 5 --
were places a career went by accident. They now pay, in two ways. Whatever a
danger-4 station does not make itself it asks and pays a quarter more for, and
a danger-5 station half as much again, on both sides of the counter, so there
is nothing in selling back across it. And a contract that ends at one carries
hazard pay on top of its reward: 25% at danger 4, 50% at danger 5, on every
kind of contract, chained legs and faction work included. Both are said where
the decision is made: the price's own reasons name `dangerous space`, and a
contract's sheet has a `HAZARD` row. Danger 0 to 3 is exactly what it was.

Flown through the simulator with every pilot's nerve fixed (`--nerve 3`
against `--nerve 5`, 200 careers each), a bold trader ends 9.1% richer than a
cautious one for twice the ships lost (0.6 against 0.3), and a bold careful
pilot 17.2% richer for about a third more (0.4 against 0.3). Before the change
the same comparison gave a trader 4.4%. The plan asked for 10% to 20% at two
to three times the ships: the pay is there, most of all for the pilot who
plans, and the risk is at the low end of what was asked because a finished
ship beats most of what danger 5 sends -- which is what the elite raiders of
3.3 are for. Stronger premiums (40% and 80% on prices) bought the trader two
more points and were not worth what they would do to a market's sense of
proportion. Left to choose by their ship, as they do by default, the pilots
end 2% to 4% richer than before.
Nothing is saved; a contract's reward is fixed when it is posted, so one
already on a board keeps the figure it was posted at.

**Why a price is what it is (review).** A price is a good's usual price moved
by up to four things: what this kind of station makes or wants, a standing glut
or shortage of its own, the sector's season, and the pilot's own buying. The
market showed only their product, with a word (`cheap`, `dear`) for where it
fell, so a newcomer could not tell a bargain that will last from one the
season is about to take away. A commodity's own page now has one row that
names each thing moving its price and by how much, in the order the quote
applies them: `Why 48cr: usually 65cr; Industrial stations make it -28%; the
season +3%.` A thing that is not moving the price is not named, and a price
nothing is moving says so. The percentages multiply rather than add, and
their product times the usual price is the quote to within a credit
(`price_reasons`). It is the asking side: selling into a market lowers what
it pays, which the row above already shows.

**Seasons (review).** A price was its
economy's, its trait's, and whatever the pilot's own trading or the rare event
had done to it. Nothing moved that a pilot could see coming, and the trade
loop had nothing left to read once its lanes were learned. Every legal good now
has a season in each sector: a swing of 12% either way over 24 to 40 days, the
same for every station in the sector, so a lane inside a sector keeps its shape
and what changes is when a good is worth carrying and which sector to carry it
to. It starts level on day zero, so a first day is what it was. It is the same
every time for a career's seed, and it is shown: the market marks each price as
rising or falling and for how many more days (a TREND column of its own, the
first to give way on a narrow page: inside the SPREAD cell it cost a pilot with
a contract's NEED showing the whole spread at 80 columns). Contraband has no season; its price rules are its
own. Nothing is saved: the seed and the day give it (`season_factor`). Flown
through the career simulator, seasons move a career's worth by about 2%.

**The far site (review).** A galaxy had one landmark, found by chance or
on Mara's errand, and once its salvage was claimed exploration had nothing left
that was a place. The first site's record now carries a bearing to a second:
another of the four sites, never the same kind as the first, in another sector,
worth 8,000 where the first is worth 3,000. It is not there to be stumbled on --
without the bearing a pilot docking in that system finds nothing -- so the first
find is what opens the second. The bearing is said when the first is
investigated, stays on the Discovery view until it has been followed, and is a
destination in the route planner (`Site bearing (x,y)`) whether or not the
system is charted, as Mara's bearing and a workshop's are. It is deliberately
not drawn on the star map: known space would stretch to hold it. The second
site pays its salvage and gives its own record, in the place's words, and there
is an achievement for following the record there. Its system and kind come from
the seed through their own generator, as the first's do; what is saved is one
more flag (`landmark2_investigated`).

**Dockside talk (review).** A trait is found by docking, and until then
the chart says `?` for every system alike, so the only way to look for one was
to go everywhere. About one docking in three -- fewer once the neighbourhood is
known -- somebody on the dock says where one is: a system one jump out, or two
by way of a charted one, that the pilot has not docked at, and whether it has a
glut of something or is short of it. Never what: the good is still found by
going. The talk is always true, and it is written on the chart, where that
system's MARKET reads `cheap ?` or `dear ?` until the pilot has been and seen.
An uncharted system is not named; it is "the bearing at 61,16", which is what
the chart calls it. Who is talking depends on the station's economy, two voices
each (`RUMOUR_VOICES`). Which docking, which system and which voice follow from
the seed and the day, with no draw from the event RNG, and what was heard is a
flag (`rumour_<system>`), so an older build loads the save and merely forgets
the talk.

**The crew speak (review).** A specialist was a name, one line of
character on the roster, a bonus and a wage, and the whole game held about
eight hundred words of authored text. Aboard, a specialist now says one line
when something happens on a hop, in the voice the roster gives them, among the
results on the deck that follows: the gunner of a kill, the engineer of a hull
in a bad way or a tank nearly dry, the navigator of a system nobody had
charted, a market with something of its own, a dangerous harbor. Each of the
nine has their own lines (`CREW_VOICES`), two a moment so the same one does not
come round every time, and one line a hop at most. The rarer moments are
always spoken to and the common ones every second day. Which line, and whether
a common moment is spoken at all, follow from the day: the talk draws nothing
from the event RNG, so a crew changes no encounter by talking, and nothing a
pilot needs is only in a line.

**The crew speak to what the game has since given them (review).** The lines
above were written before the crew had stations in a fight, before raiders
remembered and before a wreck had a morning after. Each of the nine now has two
lines for each of these as well, in the same voices: the gunner of a called
shot that made the kill, of a raider run from and of a score settled; the
engineer of a patch that held under fire and of the ship the tug brought home;
the navigator of a slip and of the first dock in a sector the ship has never
been in. A score settled, a wreck and a new sector are always spoken to; the
stations, which a crewed ship uses in most fights, every second day like a
kill. What was done on a hop is kept on the world for the hop
(`World.hop_events`) by the rules that did it, and is not saved: a session
resumed mid-hop loses a line, never a result. After a wreck the engineer's is
the only voice -- nobody remarks on the fuel.

**Sector stories (review).** A sector was a name on the star map and a filter
on it: six of them, and nothing about one that was not true of the rest. Each
now has a story its docks tell about themselves, in three parts, written and
not generated (`SECTOR_STORIES`): the Coreward Verge still keeps a berth for a
packet from the core, the Long Dark keeps a lamp lit at every dock, the Hollow
Reach is a mine on paper with everyone in it on shift. A part is a sentence or
two and fits two rows of an 80-column deck. It is heard on docking, among the
hop's results: the first at a pilot's first station in the sector, the second
at their third, the last at their fifth -- or as many as the sector has, since
a galaxy may give a sector two stations or twelve -- one part a docking, in
order. A career begins docked in Freeport's sector, so that story starts at the
first arrival anywhere in it. They are the same six stories in every career;
where each part is heard is the galaxy's.

The whole of a sector's story is an achievement (all six is another), and a
pilot who has it knows the sector: every market there they have not yet seen
goes on the chart by reputation, `cheap ?` or `dear ?`, as dock talk would
have put it there one station at a time. Mara Venn, who "collects the
histories that shipping ledgers leave out", keeps what has been heard: `[F]
Files` in the Archive lists each sector with its line of character, the parts
heard, and how many more stations the next part wants. Flown through the
simulator for a hundred days, a trader hears about twelve of the eighteen
parts and has three sectors whole; an explorer hears seventeen and has five.
Progress is a field of the save (`tales`), absent until a first part is heard,
and a new career starts without it.

**The daily dispatch (review).** Nothing in the game was different
tomorrow: no turn limit, no calendar, and a private galaxy for every career, so
two callers had nothing to compare and neither had a reason to dial in again.
The dispatch is one order a real day, the same for every pilot on every board,
drawn from the date alone. A week's seven orders are three hauls of different
goods (`Sell 12+ Machinery in one sale at an Agricultural station`), one sale
by value, one fight, one contract and one chart, shuffled by the week's number,
so every kind comes round every week and no order is yesterday's over again.
A pilot with nothing left to chart is asked for a contract instead.

It is not accepted and it takes no contract slot. Doing what it asks that day,
in the ordinary course of play, flies it: `World.commit` compares the kills,
contracts and charted systems with what the last commit saw, and the sales
made since, and the commit that saves the action pays the reward and extends
the streak. What a career did before the session does not count, and a resumed
session cannot fly an order twice. The reward is set by rank (see the
dispatch pay note above; it was 600cr plus 400cr a rank), a tenth more for
each day of an unbroken streak up to half as much again; it is there to be
noticed, not to be a living.

**Nothing new is saved for it.** The account's record -- the day last flown,
the streak, the best streak, the count and the time -- is five integers among
the accolade counters, which already ride through retirement and which an
older build keeps where it does not know them. The save format is unchanged.
A board's score records carry the same five, so the `[J] Dispatch` page lists
who flew today's order, in the order they flew it, and the Hall of Fame's sixth
view ranks the longest runs. Two ladders of achievements count dispatches
flown and days running.

The door reads the calendar only for the date, on the node's own clock
(`set_node_calendar`), and only where the executable has bound one
(`World.dispatch_clock`). A domain-only world has no dispatch, and the suite's
launched doors run with `DOOR_DISPATCH=0`, so no other test depends on the day
it runs. A SysOp can set the same switch; `DOOR_DISPATCH=2026-11-22` pins the
day, which the gallery does so its panels compare. On the deck the order is
one row with no rule, under the gauges: what it asks and what it pays while it
is open, the streak once it is flown. That row is paid for with a row of
window, which leaves nine of ten at 80x24.

**The wire (review).** A board's pilots could not see each other except
as rows in the Hall, and only NetBBS with game events on said anything aloud.
The wire is what the pilots of one board have lately done, one line of it on
the deck: a promotion, a silver or gold achievement, a retirement, a lost ship,
a dispatch run at three days and at every seventh. A bronze achievement is not
news, and neither is anything a career catches up on at its first launch on a
new build -- the wire goes live after the launch tick, as NetBBS's game events
do (#25).

There is no shared file. Each pilot's last six events are kept in that pilot's
own score record and written only by their own session, under their own
session lock, by the save that follows the event; a write that fails keeps
them for the next. A reader merges every record it can read, newest first. An
event is a predicate that reads after a callsign (`reached Merchant Captain`),
at most sixty characters, of a known kind, and both it and the callsign are
sanitized before they are styled: a score record is a file anyone could have
edited. Score records are a projection, so a lost one loses a pilot's wire and
nothing else.

The deck has one row from outside the ship, not two. While today's order is
open the row is the order, because that is the one a pilot can act on; once it
is flown the row is the newest thing another pilot did in the last fourteen
days -- a pilot's own news is not news to them -- and with nothing recent it
stays the streak. A board with the dispatch switched off gives the wire the
row whenever there is news. The deck is drawn after every action, so the board
is read at most once a minute. The Dispatch page lists the last eight events
with their dates on the node's calendar; dates and not ages, so a panel drawn
tomorrow is the same panel.

Economy safeguards (issue #310): Blackwake standing from trade follows each new
250-credit high-water milestone in cumulative contraband sales minus purchases
and new futures outlay/refunds. The step is 250 because the non-Haven demand
pool is capped at 48 units, so a wider step made trade alone need about a
hundred round trips to reach the Cartel. Buying and same-station recycling do
not grant standing; splitting transactions cannot reset milestones. Existing
standing is retained and the new ledger starts at zero for old careers (old
cargo has no recorded acquisition cost). Because the saved counter is standing
already granted rather than progress, each career records the step it was
awarded under and loading re-expresses the count in the current step; a career
that earned two points per 500 credits loads as four points per 250, so
changing the step never mints retroactive standing. Combat/faction rewards
remain separate.

The trading ledger records cargo acquisition costs from this version onward.
Market purchases and collected futures carry their actual paid cost, including
brokerage; older cargo has unknown cost and is never assigned a fabricated basis.
Disposals consume older unknown cargo first, then recorded purchase lots in order.
Partial lots retain integer cost remainders so disposing of a complete lot always
accounts for its exact cost. Market sales and delivery contracts show separate
realized margins for costed cargo and receipts whose acquisition cost is unknown.
Mixed delivery payments are allocated by quantity; these are trading margins,
not total career profit. Lost cargo basis, cancelled-order fees, actual fuel
purchases and paid crew wages are reported separately. Unrecorded historical
activity, repairs, fines, hire costs and other career income are excluded.
The ledger resets with a new career, checkpoints with each affected action and
is read-only when viewed.

Docked checkpoints remember visible local buy/sell quotes with their observation
day; browsing never refreshes remote data. Earlier discoveries have no inferred
price history. Trader data-burst encounters also retain the actual quote they
reveal, checkpointed with the encounter result without changing RNG call order.
Each commodity keeps its last observed quote, including contraband
previously carried through a station that does not openly sell it. The ledger's
route estimator compares a new purchase or existing hold cargo with a remembered
destination sale quote. It displays the route, quote age, acquisition basis,
replacement fuel at 6 credits/unit, crew wages, cash shortfall and estimated
margin. Unknown acquisition costs suppress a total-profit claim. Refuelling is
budgeted at intermediate stations where necessary; a leg exceeding tank capacity
is infeasible. Unknown intermediate systems retain unknown names/threats. Prices,
encounters, detours, repairs, other income and contract deliveries can change the
outcome; estimates are advisory and never buy cargo or launch travel.

Route parameters use an explicit draft editor: destination, commodity, quantity
and cargo source are edited together, then applied to the read-only estimate.
Rejected combinations retain the draft; Back discards edits. Applying a route
draft never purchases cargo, launches travel or writes a career. The standalone
door implements this synchronous editor contract locally, because the host's
async resource editor requires Session and DatabaseLane objects unavailable in
the subprocess. Remembered station IDs must belong to the saved chart; inconsistent
observations are rejected at the recovery boundary before names are rendered.


Spot-market depth (issue #310): each pilot's station markets have finite stock
and buying demand. A station carries up to 96 units of each locally produced
commodity and 48 of other goods; it buys up to 96 units of each locally demanded
commodity and 48 of other goods. Each pool replenishes by 6 or 3 units per game
day respectively, capped at its maximum. Only jumps advance that clock; browsing,
restarting and splitting trades do not replenish either pool. Sales add goods to
stock up to its ceiling, but buying does not restore the station's spent buying
demand. Existing price drift, spread and economy-event rules still apply.

Limits are per career, matching the single-player economy. Old careers begin
with full pools; no historical transactions are reconstructed. State is additive,
bounded to the existing galaxy and commodities, and computed without new RNG
calls. Read-only quotes do not create or advance records. Spot purchases and
sales validate limits before changing credits, cargo, accounting or prices, and
persist pool changes with the completed trade. Local quotes show stock, demand
and daily replenishment. Remembered quantities are timestamped observations,
never live remote availability; a route cannot promise sale of a load exceeding
observed demand. First Flight must quote immediately available procurement.

(The futures exchange was removed in the review; see "The futures exchange is closed". This paragraph is how it worked.)
Futures remain separately scheduled wholesale consignments with their existing
fee, term, issuing-station pickup and hold-space requirements. A new order
reserves its quantity from the issuing station's spot stock pool at signing and
applies the ordinary purchase price nudge (issue #401): an order larger than the
available stock is rejected before any change, cancellation returns the
reservation to that station's pool bounded by its ceiling, and settlement does
not consume stock again. Orders signed before this rule carry no reservation and
keep their terms, as do legacy remote-delivery orders. Unloading collected goods
still uses the destination's buying demand. Contract deliveries consume their
contracted cargo independently of spot demand.

(Economy events were removed in the review; see "Economy events are folded into seasons". This paragraph is how they worked.)
New economy events affect a bounded region: an anchor station plus up to two
same-economy stations within two jumps. A deterministic selection from the
existing seed/day/event terms chooses the region without RNG calls or changes to
galaxy generation. The event-creation function retains its existing draw sequence;
later gameplay can differ because the affected market state changes. An absent
selected industry falls back to the current station economy and its first listed
trade commodity, retaining that event's original draw count and duration. Existing saved events without
regional IDs retain their original economy-wide scope until they finish. Price
levels, event frequency and duration keep their existing rules; stock/demand
pools do not refill merely because a price event starts or is viewed.

The ledger's Opportunities screen combines public regional news with up to six
ranked outbound spot-trade candidates derived from the pilot's remembered prices.
News gives named affected stations, coordinates, hops, remaining time and an
explicit unknown-danger label where appropriate; this public bulletin does not
chart stations or create market observations. A boom suggests bringing that
commodity; a crash suggests investigating cheaper procurement. These are leads,
not promises of available stock or profitable resale.

Trade candidates use current local stock/price/hold space, remembered destination
demand when available, fuel and wages, and a cash budget sufficient to reach the
sale. They exclude infeasible routes and loads consumed by active deliveries,
rank positive estimated margins per outbound jump, and open the existing route
estimate/draft without buying or travelling. Quote age, unobserved buying capacity,
legality and excluded return travel remain visible; no live remote prices are
queried. The board is read-only and paginated. Human play remains necessary to
validate whether these opportunities encourage satisfying route variety.

The market itself connects the same records to the commodity in front of the
pilot (issues #36, #37). A NEED column, shown only while a contract needs cargo,
counts what live deliveries still require after the cargo aboard; a line under
the table names their destinations. Expired contracts need nothing. A PRICE
MEMORY table lists up to five remembered quotes from other stations, one per
commodity: a better sale for spare cargo aboard first, then a cheaper purchase
of what a contract needs, then a sale above this station's buy price, each group
best first. Cargo a delivery is waiting for is never offered for sale. Each row
gives the station, its jump count and the quote's age. Nothing is derived beyond
quotes the pilot saw docked, and nothing is stored.

The ship's computer also keeps track of what the pilot has promised (issue #41):
- **Contract cargo:** a contract's pages count only the cargo aboard that other
  live deliveries of the same goods do not already claim, and they say how much
  is promised elsewhere. Claims follow the order deliveries are served, which is
  the order they were accepted, so an offer is owed what every accepted delivery
  leaves. Its procurement and hold checks follow from that.
- **Due here:** the deck alerts when a delivery is due at this station and the
  hold is short, with the shortfall and this market's stock.
- **Futures:** removed with the exchange. Each matured order had its own alert.
- **Selling promised cargo:** the sell prompt splits the cargo aboard into
  promised and spare. Selling into a promise asks first, naming the
  destinations that cargo is promised to.

Quantity prompts say what Return does. Refuelling takes the most that fits and
is affordable, a repair offer accepts on Return, and a purchase buys what the
contracts still need, capped by hold, credits and stock. Without such a need,
Return still cancels a purchase, so a slip never fills the hold. Escape always
cancels.

The engineer costs 200 credits to hire and 2 per jump. Fuel savings follow the
paid-service progression defined above; one-unit jumps cannot benefit, and
hiring does not refund old hire costs. Because most adjacent jumps cost one unit,
fuel alone was worth under a credit per jump (issue #409), so the engineer also
cuts yard repairs from 4 credits per hull point to 3 (Recruit and Seasoned) and
2 (Veteran and Ace); the yard and crew screens show the current rate.

(The futures exchange was removed in the review; see "The futures exchange is closed". This paragraph is how it worked.)
New futures orders lock goods for pickup at their issuing station after maturity.
Up to eight orders may be active; insufficient hold space leaves a ready order
waiting. Orders can be cancelled remotely for their recorded goods principal;
the 8% brokerage fee (rounded up per unit, at least one credit) is never refunded.
Splitting orders cannot reduce that per-unit fee. Purchase screens show quantity,
term, pickup station, principal, fee and the station stock remaining after the
order before signing, with Back writing nothing.
Mature goods settle on arrival or station entry before mission completion checks.
Every saved order carries its pickup and principal metadata; a document without
it is refused with the rest of its schema-1 career rather than settled early
under terms its pilot did not agree to.

Voidrunner permits one active session per pilot within a save directory. A
nonblocking OS file lock is held from before loading through the final checkpoint;
a second launch reports that the career is already in use and changes no career
or score. Process exit, including forced termination, releases the lock. Distinct
pilots may play concurrently. Lock files remain in place and must not be deleted
while the service is running. This requires a local filesystem with working OS
locks and atomic replacement; cross-host shared directories are not supported.

The resolved save directory is the installation namespace, and it belongs to
one node: `<db path>.doors/voidrunner/`, beside War Dialer's world, unless the
SysOp sets `VOIDRUNNER_SAVE_DIR`. The node resolves it and passes it to every
launch as an absolute path; the door's own `~/.netbbs/voidrunner_saves` fallback
is for standalone play only. That home-directory path was the node default until
issue #648, and it made every node one OS account ran share careers by user id.
On its first start after the change, a node with no override whose own record
names the legacy directory copies it into its own under the legacy directory's
maintenance gate, staged and renamed into place whole. The record is the evidence
the careers are this node's: a brand-new node under the same account has none, and
never adopts careers another node left there, since user ids do not transfer. A
target that already holds careers is never overwritten. It copies rather than moves, because a second node
under the same account may still be reading it; each node then owns its copy. A
busy or unreadable legacy directory is left alone and the node keeps using it
until a later start copies it. Changing a node's display name does not change
career identity. See the door guide for the upgrade and override steps.

Hall of Fame records are retained independently at `scores/<user_id>.json`; only
the displayed ranking is limited to 20. A `leaderboard.json` from before those
records is imported into `scores/` once per save directory, under the maintenance
gate, and the old file is retained but no longer read at runtime. The import
belongs to the launch rather than to a career: a node whose only returning caller
holds a refused schema-1 save still imports its rankings, which is exactly when
they matter most. Scores outlive careers, so they survive the schema-2 cutoff
even though careers do not. Updates replace only that pilot's file using a flushed
private temporary file. The career save also retains the credit high-water mark
across retirement and temporary score-write failures, allowing a later checkpoint
to repair its score. The career save is authoritative for live gameplay state and
per-career achievements. The compatibility import of validated lifetime wealth
and retirement maxima described above is the sole exception: these retained totals
can raise the save's historical floors, and the retirement count affects a later
New Game+ starting bonus. Other score fields never replace current gameplay or
invent missing dossiers. Score writes remain optional projections; failure does
not erase totals already retained in the career save. Historical records already
discarded by older top-20 storage cannot be reconstructed. Node backup coverage and explicit external-directory restore
are specified in section 13.4 and the door guide.
