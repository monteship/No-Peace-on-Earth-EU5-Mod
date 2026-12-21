# No Peace on Earth: Valence event chain (draft)

Dec 21, 2026 · @Misha · companion to `mod-design.md` (Phase 2)

## About this draft

Ten events carry Jeanne d'Arc from her birth in 1412 to the fall of Avignon in 1429 and her fate in 1431. They are written to sit on the France yearly pulse that `mod-design.md` already scripts, so most of them reuse effects that exist and add text around them.

**Fixed by canon** (the [Yersinia Rex](https://www.trenchcrusade.com/lore/hegemon-of-the-grail/) and [Missionaries of the Black Grail](https://www.trenchcrusade.com/lore/missionaries-of-the-black-grail/) annals, read Dec 21, 2026):

- Yersinia Rex is a Hegemon: an armoured titan about a hundred feet tall, crowned by a swarm of Beelzebub's winged children. Only two Hegemons have ever risen.
- In 1429 the Living Saint Jeanne d'Arc destroys it at Valence, the last great battle of the Corpse Wars, which lasted sixty-six years. France, the Holy Roman Empire and the Crown of England fight together.
- After the battle Beelzebub curses his surviving servants, casts them out of the Order of the Fly and condemns them to wander the earth mourning their Hegemon.
- The priests and heralds of Ekron break out south with their guards. The exhausted victors do not pursue, which canon calls a costly mistake.
- Cultists open Avignon's gates at night. The city's cardinal, passed over for the papal throne, leads the betrayal, makes a cathedral of Beelzebub in the palace and declares himself Antipope. His name has been erased from the records. The Faithful contain the city and do not retake it.

**Invented** and marked *(invented)* on each event: her childhood, the voices, Chinon, Orléans, how the Hegemon reached the Rhône, how the truce is offered, every number, and everything about her after 1429.

The repo spells her Jeanne d'Arc; the Missionaries annal spells her Jehanne. This draft keeps Jeanne. All prose here is original; none of it is taken from the rulebook or the site.

The 1.1 [Digital Rulebook](https://www.trenchcrusade.com/app/uploads/2026/12/Trench-Crusade-Digital-Rulebook.pdf) came out this month. Its timeline did not come through in the PDF's text, so the 1429 facts above rest on the two annals and the design doc's October check.

## The chain at a glance

Six of the ten events wrap steps the design doc already scripts; four are new. All use the namespace `npoe_valence`.

| Event | Title | When | Who sees it | Hooks onto | Lore |
| --- | --- | --- | --- | --- | --- |
| `npoe_valence.1` | A Child of the Marches | 1412 | France | Existing 1412 birth at Vaucouleurs, Heaven's Protection to 1431 | *(invented)* |
| `npoe_valence.2` | The Voices in the Orchard | Early 1428 | France | New, before the Maid step | *(invented)* |
| `npoe_valence.3` | The Audience at Chinon | 1428, 30 days after .2 | France | New | *(invented)* |
| `npoe_valence.4` | The Maid of Orléans | 1428 | France | Existing Maid step: Living Saint, Sanctified Army, host at Orléans | Living Saint canon; Orléans *(invented)* |
| `npoe_valence.5` | The Hegemon Walks West | 1428 | France | Existing breakout at Valence | Staging *(invented)* |
| `npoe_valence.6` | A Truce Under Heaven | Early 1429 | England, the Emperor | Existing Grail truce | Joint host canon; the letter *(invented)* |
| `npoe_valence.7` | The Field of Valence | 1429 | France; major, every Faithful realm | Existing battle effect | Canon |
| `npoe_valence.8` | The Fly Turns Away | 1429, after .7 | Black Grail Host | New | Canon |
| `npoe_valence.9` | The Gates of Avignon | 1429, after .8 | France, Papal States | Existing Avignon enclave | Canon; the week's siege *(invented)* |
| `npoe_valence.10` | What Becomes of the Maid | 1431 | France | New, as Heaven's Protection ends | *(invented)* |

## Event texts

Each event gives the in-game description as a quote, then its options with what each should do. Effects that already exist are named as such; new numbers are first-pass and *(invented)*. No option can stop the canon outcome: a refusal only costs the refuser.

### 1. A Child of the Marches (1412) *(invented)*

> In the parish of Vaucouleurs, where the Meuse runs grey along the edge of Lorraine, a farmer's wife has borne a daughter and named her Jeanne. The priest who baptised her swears the font did not chill her, and that the flies which plague every byre in the valley would not settle on the water. Such tales are told of a hundred children in a hundred parishes, and most of those children die of the Grail or the winter. The curate writes it down all the same, in the margin of the register, and sends a copy to the bishop.

- **Another soul for the registers.** The existing birth step only: Jeanne is created with Heaven's Protection until 1431. AI default.
- **Have the bishop keep watch over the girl.** Costs a small sum of gold and sets a flag that unlocks the third option at Chinon.

### 2. The Voices in the Orchard (early 1428) *(invented)*

> A girl of sixteen has walked into the garrison at Vaucouleurs and told its captain, without fear, that she must go to the King. Saints speak to her in her father's orchard, she says: Saint Michael in harness, Saint Catherine and Saint Margaret crowned. They have told her that the Beast of the Marches will come west to the Rhône, that a host must meet it there, and that she will carry the standard. The captain sent her home twice. The third time she named the night his patrol would be lost on the Langres road, and it was. He has stopped laughing.

- **Send her to Chinon under escort.** Fires event 3 in 30 days. AI default.
- **Let the inquisitors question her first.** Clergy estate satisfaction rises a little; event 3 fires in 90 days instead. Still well before the battle.

### 3. The Audience at Chinon (1428) *(invented)*

> The court came to Chinon to watch a farm girl make a fool of herself. The King put a courtier in his chair and stood among the crowd in a plain coat. She walked past the throne without a glance and knelt to him where he stood. Then she asked to speak with him alone, and what she said in the window bay no one has told. When he came back into the hall the King's face was wet, and he sent for the legate of the Cardinal of War, the armourers of Tours and the keepers of the Oriflamme.

- **She shall carry the Oriflamme.** Fires event 4. Small prestige gain. AI default.
- **Let the Holy Orders ride with her.** Fires event 4; costs gold, Clergy satisfaction rises, and her host gets one more heavy cavalry regiment (Penitent Knights once that unit exists).
- **The bishop's letters vouch for her.** Shown only if the flag from event 1 is set. Fires event 4; small legitimacy gain and Clergy satisfaction at no cost.

### 4. The Maid of Orléans (1428)

> At Orléans the Maid takes the field. She rides in white harness under the standard of the Saviour, and the men who follow her have shaved their heads and burned their dice. Where her host has camped, the flies are found dead in the morning, heaped in drifts along the tent lines, and the sick of the town have risen from their pallets and asked for bread. Captains who knew her as a peasant's daughter now kneel as she passes. The heralds of the Church have begun to call her by another name: the Living Saint.

- **Deo gratias.** The existing Maid step: Living Saint trait, Sanctified Army for 10 years, her host raised at Orléans (6 heavy infantry, 2 heavy cavalry), +50 military skill and command, the monthly re-appointment and the Corruption-purging aura. One option, since canon fixes the outcome.

### 5. The Hegemon Walks West (1428) *(invented staging)*

> Out of the Grail Marches comes the word no one in Christendom wished to hear. The thing the Order of the Fly calls Yersinia Rex has left its throne of carrion and is walking west. It stands taller than a cathedral tower, and its crown is a living cloud. Behind it come the knights of the Fly and a tide of the risen. It has crossed the mountains by roads that were not there before, and now it stands on the Rhône at Valence, where the town's own dead have opened their graves to welcome it. Every bell in the Dauphiné has fallen silent. The ringers are dead or fled.

- **To Valence, then. The Maid knows the way.** The existing breakout and war. France gets a morale bonus for two years. AI default.
- **Call every Christian crown to the Rhône.** The same, but France spends prestige for better opinion with England and the Emperor. Event 6 fires either way.

### 6. A Truce Under Heaven (early 1429)

Sent to England and to the Emperor. The joint host is canon; the letter is *(invented)*.

> A letter has come from the Maid, carried by a friar who walked through two armies to deliver it. She writes as if to a brother. The war between France and England is a quarrel of heirs, she says, and the Beast at Valence does not care whose heir it eats. She asks the English captains to come south, not as enemies and not as friends, but as Christians, and to stand with the French under the banner of the Church until the Hegemon is dead. After that, she writes, they may go back to killing one another with God's blessing, if they still have the stomach for it.

- **England marches to Valence.** The existing Grail truce: a mutual truce with France if the two are at peace. If a war is running, a tooltip says it goes on, since no script can end it. Opinion with France and the Papacy rises. AI always picks this.
- **Let the French bleed for their own river.** No truce. Prestige loss and an opinion hit with the Papacy and every Faithful realm. Shown to players only (`ai_chance` 0); the battle still happens.

The Emperor's copy swaps "the English captains" for "the princes of the Empire" and drops the line about heirs.

### 7. The Field of Valence (1429)

A major event: France gets the options, every Faithful realm sees it.

> On the plain below Valence the hosts of France, the Empire and England stood in one line, under one banner, for the first time in living memory. The Hegemon came down to meet them at noon, and the sky over the Rhône opened like a wound. By vespers the river ran thick. Then the Maid rode out alone under her standard. What passed at the feet of the titan no two witnesses tell the same way: some say she climbed it like a siege tower, some that holy fire fell at her word. All agree on the end. Yersinia Rex fell into the river, the cloud of flies that was its crown burst into flame, and the risen dead dropped where they stood. The Corpse Wars are over.

- **Te Deum in every church in France.** The existing battle effect: Yersinia Rex dies, every Grail mainland location goes to a Christian claimant, Valence is returned. Prestige and stability for France. AI default.
- **Sing the Te Deum, then burn the field.** The same, plus Corruption cleared in the Valence area at a cost in gold and prosperity there.
- Other Faithful realms: **The Hegemon is dead.** A small push towards Piety.

### 8. The Fly Turns Away (1429)

For the Black Grail Host; hidden when the AI holds it.

> Ekron has spoken, and the Lord of Flies does not forgive a lost Hegemon. Every servant who still walks after Valence is struck from the rolls of the Order of the Fly, cursed in the temple and cast out to wander the earth mourning what it lost. The armour of the knights has gone cold. Only the priests and heralds of Ekron, bound to Beelzebub by older oaths, keep their master's favour. They have gathered their guards on the road south. Behind them the victors are burying their dead, and nobody is following.

- **South, while the Faithful sleep.** Fires event 9. If the Order of the Fly reform should go with the curse, it is removed here (see open questions).

### 9. The Gates of Avignon (1429)

For France and the Papal States. The betrayal is canon; the week's siege is *(invented)*.

> Avignon held for a week against the fugitives from Valence. On the eighth night its gates opened from within. The cardinal of the city, a prince of the Church who had been passed over for the throne of Saint Peter and never forgave it, led the cultists who drew the bars. By morning the palace on the rock was a cathedral of Beelzebub, and the cardinal had crowned himself in it. He calls himself Pope. Rome has struck his name from every record, so that no Christian will ever pray for his soul by mistake.

- France, **Ring the city with forts and wait.** The existing enclave and containment. Forts near Avignon get cheaper upkeep. AI always picks this.
- France, **Storm it before the rot takes root.** A war on the Antipope that canon says cannot win: the Antipope's Walls block peace and the assault feeds the Grail's spread. Marked as a high-risk option, players only.
- Papal States, **Let his name be forgotten.** Curia authority rises; every Faithful realm gets an opinion boost with the Papacy for two years.

### 10. What Becomes of the Maid (1431) *(invented)*

Fires when Heaven's Protection ends. This is the design doc's Aftermath choice.

> Two years after Valence the Maid has not taken off her harness. She sleeps in it, on the ground, among the soldiers who watch the walls of Avignon. The court wants her at Reims for the feasts, the Cardinal of War wants her in Rome, and the soldiers want her to stay. The saints in the orchard have fallen silent, she has told her confessor, and she does not know what they want of her now. Someone must decide, and the King would rather it were not him.

- **Let her keep the watch on Avignon.** Martyrdom: she stays in command and dies on the Avignon line within three years. France gets a lasting Blood of the Maid modifier (morale, Clergy satisfaction).
- **Send her to Rome.** Ascension: she leaves France for the Church. The Papacy gains Curia authority; France gets Saint of France (stability, a push towards Piety).
- **Give her a seat at the King's council.** Rule: she stays as a Living Saint at court. Strong military bonus while she lives, but the Nobles' satisfaction falls.

## Script skeleton

The event fields below (`type`, `title`, `desc`, `historical_info`, `image`, `major`, `fire_only_once`, `hidden`, `trigger`, `immediate`, `option` with `name`, `historical_option`, `high_risk_option`, `ai_chance`) are the ones the [tiger-lib EU5 validator](https://docs.rs/crate/tiger-lib/latest/source/src/eu5/events.rs) accepts. Effect and trigger names are not checked against EU5 1.4: `npoe_*` effects are placeholders for the scripted effects the design doc describes, and the chaining effect is marked `# check`. Save as `events/npoe_valence.txt`, UTF-8 with BOM, as the design doc requires.

```
namespace = npoe_valence

# 1. A Child of the Marches (1412), fired from France's yearly pulse
npoe_valence.1 = {
	type = country_event
	title = npoe_valence.1.title
	desc = npoe_valence.1.desc
	fire_only_once = yes
	immediate = { npoe_jeanne_birth_effect = yes }      # existing: Jeanne at Vaucouleurs, Heaven's Protection to 1431
	option = {
		name = npoe_valence.1.a
		historical_option = yes
		ai_chance = { factor = 100 }
	}
	option = {
		name = npoe_valence.1.b
		add_gold = -25                                    # check effect name
		set_variable = npoe_bishop_watches_jeanne          # unlocks option c of event 3
		ai_chance = { factor = 0 }
	}
}

# 2. The Voices in the Orchard (early 1428)
npoe_valence.2 = {
	type = country_event
	title = npoe_valence.2.title
	desc = npoe_valence.2.desc
	fire_only_once = yes
	option = {
		name = npoe_valence.2.a
		historical_option = yes
		trigger_event = { id = npoe_valence.3 days = 30 }  # check
	}
	option = {
		name = npoe_valence.2.b
		# small Clergy satisfaction gain
		trigger_event = { id = npoe_valence.3 days = 90 }  # check
		ai_chance = { factor = 0 }
	}
}

# 3. The Audience at Chinon
npoe_valence.3 = {
	type = country_event
	title = npoe_valence.3.title
	desc = npoe_valence.3.desc
	option = { name = npoe_valence.3.a  historical_option = yes  trigger_event = { id = npoe_valence.4 } }
	option = { name = npoe_valence.3.b  trigger_event = { id = npoe_valence.4 } }   # gold, Clergy, +1 heavy cavalry
	option = {
		name = npoe_valence.3.c
		trigger = { has_variable = npoe_bishop_watches_jeanne }
		trigger_event = { id = npoe_valence.4 }
	}
}

# 4. The Maid of Orleans
npoe_valence.4 = {
	type = country_event
	title = npoe_valence.4.title
	desc = npoe_valence.4.desc
	fire_only_once = yes
	immediate = { npoe_maid_of_orleans_effect = yes }    # existing: trait, Sanctified Army, host, command
	option = { name = npoe_valence.4.a  historical_option = yes }
}

# 5. The Hegemon Walks West: existing Valence breakout, then the truce letters
npoe_valence.5 = {
	type = country_event
	title = npoe_valence.5.title
	desc = npoe_valence.5.desc
	fire_only_once = yes
	immediate = { npoe_grail_breakout_at_valence_effect = yes }
	option = { name = npoe_valence.5.a  historical_option = yes }
	option = { name = npoe_valence.5.b }
	after = { npoe_send_truce_letters_effect = yes }     # fires .6 for England and the Emperor
}

# 6. A Truce Under Heaven (England and the Emperor)
npoe_valence.6 = {
	type = country_event
	title = npoe_valence.6.title
	desc = npoe_valence.6.desc
	option = {
		name = npoe_valence.6.a
		historical_option = yes
		npoe_grail_truce_effect = yes                     # existing; no-op if already at war
		ai_chance = { factor = 100 }
	}
	option = { name = npoe_valence.6.b  ai_chance = { factor = 0 } }
}

# 7. The Field of Valence
npoe_valence.7 = {
	type = country_event
	title = npoe_valence.7.title
	desc = npoe_valence.7.desc
	major = yes
	fire_only_once = yes
	immediate = { npoe_battle_of_valence_effect = yes }  # existing
	option = { name = npoe_valence.7.a  historical_option = yes }
	option = { name = npoe_valence.7.b }
	after = { npoe_grail_host_fire_event_8 = yes }
}

# 8. The Fly Turns Away (Black Grail Host)
npoe_valence.8 = {
	type = country_event
	title = npoe_valence.8.title
	desc = npoe_valence.8.desc
	option = { name = npoe_valence.8.a  historical_option = yes }
	after = { npoe_avignon_fire_event_9 = yes }
}

# 9. The Gates of Avignon (France and the Papal States)
npoe_valence.9 = {
	type = country_event
	title = npoe_valence.9.title
	desc = npoe_valence.9.desc
	fire_only_once = yes
	immediate = { npoe_avignon_enclave_effect = yes }    # existing; guard so it runs once
	option = { name = npoe_valence.9.a  historical_option = yes  ai_chance = { factor = 100 } }
	option = { name = npoe_valence.9.b  high_risk_option = yes  ai_chance = { factor = 0 } }
	option = { name = npoe_valence.9.c }                 # Papal States only, via option trigger
}

# 10. What Becomes of the Maid (1431)
npoe_valence.10 = {
	type = country_event
	title = npoe_valence.10.title
	desc = npoe_valence.10.desc
	fire_only_once = yes
	option = { name = npoe_valence.10.a }                # martyrdom
	option = { name = npoe_valence.10.b }                # ascension
	option = { name = npoe_valence.10.c }                # rule
}
```

Localisation follows the same keys in `localization/english/npoe_valence_l_english.yml`, also UTF-8 with BOM. Every key gets the text from the event sections above, for example:

```
l_english:
 npoe_valence.7.title: "The Field of Valence"
 npoe_valence.7.desc: "On the plain below Valence the hosts of France, the Empire and England stood in one line..."
 npoe_valence.7.a: "Te Deum in every church in France."
 npoe_valence.7.b: "Sing the Te Deum, then burn the field."
```

## Open questions

1. **The Antipope's name.** Canon says his name was erased from the records, and event 9 uses that. The design doc gives him an *(invented)* name. I suggest keeping him nameless in all player-facing text.
2. **The Order of the Fly after Valence.** Canon casts every survivor out of the Order. Should the Grail lose its Order of the Fly reform in event 8, or keep it for the Avignon enclave?
3. **Valence's own lord.** If Valence is not French in 1428, should that realm get its own version of event 5?
4. **Script prefix.** `mod-content.md` asks for a `gt_` prefix, but the scripts the design doc names use `npoe_`. This draft follows `npoe_`.
5. **Illustrations.** Events 4, 5, 7 and 9 would want their own art. They could go on the list in `art-requests.md`.
6. **Rulebook 1.1.** The design doc asks for a timeline re-check when 1.1 ships, and it shipped this month. Its timeline was not readable from the PDF's text, so that check is still open.

## Sources

- [Yersinia Rex, Hegemon of the Grail](https://www.trenchcrusade.com/lore/hegemon-of-the-grail/), trenchcrusade.com
- [Missionaries of the Black Grail](https://www.trenchcrusade.com/lore/missionaries-of-the-black-grail/), trenchcrusade.com
- [Trench Crusade Digital Rulebook 1.1](https://www.trenchcrusade.com/app/uploads/2026/12/Trench-Crusade-Digital-Rulebook.pdf)
- [tiger-lib EU5 event validator](https://docs.rs/crate/tiger-lib/latest/source/src/eu5/events.rs)
- `docs/mod-design.md` and `docs/mod-content.md` in the mod's repository
