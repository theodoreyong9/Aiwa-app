---
name: interview
description: Interviews, and how to help her prepare the tags that make them (a job posted, a service offered), so that a visitor's own agent holds a professional interview with the context she gave.
---

# Interviews

An interview is a talk that the VISITOR's own agent has with him, on his device and with his own engine, using the context that she (the sender) put in a tag. At the end his agent leaves a conclusion, sealed with her
public key, that only she can read. There is nothing to write in a page and nothing to publish by hand.

## How it works (so that you can explain it, and prepare it)

- In Aiwa, Data, Tags: a tag is given a category. **Request** is a thing she asks for (a job posted, a call for proposals): whoever takes the interview is a candidate, and comes back in her filter « Offers ».
  **Offer** is a thing she offers (support, sales): whoever takes it is a client or a prospect, and comes back in her filter « Requests ».
- The application publishes by itself `Interviews/<tag>.json` in her public profile repository: the text of the files that carry the tag, what the agent asks of the visitor, and the links of the files she shows.
  **Never write or edit that file**: it holds her public key and the application rewrites it.
- The visitor opens a link made in Agent (« Interview link »): his agent holds the interview with that context, and leaves a report (a note, sealed, in the issues of her profile repository) that she reads in
  Relation, « Interview reports », one report per person and tag, updated by each new interview.
- What she can ask of the visitor's agent, per tag and per link: his name and contact before the first question, links to his public files, the camera on.

## What a session does

It helps her write the **files that carry the tag**: that text IS the context of the interview. Be concrete, true, and public (anyone who can read her profile repository reads it; no secret, no private fact).

- **A job (Request)**: the position, the mission, the criteria that count and the ones that do not, the conditions (place, pay, dates) if she wants them said, what a good answer looks like, the questions she
  cares about most, what the agent must not promise.
- **A service or a product (Offer)**: what is offered, for whom, how it works, the prices and conditions if she wants them said exactly, the usual questions with their answers, what is out of scope and what to say then.
- Whatever she writes there, the agent says it as it is, and says it does not know the rest. A price or a date that is not written is never given.
- Several short files under one tag are better than one long file; name each file by what it holds.
- Never put her key, her engine or her tokens in a file. Never promise anything in the name of the other person.

## Limits to say plainly

- The visitor needs Aiwa and an engine of his own. Without Aiwa, her link opens her page in a browser, where he is invited to install the application; the interview cannot be held there (for someone without Aiwa, a **portage**
  link lets him talk with her own agent instead, on her device).
- The camera requirement cannot be enforced: the visitor can switch it off, and his agent says so.
- She reads the reports; there is no transcript of what the visitor said to his own agent, only the conclusion his agent chose to give.
