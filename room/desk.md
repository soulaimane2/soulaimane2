<picture><source media="(prefers-color-scheme: dark)" srcset="../art/desk-night.webp"><img src="../art/desk.webp" width="100%" alt="The desk, where AI learns to be trusted. A clay Soulaimane types next to a steaming coffee."></picture>

# The RAG platform that beat NotebookLM and OpenAI

A live AI assistant is only useful if people can believe its answers. Too many of them were wrong.

<picture><source media="(prefers-color-scheme: dark)" srcset="../art/podium-night.webp"><img src="../art/podium.webp" width="100%" alt="A clay podium. First place: our RAG. Second: Google NotebookLM. Third: OpenAI file search."></picture>

On our benchmark it came out ahead of both, and it answers faster than NotebookLM. Here’s how:

- **Measured first.** I designed a test bench that grades every answer for correctness, sources and honesty, so each change had to prove itself.
- **Taught it to connect the dots.** It now breaks a hard question into parts and follows the trail from one document to the next.
- **Made it read the messy stuff:** tables, scanned PDFs and images.

`NestJS` `Go` `PostgreSQL / pgvector` `Vertex AI` `OpenAI` `Claude`

## Your turn: beat the RAG

You are the retrieval system. Someone asks:

> **Who approved the budget of the team that built Project Falcon?**

Only two of these notes hold the answer. Open the ones you’d hand to the AI.

<details><summary><b>Templates:</b> The Project Falcon budget template is in the shared drive.</summary><br>

❌ It has “Falcon” and “budget” in it, so a basic search ranks it first. It answers nothing. That’s how AI assistants end up sounding sure and being wrong.

</details>
<details><summary><b>Project wiki:</b> Project Falcon was built by the Orbit team in two sprints.</summary><br>

✅ Good eye. It never mentions a budget, but now you know *which team* to look for.

</details>
<details><summary><b>Finance guide:</b> Budget approvals must be sent before the 5th of each month.</summary><br>

❌ Right topic, wrong question. It tells you when, not who.

</details>
<details><summary><b>Finance log:</b> The Orbit team budget was approved by Lina Haddad in March.</summary><br>

✅ That’s the one. It never mentions Falcon, so you could only find it by following the trail from the Orbit team.

</details>
<details><summary><b>Events:</b> Falcon launch party: cake, music and one very loud falcon costume.</summary><br>

❌ Fun night. No budget holder in sight.

</details>

<br>

<details><summary><b>Show me the answer</b></summary><br>

**Lina Haddad.** The question hides two smaller ones: *which team built Falcon?* and *who approved that team’s budget?* Answer the first and the second becomes easy. That is what “connecting the dots” means, and it’s what I taught our RAG to do.

</details>

*The documents and the people in them are made up.*

---

### Where to next?

<p align="center">
  <a href="board.md"><picture><source media="(prefers-color-scheme: dark)" srcset="../art/go-board-night.webp"><img src="../art/go-board.webp" width="32%" alt="Walk to the whiteboard: architecture"></picture></a>
  <a href="gym.md"><picture><source media="(prefers-color-scheme: dark)" srcset="../art/go-gym-night.webp"><img src="../art/go-gym.webp" width="32%" alt="Walk to the gym: the tools and the hard jobs"></picture></a>
  <a href="shelf.md"><picture><source media="(prefers-color-scheme: dark)" srcset="../art/go-shelf-night.webp"><img src="../art/go-shelf.webp" width="32%" alt="Walk to the shelf: experience"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/soulaimane2"><img src="../art/button-back.webp" height="92" alt="Back to my room"></a>
</p>
