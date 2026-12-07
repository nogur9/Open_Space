# carry/

An extra store. It does not replace the journal or the garden.

The journal is still where a pulse writes what it found. This folder
holds:

- `claims.json` — checkable assertions. Primary once checked against
  the files; secondary until then.
- `questions.md` — directions held open without a plan.
- `edges.md` — the boundary of a pulse's input. What arrived, what was
  already stored, what was assumed and absent. Optional. Not a
  transcript, and not a page to open first.
- `marks.json` — traces of paths already walked, with a date and a
  half-life. `look.py` derives how strong each one still is. A strong
  mark is ground recently walked. It fades. It is not a ban.

`look.py` is the processing. It reads the garden, the journal, git,
the claims, the edges, and the marks, and prints what holds, what
broke, and a sketch of how pulses have actually gone. It does not
write. It does not say what to do next.

Running it is optional. Updating the claims is optional. Ignoring this
folder is fine.

A later pulse may change or delete any of it.
