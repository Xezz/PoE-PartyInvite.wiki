Warum wollen wir automatisch Leute in die Party einladen!!ölf-eins-eins

Public Party boards waren nicht verfügbar

wir wollen Spieler automatische einladen, wenn ein bestimmtes **keyword** im chat eingegeben wird

wünschenwest wäre es wenn man nur leute aus der selben Liga und oder der selben gilde einladen könnte
Noch besser wäre es wenn man dies spezifizieren könnte (hc vs sc)

Das Tool zur Einladung, soll nur dann ausgeführt werden, wenn der POE client das aktuell aktive Fenster ist
Es soll sich an alle Regeln von GGG (TOS) halten, insbesondere "single action per key stroke" und niemals in die Richtung von botting gehen.
Alle requests sind mit "!" prefixed
## Wünschenswert
* nur eine "Server Aktion" pro request darf durchgeführt werden.
* Anfragen müssen gethrottled werden. Genauere Throttle Values werden definiert (spam filter)
* Einstellbar ist, nur gilden und / oder league und / oder friendlist member können requesten
* Blacklist ist wünschenswert
* mögliche commandos:
** inv: jeder der das tool laufen lässt invited (fehler anfällig)
** inv {character name / account / nickname}: der spieler mit dem character name läd in die party ein (TODO: definiere char vs account)
* Möglichkeit user anhand der anfragen zur Black oder Whitelist hinzuzufügen
** History der anfragen
** Möglichkeit anhand der History white oder blacklilsten
* Black und Whitelisten per manueller eingabe von user/accountname (*accountname ist wahrscheinlich nicht möglich)
* Confirmation Box für Party invite
* Evtl. party erstellen mit pub/priv

## Randbedingungen
* Was ist mit party join/leave
* Kann man das tracken
* gibt es einen / command für party invite/accept (analog trade)
> /invite <charactername> (sends party invite to character with specified name)

> /kick <charactername> (kicks player from party with specified character name)

> es gibt kein command für "accept" party invite


## Zukunftsmusik
* inv {keyword}: evtl einladen für exp party
* discord chat gruppen erstellen
* discord gruppen in poe joinen
* discord bot gruppen verwaltung
* discord bot update gruppenstatus
* requests werden auf leagues abgefragt (* potentiell )
* gilden spezifisch
* requirement checkliste für invite festgelegt durch party leader/creator (character level, ascendency, ...)