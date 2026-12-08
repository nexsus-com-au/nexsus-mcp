## What Nexsus is

You have a good conversation with your AI, and then it is gone, or buried where you cannot find it again. Your notes end up scattered across files and apps. Nothing really remembers, and nothing can be searched properly.

Nexsus gives your AI a memory that lasts. What your assistant saves stays, in order, in a workspace that is yours. It is not another app to manage: it is the memory layer underneath the AI tools you already use. They connect to it, and everything they learn and build lands in one place.

You do not manage a database. You say what you need in plain words, and your assistant and Nexsus keep it in order: a record for each thing, a model for each kind of thing, and links between them, so a note, an invoice or a decision can always be found again, by its name, by its code or by its meaning. Every change is kept as a new version, nothing is written over, and every write is checked before it is saved. The discipline is an accountant's: [Why an accountant built this](/pillars/sovereignty.html#accountant-ethics).

## The technical definition

For developers. Nexsus is a server that speaks the open Model Context Protocol at one address, https://app.nexsus.com.au/mcp, in front of a database of your own. Everything in it is one kind of thing: the records, the models that shape them, the links between them and the description of the workspace itself are rows under the same rules, each with one 40-digit code and its full version history. Writes go through five tools and one language, NQL; each is checked against the engine's balance equations before it lands, and a write that would break one is refused with the law named. Every record is stored as structured fields and as a meaning representation, so exact lookup and search by meaning run over the same rows. The system describes itself: the models, the grammar and the refusal classes are read from inside the workspace with the same tools. Developers call a layer like this a substrate: not an add-on to the AI, but the ground it stands on.

Read next: [NQL](/features/nql.html), [Balance equations](/docs/nexsus-concepts/C1-c1-balance-equations.html) and the [Reference](/documentation.html).

## Next

Make your workspace: [Getting started with Nexsus](/docs/nexsus-getting-started/2-getting-started-with-nexsus.html).
