# Amelia Human Error Patterns — combined report Dec 21, 2026
Sources: Myriad main chat (3,639 typed, 484 voice utterances, Nov 18-Dec 21), Claude Come on, Pal! partial (~60 typed/20 spoken), Claude Moleving In (~390 typed 6,000 words / ~230 spoken 16,000 words, pasted reviews excluded, modality guessed except voice call).

## Headline
Typed errors corrupt the letters; verbal errors corrupt the words. Typos almost never change meaning or what the AI does. Meaning-changing risks: voice-to-text real-word swaps, unclear references, buried final decisions.

## Typed, most common first
1. Punctuation/caps optional: 86% no terminal punctuation, 46% lowercase start, 8% lowercase i. No trouble caused.
2. Missing apostrophes ~130 in Moleving sample, 9 in 10: lets 33, its=it's 18, dont 15, were=we're 13, thats 10. Myriad: 10% messages.
3. Letter transpositions ~65: teh, hte, hosue, qucik, taht, amkes. Function words rhe 28, teh 12, fhe 6 in Myriad corpus; the wrong ~1 in 11.
4. Nearby key ~50: rhe, loke, soubd, start eith.
5. Dropped letters ~30: differnt, posible, texures, suggestio, utlization.
6. Word mix-ups: then=than, suppose to=supposed to, its/it's.
7. Slipped spaces: lik ea, v erbal, joined ontop/everytime/alot.
Fragments 20% both modes; long unpunctuated streams in typed design dumps.

## Spoken, most common first
1. Misheard real words ~40 Moleving: Tator=Tater all 11, scent garden=send/sent/Sun/listen garden, anthill=animal Hello, his fur texture=us for a texture. Myriad: Aunt Colony=ant colony, Seifdom=Scythe, lollipolly=roly-poly, Diginon, Tomagotchi, sewing=sowing, fuel=feel.
2. Run-ons, little punctuation, request boundaries blur.
3. Padding: really 111, I think 96, kind of/sort of 77 — firm decisions sound like maybes.
4. Changing mind partway, final decision buried; self-corrections no wait/I mean. Second version is instruction.
5. Literal punctuation period/comma/question mark; fillers like/yeah/so.
6. Unclear references cause real confusion: "the third one's not quite there" without naming images. Naming the thing helps most.

## Tyson filter rules
- Local instant fixes: transposition/nearby-key dictionary, apostrophes, lowercase i, then/than comparative, suppose to.
- Dictation dictionary: Tator, scent garden, anthill, Moleving, glowworm, chrysalis, cloaks terms.
- Flag vague references (third one, that thing) and ask to name it.
- Flag padding around decisions; suggest recap line at end of long dictated notes.
- Strip literal punctuation words. Never change meaning silently on ambiguous verbal swaps; show choices.
- Work text never leaves machine.
