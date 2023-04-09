ai-storyteller will use GPT 3.5 (maybe someday GPT 4, one can dream of API access) to write stories, and Stable Diffusion to illustrate them.

# Story Generation Process

1. Collect (optional) user-specified conditioning information, e.g. target audience, characters, setting, visual style, plot elements, etc.
2. Generate a cohesive story outline.
3. Split the story up into pages, each with a couple lines of story and a brief image description.
4. Produce an illustration for each page. Special care will need to be taken to get (semi) consistent characters and settings.
5. Format the series of pages into a book.

# Open Questions

- How do users interact with this? An app? A webapp? Do they collect their stories on a bookshelf?
- Distribution might require monetization, because these APIs aren't free and this can't be done on device. Include 3 free stories, then buy 10-packs for 99 cents?
- What form should the conditioning information take? It could be highly structured, with specific fields with limited drop down options, or a text box, or really anything in between.
- We can generate at least semi-consistent characters just with detailed text prompts, but what about environments?
- To ensure characters don't get mixed up by image gen, we need to localize them to different regions somehow. How do we control that part?

# Cool Ideas

- Upload a selfie to produce a character description for self-insert characters (or environments?)
- Save characters for use across multiple stories
- Generate a story that is based on another story, like a sequel, or another entry in a series. Could reuse many conditioning elements.
- Generate a 3d model of an environment, then condition on it (or just the depth map) for illustrations, to get consistent environments while allowing variation in perspective
- Use reflection / multi generation to pick the best of several generated options, or to judge pacing, tone, compatibility with conditioning info, etc.
- Choose your own adventure mode???!!?!?!?!?
- Read the stories aloud with text to speech
- Loading screen game while the story is being written?
- Ask for feedback afterwards, and ingest that into a set of recommendations that form a 'user profile' per-user
- Integrate that feedback across users to get whole-app feedback!
- Ask an actual author to review some story-writing logs
- Tell ChatGPT to simulate a parent reading a book to their kid, to get target audience test data