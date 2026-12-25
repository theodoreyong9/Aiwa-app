# Scenarios

A scenario is something she asks again and again, kept under a name: saying the name redoes it.

- A scenario is a file `scenarios/<name>.md` in her **private** repository `aiwa-me`: a title, one line that says when to use it (`When: …`), and the prompt that redoes the work,
  written so that a session that knows nothing can carry it out (the repository, the inputs, the kind of file, where it is published, to whom).
- Her agent keeps them itself (the `scenario` capability: save, run, list, delete). She never has to write one: her agent notices what she asks again and proposes it. A session
  writes the file only when the order says so, in the same format.
- Improve a scenario each time it is run and something was missing.
- A scenario never holds a secret, and never an action that cannot be taken back without saying so in its first line.
- To publish one for others, release the file with the tag `scenario-…`.
