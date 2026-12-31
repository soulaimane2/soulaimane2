<picture><source media="(prefers-color-scheme: dark)" srcset="../art/board-night.webp"><img src="../art/board.webp" width="100%" alt="The whiteboard, where systems get their shape. A clay Soulaimane points as a message travels through the diagram."></picture>

# Systems that keep calm when it gets busy

This is the shape I reach for when a lot happens at once. I used it for the platform that reviews call center conversations with AI.

```mermaid
flowchart LR
  A([Conversations come in]) --> K[[Kafka keeps the pace]]
  K --> W1[AI review] & W2[AI review] & W3[AI review]
  W1 & W2 & W3 --> R([Results go out])
```

- **Nothing waits in line for long.** Kafka sits in the middle, so a slow step never holds up the others.
- **AI does the review in batches,** which costs less than asking one at a time.
- **Each job counts exactly once.** A late event can’t undo finished work.

## One login, and every customer’s data kept apart

Business customers want one simple sign-in, and proof that nobody else can see their data.

```mermaid
flowchart LR
  C([Customer app]) --> G{{One secure front door}}
  D([Admin app]) --> G
  G --> S[Services]
```

- **One sign-on for every app** in the product, and it keeps people signed in without interruptions.
- **Access control at the front door,** so every request is checked before it reaches a service.
- **Each customer gets their own space,** with their own organization, teams and roles.
- **New environments set themselves up,** with no secrets kept in the code.

`Kafka` `NestJS` `Keycloak` `KrakenD` `OAuth2 / OIDC` `Vault`

---

### Where to next?

<p align="center">
  <a href="desk.md"><picture><source media="(prefers-color-scheme: dark)" srcset="../art/go-desk-night.webp"><img src="../art/go-desk.webp" width="32%" alt="Walk to the desk: AI that people can trust"></picture></a>
  <a href="gym.md"><picture><source media="(prefers-color-scheme: dark)" srcset="../art/go-gym-night.webp"><img src="../art/go-gym.webp" width="32%" alt="Walk to the gym: the tools and the hard jobs"></picture></a>
  <a href="shelf.md"><picture><source media="(prefers-color-scheme: dark)" srcset="../art/go-shelf-night.webp"><img src="../art/go-shelf.webp" width="32%" alt="Walk to the shelf: experience"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/soulaimane2"><img src="../art/button-back.webp" height="92" alt="Back to my room"></a>
</p>
