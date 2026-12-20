# Minds and offers <Badge type="info" text="mywant" />

Characters on the board can have a **mind**: the model that answers for them.
They also **offer** things: the robot after it tells some news, a character
someone stays beside, a want someone stands on. Both run through one interface
each, so every model is asked the same way and every offer goes the same road.

The rule underneath both: **rules and the wants decide what may be offered; the
speaker's mind only chooses which one to say now, and how.** A yes is always
done by the server.

## The road an offer takes

<figure class="flow-fig">
<svg class="flow" viewBox="0 0 1000 560" role="img" aria-label="From four triggers the rules make candidates, the wants gate them, and one request goes to the speaker&#39;s mind; the server reads its reply, says it, and on a yes does it.">
<defs>
<marker id="ar" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker>
<marker id="arm" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="var(--vp-c-brand-1)"/></marker>
</defs>
<text x="20" y="24" font-size="12" fill="var(--vp-c-text-2)">Trigger (who offers)</text>
<g font-size="13">
<rect x="20" y="40" width="180" height="52" rx="8" fill="var(--vp-c-bg)" stroke="var(--vp-c-divider)"/>
<text x="32" y="62" font-family="var(--vp-font-family-mono)" font-size="12" fill="var(--vp-c-text-2)">news</text>
<text x="32" y="82">after news (robot)</text>
<rect x="20" y="104" width="180" height="52" rx="8" fill="var(--vp-c-bg)" stroke="var(--vp-c-divider)"/>
<text x="32" y="126" font-family="var(--vp-font-family-mono)" font-size="12" fill="var(--vp-c-text-2)">chat_open</text>
<text x="32" y="146">chat opened (robot)</text>
<rect x="20" y="168" width="180" height="52" rx="8" fill="var(--vp-c-bg)" stroke="var(--vp-c-divider)"/>
<text x="32" y="190" font-family="var(--vp-font-family-mono)" font-size="12" fill="var(--vp-c-text-2)">beside</text>
<text x="32" y="210">8 s beside (a minded character)</text>
<rect x="20" y="232" width="180" height="52" rx="8" fill="var(--vp-c-bg)" stroke="var(--vp-c-divider)"/>
<text x="32" y="254" font-family="var(--vp-font-family-mono)" font-size="12" fill="var(--vp-c-text-2)">stay</text>
<text x="32" y="274">8 s on a want (the want)</text>
</g>
<g stroke="currentColor" stroke-width="1.3" fill="none">
<path d="M200 66 H222 V120 H244" marker-end="url(#ar)"/>
<path d="M200 130 H222"/>
<path d="M200 194 H222 V130"/>
<path d="M200 258 H222 V194"/>
</g>
<rect x="246" y="40" width="200" height="150" rx="8" fill="var(--vp-c-warning-soft)" stroke="var(--vp-c-warning-1)" stroke-width="1.5"/>
<text x="260" y="64" font-size="14" font-weight="700">Candidates (rules)</text>
<g font-size="12.5">
<text x="260" y="90">· bonds: usual next, asked often,</text>
<text x="272" y="108">asked again, heard</text>
<text x="260" y="130">· the want's capabilities</text>
<text x="260" y="152">· the usual places</text>
<text x="260" y="174" fill="var(--vp-c-text-2)">candidate = want × capability × why</text>
</g>
<line x1="346" y1="190" x2="346" y2="222" stroke="currentColor" stroke-width="1.3" marker-end="url(#ar)"/>
<text x="354" y="211" font-size="11.5" fill="var(--vp-c-text-2)">gate</text>
<rect x="246" y="226" width="200" height="98" rx="8" fill="var(--vp-c-warning-soft)" stroke="var(--vp-c-warning-1)" stroke-width="1.5"/>
<text x="260" y="250" font-size="14" font-weight="700">Does the want allow it</text>
<g font-size="12.5">
<text x="260" y="274"><tspan font-family="var(--vp-font-family-mono)" font-size="12">spec.answer</tspan>: visitor for</text>
<text x="272" y="292">the want itself, else want</text>
<text x="260" y="314"><tspan font-family="var(--vp-font-family-mono)" font-size="12">suggest.if</tspan> holds now</text>
</g>
<path d="M446 275 H478 V196 H500" fill="none" stroke="currentColor" stroke-width="1.3" marker-end="url(#ar)"/>
<text x="452" y="268" font-size="11.5" fill="var(--vp-c-text-2)">kept</text>
<rect x="502" y="120" width="200" height="152" rx="8" fill="var(--vp-c-tip-soft)" stroke="var(--vp-c-tip-1)" stroke-width="1.5"/>
<text x="516" y="144" font-size="14" font-weight="700">One request</text>
<g font-size="12.5">
<text x="516" y="168">trigger · speaker · person</text>
<text x="516" y="188">situation now</text>
<text x="516" y="208">candidates 1–6 (what + why)</text>
<text x="516" y="228">reply: "n: words" / なし</text>
<text x="516" y="256" font-family="var(--vp-font-family-mono)" font-size="11.5" fill="var(--vp-c-text-2)">offerPrompt (same for every model)</text>
</g>
<path d="M702 170 H752" fill="none" stroke="var(--vp-c-brand-1)" stroke-width="1.8" marker-end="url(#arm)"/>
<text x="708" y="162" font-size="11.5" fill="var(--vp-c-brand-1)">ask</text>
<rect x="756" y="40" width="226" height="226" rx="10" fill="var(--vp-c-brand-soft)" stroke="var(--vp-c-brand-1)" stroke-width="2"/>
<text x="770" y="64" font-size="14" font-weight="700">The speaker's mind</text>
<g font-size="12.5">
<text x="770" y="92" font-weight="500">robot</text>
<text x="782" y="112" font-family="var(--vp-font-family-mono)" font-size="11.5">mind_apple_fm</text>
<text x="782" y="130" fill="var(--vp-c-text-2)" font-size="11.5">(default; or the robot character's)</text>
<text x="770" y="160" font-weight="500">a character with a mind</text>
<text x="782" y="180" font-family="var(--vp-font-family-mono)" font-size="11.5">mind_claude_code</text>
<text x="782" y="198" font-family="var(--vp-font-family-mono)" font-size="11.5">mind_apple_fm</text>
<text x="782" y="216" font-family="var(--vp-font-family-mono)" font-size="11.5">mind_ollama</text>
<text x="770" y="248" fill="var(--vp-c-text-2)" font-size="11.5">one interface: words in → words out</text>
</g>
<rect x="756" y="282" width="226" height="44" rx="8" fill="var(--vp-c-bg)" stroke="var(--vp-c-divider)" stroke-dasharray="5 4"/>
<text x="770" y="302" font-size="12.5">a want has no mind:</text>
<text x="770" y="319" font-size="12.5">Apple FM asked directly</text>
<path d="M869 326 V372 H704" fill="none" stroke="var(--vp-c-brand-1)" stroke-width="1.8" marker-end="url(#arm)"/>
<text x="728" y="364" font-size="11.5" fill="var(--vp-c-brand-1)">"2: check the weather?" / なし</text>
<rect x="502" y="346" width="200" height="104" rx="8" fill="var(--vp-c-tip-soft)" stroke="var(--vp-c-tip-1)" stroke-width="1.5"/>
<text x="516" y="370" font-size="14" font-weight="700">Read the reply</text>
<g font-size="12.5">
<text x="516" y="394">only "n: words" lines</text>
<text x="516" y="414">numbers not in it: dropped</text>
<text x="516" y="434">none / unreadable → first</text>
</g>
<path d="M502 398 H446" fill="none" stroke="currentColor" stroke-width="1.3" marker-end="url(#ar)"/>
<text x="454" y="390" font-size="11.5" fill="var(--vp-c-text-2)">chosen</text>
<rect x="246" y="372" width="198" height="54" rx="8" fill="var(--vp-c-tip-soft)" stroke="var(--vp-c-tip-1)" stroke-width="1.5"/>
<text x="260" y="394" font-size="13" font-weight="500">Say it</text>
<text x="260" y="414" font-size="12" fill="var(--vp-c-text-2)">over its head and in chat, yes / no</text>
<path d="M345 426 V470" fill="none" stroke="currentColor" stroke-width="1.3" marker-end="url(#ar)"/>
<text x="353" y="452" font-size="11.5" fill="var(--vp-c-text-2)">yes</text>
<rect x="246" y="474" width="198" height="62" rx="8" fill="var(--vp-c-tip-soft)" stroke="var(--vp-c-tip-1)" stroke-width="1.5"/>
<text x="260" y="498" font-size="13" font-weight="500">The server does it</text>
<text x="260" y="518" font-size="12" fill="var(--vp-c-text-2)">its run: restart, capability, guide</text>
<path d="M246 400 H120 V500 H246" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4"/>
<text x="40" y="452" font-size="11.5" fill="var(--vp-c-text-2)">no / no reply</text>
<text x="40" y="470" font-size="11.5" fill="var(--vp-c-text-2)">→ recorded only</text>
</svg>
<figcaption>The mind chooses among what is left and words it. What is a candidate, and what a yes does, is decided before it is asked.</figcaption>
</figure>

### Triggers

| Trigger | When | Who offers | Picks |
|---|---|---|---|
| `news` | right after the robot tells news | the robot | 1 |
| `chat_open` | its chat is opened | the robot | up to 6 (the chat's pills) |
| `beside` | a person stays next to a character for 8 s, once a meeting | a character with a mind | 1 |
| `stay` | a person stands on a want for 8 s | that want | 1 |

Offers are never mixed into a conversation. What is said to a mind is answered
as a conversation; offers only come in through these triggers.

### Candidates and gates

Candidates are made by rules, never by a model:

- **bonds** (`engine/server/robot_bond_offer.go`), from the person's story with
  the wants: the want they usually go on to next, what they ask often at this
  time of day, what they asked again and is not answered yet, and what a want
  told the one offering that the person has not seen;
- the want's own **capabilities**;
- the person's usual **places** for this time of day.

Each candidate is a want, a capability and a reason. Before a model sees it, it
must pass the same gates in the same order (`gateOffers`):

1. the want's `spec.answer` lets it answer the one offering: `visitor` when the
   want offers itself, `want` when the robot or a character does;
2. if the capability says when to offer (`suggest`), that condition holds now.

### One request, one reply

Every model gets the same prompt (`offerPrompt` in `engine/server/offer_model.go`):

```text
あなたは<speaker>。<person>に勧めるか決めます。
きっかけ: <trigger>
いま: <situation>
候補:
1. <what it does, and why it is a candidate>
2. …
答え方: 勧めるものを1行に1つ「番号: 一言」（一言は30字以内の問いかけ）、最大<n>つ。勧めるものがなければ「なし」とだけ。
```

And every reply is read the same way (`parseOfferPicks`):

- lines of `n: words` are picks, up to the maximum;
- `なし` is no offer at all;
- words that carry a number the candidate does not hold are not taken;
- no answer, or nothing readable, falls back to the first candidates in their
  own plain words. That fallback is the same for every model.

The chosen words are said over the speaker's head and in its chat, with yes /
no beside them. On a yes the server runs the candidate.

## One interface for every mind

<figure class="flow-fig">
<svg class="flow" viewBox="0 0 1000 340" role="img" aria-label="A person&#39;s message and a question of the board&#39;s both go through one Mind.Turn to Claude Code, Apple FM or Ollama; a conversation&#39;s answer is said as the character, a question&#39;s answer goes back to the server.">
<defs>
<marker id="ar2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="currentColor"/></marker>
<marker id="arm2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 z" fill="var(--vp-c-brand-1)"/></marker>
</defs>
<text x="20" y="24" font-size="12" fill="var(--vp-c-text-2)">Ways in</text>
<rect x="20" y="40" width="220" height="64" rx="8" fill="var(--vp-c-bg)" stroke="var(--vp-c-divider)"/>
<text x="34" y="64" font-size="13" font-weight="500">A person's message</text>
<text x="34" y="86" font-size="12" fill="var(--vp-c-text-2)">the newest, handed over once</text>
<rect x="20" y="150" width="220" height="64" rx="8" fill="var(--vp-c-bg)" stroke="var(--vp-c-divider)"/>
<text x="34" y="174" font-size="13" font-weight="500">A question of the board's (an offer)</text>
<text x="34" y="196" font-size="11.5" fill="var(--vp-c-text-2)" font-family="var(--vp-font-family-mono)">MindReply / MindReplyBy</text>
<path d="M240 72 H290 V128 H332" fill="none" stroke="currentColor" stroke-width="1.3" marker-end="url(#ar2)"/>
<path d="M240 182 H290 V140 H332" fill="none" stroke="currentColor" stroke-width="1.3" marker-end="url(#ar2)"/>
<rect x="336" y="82" width="250" height="104" rx="10" fill="var(--vp-c-brand-soft)" stroke="var(--vp-c-brand-1)" stroke-width="2"/>
<text x="350" y="108" font-size="14" font-weight="700" font-family="var(--vp-font-family-mono)">Mind.Turn</text>
<text x="350" y="132" font-size="12.5">words in → words out</text>
<text x="350" y="152" font-size="12" fill="var(--vp-c-text-2)">one turn at a time; none while busy</text>
<text x="350" y="170" font-size="12" fill="var(--vp-c-text-2)">なし = nothing to say</text>
<g stroke="var(--vp-c-brand-1)" stroke-width="1.6" fill="none">
<path d="M586 110 H620 V56 H662" marker-end="url(#arm2)"/>
<path d="M620 110 V134 H662" marker-end="url(#arm2)"/>
<path d="M620 134 V212 H662" marker-end="url(#arm2)"/>
</g>
<g font-size="12.5">
<rect x="666" y="28" width="314" height="58" rx="8" fill="var(--vp-c-bg)" stroke="var(--vp-c-divider)"/>
<text x="680" y="50" font-family="var(--vp-font-family-mono)" font-size="12.5" font-weight="500">mind_claude_code</text>
<text x="680" y="72" fill="var(--vp-c-text-2)" font-size="12">an ACP session; may walk and change (asks leave)</text>
<rect x="666" y="106" width="314" height="58" rx="8" fill="var(--vp-c-bg)" stroke="var(--vp-c-divider)"/>
<text x="680" y="128" font-family="var(--vp-font-family-mono)" font-size="12.5" font-weight="500">mind_apple_fm</text>
<text x="680" y="150" fill="var(--vp-c-text-2)" font-size="12">this Mac's or a device's model; only answers</text>
<rect x="666" y="184" width="314" height="58" rx="8" fill="var(--vp-c-bg)" stroke="var(--vp-c-divider)"/>
<text x="680" y="206" font-family="var(--vp-font-family-mono)" font-size="12.5" font-weight="500">mind_ollama</text>
<text x="680" y="228" fill="var(--vp-c-text-2)" font-size="12">/api/chat, model=gemma4:12b…; only answers</text>
</g>
<path d="M400 186 V262 H240" fill="none" stroke="currentColor" stroke-width="1.3" marker-end="url(#ar2)"/>
<text x="250" y="254" font-size="11.5" fill="var(--vp-c-text-2)">a conversation's answer</text>
<rect x="20" y="240" width="220" height="64" rx="8" fill="var(--vp-c-tip-soft)" stroke="var(--vp-c-tip-1)" stroke-width="1.5"/>
<text x="34" y="264" font-size="13" font-weight="500">Said as the character</text>
<text x="34" y="286" font-size="12" fill="var(--vp-c-text-2)">in chat and over its head (not なし)</text>
<path d="M520 186 V292 H586" fill="none" stroke="currentColor" stroke-width="1.3" marker-end="url(#ar2)"/>
<text x="528" y="254" font-size="11.5" fill="var(--vp-c-text-2)">a question's answer</text>
<rect x="590" y="266" width="220" height="56" rx="8" fill="var(--vp-c-tip-soft)" stroke="var(--vp-c-tip-1)" stroke-width="1.5"/>
<text x="604" y="290" font-size="13" font-weight="500">Given back to the server</text>
<text x="604" y="310" font-size="12" fill="var(--vp-c-text-2)">not said; to "Read the reply"</text>
</svg>
<figcaption>Only the three implementations on the right differ. Claude Code may act with tools in a conversation, but to a question of the board's it only answers.</figcaption>
</figure>

A mind is a capability labelled `mind` (its protocol is the label's value),
which a character's chat want requires when the character is made with it.
Everything a mind does lives in `engine/types/mind.go`:

```go
// Mind answers for a character, one turn at a time.
type Mind interface {
	// Turn is one turn of character self's mind, in its mouth: its answer
	// (MindQuiet for nothing to say; "" when it failed).
	Turn(mouth *Want, self string, turn MindTurn) string
}

type MindTurn struct {
	Text string // the message (with who said it), or a question of the board's
	Chat bool   // a conversation, or a question to answer as it says
}
```

What is shared, so no mind writes it again:

- the newest message said to the character is handed over once, one turn at a
  time, and never while it is busy;
- its answer is said in the character's name (chat and bubble); `なし` is said
  as nothing;
- `MindReply` / `MindReplyBy` give it a turn nobody asked for (an offer) and
  give its answer back to the caller instead of saying it.

### The minds there are

| Mind | Protocol | What it is | Can act |
|---|---|---|---|
| `mind_claude_code` | `acp` | Claude Code through its ACP adapter, one session per conversation | yes, with the board's `i` commands, asking leave first |
| `mind_apple_fm` | `fm` | Apple FM: this Mac's fmtool, or a device's model | no, it only answers |
| `mind_ollama` | `ollama` | a model an Ollama serves (`/api/chat`) | no, it only answers |

The two that only answer share one preamble and one reading of the
conversation so far (`engine/types/agent_mind_plain.go`); each differs only in
how it is asked.

```sh
mywant characters minds
mywant characters create --name gem --mind mind_ollama --param model=gemma4:12b
mywant characters offers gem --for Hero   # what it may offer Hero now
```

### The robot's mind

The robot has a mind too, for its offers: `mind_apple_fm` unless the `robot`
character names another. The robot has no separate chat want: its own `robot`
want is its chat window and its mouth, so that is the mouth its mind answers
in. A conversation with the robot still runs as before; only its offers go
through its mind. A want has no mind, so a want's offer asks Apple FM directly.

## Adding a mind

A mind is one `Turn` and one registration. A model that only answers can reuse
the plain mind and supply how it is asked:

```go
func init() {
	RegisterWithInit(func() {
		RegisterMind("mind_my_model", "My model: answers as the character", "mymodel",
			plainMind{ask: askMyModel})
	})
}

// askMyModel gets the turn as lines (system / user / assistant) and returns
// the model's words.
func askMyModel(ctx context.Context, self string, lines []plainLine) (string, error) {
	// call the model here
}
```

An agent that keeps a session and acts (another ACP agent such as Codex or
Gemini CLI) is one more `acpMind` with its command. Once registered it appears
in `mywant characters minds`, characters can be made with it, and it offers
through the same road as every other mind.

## What is never given to a model

- what is kept of a bond (`want-contexts`): rules decide it;
- what is a candidate, and whether a want allows it;
- what a yes does: the candidate's own run, done by the server;
- Laya: it weighs, but it does not word, and an offer is both.

<style>
.flow-fig { margin: 1.5rem 0; overflow-x: auto; }
.flow-fig svg.flow { display: block; width: 100%; min-width: 860px; height: auto; color: var(--vp-c-text-1); font-family: var(--vp-font-family-base); }
.flow-fig figcaption { color: var(--vp-c-text-2); font-size: 0.9rem; margin-top: 0.5rem; }
</style>
