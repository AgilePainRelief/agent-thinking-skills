# Changelog
Notable changes to this project, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.3.2] - 2026-12-23
### Changed
- Every skill now checks the fit in its first step. It says once when the method is more than the problem needs, names a better option, and lets the user decide.

## [0.3.1] - 2026-12-23
### Added
- Strategy Kernel skill (early draft): finds the real challenge, then builds a strategy to deal with it, using Richard Rumelt's diagnosis, guiding policy and coherent actions. Ends with the strategy on one page.

### Changed
- Critical Thinking: when a position rests on three or more things, closes with a drawing that marks each one as checked or believed.
- Mermaid diagrams in Systems Thinking, Critical Thinking and Evaporating Cloud now set their own theme.
- All four skills that draw offer to save the finished Mermaid diagram to a file the user chooses.

## [0.3.0] - 2026-12-22
### Added
- Six Thinking Hats skill: brings structure to decisions and meetings that go around in circles, challenging a group or individual to focus on one hat/question before moving on to the next.

## [0.2.0] - 2026-10-07
### Added
- Evaporating Cloud skill: draws Goldratt's conflict cloud, surfaces the assumptions under each arrow, and tests an injection that meets both needs without a compromise.

## [0.1.0] - 2026-09-18
### Added
- Systems Thinking skill: traces problems upstream, finds the feedback loops holding a situation in place, draws Causal Loop Diagrams.
- Critical Thinking skill: tests claims and decisions against Paul and Elder's Elements of Reasoning and Intellectual Standards, one question at a time.
- Critical Thinking for GenAI skill: eleven probes for testing model-generated output, split out from Critical Thinking.
- Claude Code plugin (`thinking-skills`), listed in the [agile-pain-relief-skills](https://github.com/AgilePainRelief/agile-pain-relief-skills) marketplace.
- `npx skills` package support for install across Claude Code, Codex, Cursor, OpenCode, and other agents.
