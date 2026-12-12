# Spåra med Kotten – siffror och bokstäver

Spåra med Kotten – siffror och bokstäver is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://sparakotten.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/sparakotten

> Spåra med fingret tillsammans med Kotten: regn, vågor och sniglar, siffrorna 0–10, stora bokstäver med Å, Ä och Ö – och ditt eget namn.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Spåra med fingret tillsammans med Kotten: regn, vågor och sniglar, siffrorna 0–10, stora bokstäver med Å, Ä och Ö – och ditt eget namn.

![Spåra med Kotten – siffror och bokstäver](https://www.skolappar.org/images/5cf62bc5ac96d19741de89e0ff0dea3a.png)

**Spela:** https://sparakotten.skolappar.org · **På Skolappar:** [skolappar.org/app/sparakotten](https://www.skolappar.org/app/sparakotten) · öppen källkod (MIT)

## Om appen

Barnet följer en väg med fingret eller musen. En grön prick visar var man börjar, pilar visar hållet och en stjärna var strecket slutar. Vägen är bred och förlåtande, och efter två försök visar Kotten vägen, så ingen fastnar. När figuren är klar blir den levande: tvåan blir en svan, fyran en segelbåt och åttan en snögubbe. Siffran sägs och räknas med bilder, och bokstaven sägs med ett ord ("U – som i uggla"). En vuxen kan skriva in barnets namn, som bara sparas på enheten, så att barnet kan spåra sitt eget namn. Gratis, ingen reklam och inga köp.

## Läroplanen

Spåra med Kotten är gjord för förskolan och utgår från förskolans läroplan, Lpfö 18.

Förskolan ska ge varje barn förutsättningar att utveckla
- intresse för skriftspråk och förståelse för symboler och deras kommunikativa funktioner,
- förståelse för tal, antal och ordning (siffrorna räknas med bilder),
- sin motorik – här finmotoriken och samspelet mellan öga och hand.

`curriculum.json` is `[]` (förskolan has no centralt innehåll).

## Om Skolappar

Spåra med Kotten är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lpfö 18 för förskolan, Lgr22 för grundskolan), är gratis att använda och är öppen källkod. Spåra med Kotten körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## What the child does

Four big pictures on the start screen, nothing to read:

- **Linjer** – rain straight down from a cloud, waves, mountains, a bouncing ball, a sun (a circle)
  and a snail's shell (a spiral). A finished line comes alive: a flower grows in the rain, a boat
  sails the waves, the ball bounces along the line, the sun smiles, the snail crawls out.
- **Siffror** – 0–10. A finished number comes alive (0 hatches a chick, 1 a candle, 2 a swan,
  3 a butterfly, 4 a sailing boat, 5 a face with a hat, 6 a snail, 7 a flag, 8 a snowman, 9 a balloon,
  10 a party), Kotten says it, and it is counted with pictures one at a time ("ett, två, tre").
- **Bokstäver** – the capital letters A–Ö, Å, Ä and Ö included, in Swedish handwriting order. A finished
  letter is said with a word that starts with it and its picture ("A – som i apa").
- **Mitt namn** – the child's own name, letter by letter. An adult types it under "För vuxna"; it is
  kept only on the device (localStorage) and never sent anywhere.

How tracing works: a green dot shows where to start, arrows show the way, a star marks the end. The
ink follows the finger along the path within a generous tolerance (about a road's width); lifting the
finger keeps what is drawn, and the dot waits where the child stopped. A tap far from the dot, or a
finger that leaves the road, is a gentle "try again" (Kotten says where to go on, the dot wiggles);
after two, Kotten shows the way (a dot travels the stroke) and the road gets wider; after two more,
Kotten finishes the figure so nobody gets stuck. Rounds of five figures, then Kotten cheers, the
traced figures are shown as a small collection, and "En gång till". No timer, no score to lose.
Difficulty rises per activity: numbers 0–5, then 0–7, then 0–10; straight letters, then round ones,
then Å Ä Ö Q W.

## Files

- `index.html`, `style.css` – the screens; the top-left 80 × 80 px stay empty for Skolappar's Kotten.
- `app.js` – the engine: rounds, the tracing board (pointer events, so touch and mouse both work),
  sound, recorded speech, Kotten's moods, rising difficulty, progress and "i dag" on the device,
  play data through `window.skolappar?.event(...)` (`round_start`, `level`, `hint`, `round_done`, `sound_off`).
- `tasks.js` – the content: every figure's strokes (paths of M/L/C in writing order), what comes
  alive, the letters' words, what Kotten says.
- `ljud/` – 59 recorded lines (Shipholm `speak`, voice omni; the list in `ljud/lines.json`).
- `bilder/` – pictures: 8 drawn for this app with Shipholm `draw` (apa, dinosaurie, orm, uggla, val,
  xylofon, yxa, zebra), the rest reused from Skolappar's other preschool apps.
- `kotten/` – Kotten, the official pictures from skolappar.org/kotten/.

Voice: OmniVoice (k2-fsa, CC BY-NC); the full attribution is in the app's "För vuxna".

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
