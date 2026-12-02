# Codex AskUserQuestion support

Codex chats expose Kanna's `ask_user_question` MCP tool in addition to Codex's
native `request_user_input` request. Use the Kanna MCP tool for blocking
clarifications in any mode. The native Codex request remains available when
Codex itself offers it (Plan mode, or Default mode with Codex's
`default_mode_request_user_input` feature enabled).

The Kanna tool waits up to 50 seconds for an answer. If unanswered, Kanna
parks the question and tells Codex to end its turn. When the user answers,
Kanna starts a follow-up turn containing the answer. This avoids relying on
Codex's mode-dependent native input behavior.

If a question is waiting, Codex should end its turn immediately and must not
guess, ask the same question again, or continue work that depends on the answer.

Parked questions do not survive a Kanna restart.
