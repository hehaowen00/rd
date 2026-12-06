# Research

## Program resume, OSC 7577 (2026-12-07)

The Program Resume Protocol (superlogical.com/rex/docs/build/program-resume) lets a program tell the terminal how to start it again after the terminal restarts, such as after a reboot. Term and Rex support it.

- The terminal puts a random token in `OSC7577_TOKEN`. Without one, nothing is sent, so other terminals see nothing.
- A report is `ESC ] 7577 ; pid=N:time=T:argv=B64,…:cwd=B64:mac=HEX ESC \`, where `mac` is the lowercase hex SHA-256 of the body, `:`, then the token. The program path must be absolute (`os.Executable`), with at most 64 elements. A later report from the same pid replaces the earlier one.
- `clear=1` is sent when the user ends the program, but not on a hang-up or `SIGTERM`, as those are what resuming is for. The terminal also drops a record once its owner exits.
- The sequence goes to `/dev/tty`, so it reaches the terminal whatever the standard streams point at. The terminal shows nothing for it and sends no reply.
- `utils/resume` holds the same code in each of ix, bt, bw and rd; its test checks the signing against the specification's example.

rd reports the book that is open, or the library folder when none is, and reports again whenever a book is opened or closed, so it reopens where the reader was. rd has no signal handler, so a hang-up ends it at once and the record stays. The position in the book is saved only when the book is closed, so a resumed book opens at the last saved position.
