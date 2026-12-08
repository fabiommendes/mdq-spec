# Changelog

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This package uses [Semantic Versioning](https://semver.org/). Before 1.0.0, a
minor version can have incompatible changes.

Each release states the version of the
[MDQ specification](https://github.com/fabiommendes/mdq-spec/blob/main/CHANGELOG.md)
that it implements.

## [Unreleased]

## [0.3.1] - 2026-12-08

Implements MDQ specification 0.3.0.

### Changed

- `NumericInput`, `Numeric` and numeric blanks of `FillIn` no longer call `onChange` while the text is not a valid response (`-`, `1e`). Before, they sent `null`, which a host saved as a cleared answer. An emptied box still sends `null`.

### Fixed

- `NumericInput` follows a `value` that changes while the box holds a malformed text (a cleared answer used to leave `-` in the box).
- `Essay` and `Code` keep the text typed before hydration and report it through `onChange`, instead of overwriting it with the saved answer.
- The `parse-error` for a blank line between `[ordering]:` and its block reports the line of the block, as mdq-py does, instead of no line.

## [0.3.0] - 2026-11-20

Implements MDQ specification 0.3.0. The `$id` of the bundled schema is now `https://cdn.jsdelivr.net/npm/@mdq-format/schema@0.3/mdq.schema.json`.

### Added

- The `upload` question type: schema, model rules, `scoreResponse` (always pending), `maxSizeBytes`, `matchesExtensions` and the public form.

## [0.2.0] - 2026-11-16

Implements MDQ specification 0.2.0. The version now follows the specification and mdq-py: all three share MAJOR.MINOR. The `$id` of the bundled schema is now `https://cdn.jsdelivr.net/npm/@mdq-format/schema@0.2/mdq.schema.json`.

### Added

- Attachments (`docs/question-types/question-base.md`, "Attachments"; `docs/exam.md`, "Attachments"): the `## [attachments]` section in every question type and in the exam, as in mdq-py. The Zod schema `Attachment` (`name`, `format`, `text` or `origin`, `label`) and the field `attachments` of every question and of `Exam`, with the pattern constants `ATTACHMENT_NAME_PATTERN`, `ATTACHMENT_FORMAT_PATTERN` and `ATTACHMENT_ORIGIN_PATTERN`. New model errors `duplicate-attachment-name`, `attachment-name-disagrees-with-origin` and `attachment-format-disagrees-with-origin`. `attachments` in a frontmatter is `invalid-frontmatter-field`. `publicForm` and the presented form drop the `origin`, and the new type `PublicAttachment` describes the result.

- The optional prop `afterStem` of `QuestionView` and of every question view in `mdq/solid`: content rendered right after the stem, before the response controls.

- `CodeBlockProvider` in `mdq/solid`, with the type `CodeBlockRenderer`: every `Markdown` inside it, and the stem of a fill-in, renders each fenced code block with the given function, given the code and the first word of the info string, or with the default `<pre><code>` when it returns `undefined`. It lets a host put in HTML that a syntax highlighter made on the server. `renderMarkdown`, `renderTokens` and `splitStem` take the renderer as an optional last argument.

### Changed

- `## [answer-key]` of an essay or a code question is no longer the last section: it comes in any order with the other sections of the question and ends at the heading of the next one. A second `## [answer-key]` is a `parse-error`.

## [0.1.0] - 2026-11-12

First release on npm, as `@mdq-format/core`. Implements MDQ specification 0.1.0. The library passes
the whole shared corpus (`examples/`), as mdq-py does.

### Added

- The `code` question type (`docs/question-types/code.md`): the `[code]` tag, the sections `## [template]`, `## [tests]`, `## [rubric]` and `## [answer-key]`, test sources (a fence or a link to a file), the rubric and the annotations of a test source. The model rules, the lint `rubric-without-positive-item` and the model code `test-format-disagrees-with-origin` are new.
- `resolveTests(question, texts)` returns a copy of a code question with the text of its linked test sources. `fullRubric(question)` lists every item of the question, `referenceSolution(question)` is the first fenced block of the answer key, and `isResolved(question)` tells whether every source has a text.
- `publicForm` of a code question keeps `template`, `language` and `file`, and adds `publicTests` (`format`, `text`, `firstLine`, `example`), absent when no region is public. It throws `UnresolvedTestSource` while a source has no text. `correctResponses` gives the reference solution, or `[]`.
- `parseReport` and `checkReport` validate a runner report (strict schema, cases are checked when the status is `completed`). A bad report is a `ReportError`.
- `scoreResponse` takes a third argument, `grading` (`CodeGrading`: `report`, `manual`, `instructor`), and `scoreResponses` takes `reports`, `manual` and `instructor` by question id. A code score is computed with exact arithmetic. New errors: `UnresolvedTestSource` and `ReportError`.
- Exports of the `code` type: `scoreCode` and the types `CodeGrading` and `FullRubricItem`; the schemas `CodeQuestion`, `TestSource`, `RubricItem`, `RunnerReport`, `ReportCase` and `ReportOutput`, with the pattern constants (`TEST_FORMAT_PATTERN`, `TEST_ORIGIN_PATTERN`, `CODE_LANGUAGE_PATTERN`, `CODE_FILE_PATTERN`); and, with the other parser helpers (`reconstructBlocks`, `findForbiddenElements`), `scanAnnotations`, `checkCriterionStart`, `RubricSyntaxError`, the types `Annotation` and `Annotations`, `firstFencedCode` and `hasUnclosedFence`. The `Code` component of `@mdq-format/core/solid` uses `firstFencedCode`.
- A rubric value is an IEEE 754 double (`docs/references/rubric.md`, "Value"): a value that is not finite as a double, such as an annotation with 320 digits, is an `invalid-rubric-item` at load, never a `RangeError` during grading. The exact score starts from the shortest decimal text of the double.

### Removed

- `css/daisyui.css`. The package ships only `css/plain.css`; a consumer on daisyUI keeps its own stylesheet for the `mdq-*` classes.

### Changed

- The score of a code question is rounded once over the whole range of doubles: a score below about 2^-1018 was 0 (a subnormal was rounded twice). `checkReport` and the grading scan each test source once, not once for each case.
- A heading that starts with `[` after `## [answer-key]` in an essay is a `forbidden-block-element` error, as in mdq-py.
- `Ordering` reorders by drag and drop. A handle (`.mdq-ordering-grip`) replaces the move up and move down buttons: drag it, or drag the whole line with a mouse or pen, and use the arrow keys on it (up and down move the line, left and right change its level). A touch drags from the handle only, so the page still scrolls over the text. While a line is dragged the "Not used" list shows as a target, even when empty, and the page scrolls near the top and bottom of the window. `Esc` cancels. The messages `orderingMoveUp` and `orderingMoveDown` are gone; `orderingGrip`, `orderingGripHint` and `orderingDropUnused` are new.
- An escaped `\[^slug]` and `&#91;^slug]` in a fill-in stem are text, not blanks, as in mdq-py.
- The `setext-heading` warning also covers a line of `-` of any length right after text, and a `---` line glued to the heading of a `[template]`, `[tests]` or `[rubric]` section.
- `publicForm` omits `weight: 1`, the default, as mdq-py does.
- `publicForm` leaves out `shuffle` and `grading` when they are `inherit`, the default, as mdq-py does. Before, an explicit `inherit` was copied.
- Diagnostic messages and comments say "true or false" for the question type; `true-false` stays the value of `type`.
- The JSON files are imported with `with { type: "json" }`, so the built package loads in plain Node ESM, not only through a bundler.
- `zod` is a peer dependency (`^4.3.6`), so a consumer that builds schemas over the exported ones shares one zod copy. The diagnostics of `load` for an exam no longer depend on how zod reports union issues: the `grading` union and each entry of `questions` are validated member by member. Verified with zod 4.3.6, 4.4.3 and 4.6.7.

### Fixed

- `Essay` of `@mdq-format/core/solid`: a saved answer shows in the `<textarea>` of a server-rendered page. The markup carried the text in a `value` attribute, which a textarea ignores, and hydration did not set it.

### Added

- A diagnostic of a `.mdq.md` document (question or exam) has its source position too. A frontmatter field has the exact span of its YAML node, with columns. A part of the body (`stem`, `epilogue`, `answerKey`, the tag, `choices` and each choice, each blank, each pattern or ordering line, `instructions`, each `questions[i]`) has the lines of its block, with no columns. The parser fills a `SourceMap` (`parseQuestionDocument` and `parseExamDocument` take it as an optional last argument). A `ParseError` line counts from the first line of the file, not of the body, when the parser has a `SourceMap`.
- A diagnostic of a YAML or JSON document has its source position: `line`, `column`, `endLine` and `endColumn`, 1-based, the end exclusive. A path with no position of its own points at its closest ancestor, and the root at line 1. A YAML syntax error has the line and column of the YAML parser, a JSON one the line and column of `JSON.parse` when the engine writes them in the message.
- A question or an exam in YAML or JSON may hold a `$schema` string, as in mdq-py. `loadText` drops it from the document; the Zod schemas accept it (`SchemaUri`).
- `selectSeeded(seed)`: a `Select` for `resolveExam` that keeps the same questions of an `includeAll` for the same seed, as `select_seeded` in mdq-py (`docs/exam.md`, "Seeded selection"). A seed with U+0000 is a `RangeError`.
- The presented form (`docs/public-form.md`, "Presented form"): `presentation(question, seed, { shuffle? })` returns a `Presentation` (`publicForm()`, `toResponse()`, `toPresented()`) and `examPresentation(exam, seed)` an `ExamPresentation` (`publicForm()`, `toResponses()`, `toPresentedResponses()`). They are the free functions that stand for `BaseQuestion.presentation` and `Exam.presentation`. The labels come from a synchronous SHA-256 (`@noble/hashes`, a new dependency) that runs in the browser and in plain Node ESM. A seed with U+0000 is a `RangeError` (Python raises `ValueError`). The suite runs `examples/presentation.yaml`.
- A review mark has a third state, `partial`, for a score between 0 and 1: `ShortAnswer`, `Numeric` and each blank of `FillIn` set `data-key="partial"` and show a `Mark` of kind `partial` ("Partially correct", message `partial`). Before, any score below 1 was marked incorrect. `verdictOf(score)` gives the verdict of a score.
- `Ordering` shows the pool until the student answers, with a "Keep this order" button that takes the untouched order as the response. Its indent controls stop at the `maxLevel` of the public form, and its control names read text lines without their Markdown markup.
- Every Zod string schema with a pattern carries the `examples` of `schema/*.yaml` (`.meta({ examples })`), so a generated JSON Schema or OpenAPI document has an example that matches each pattern.
- `combineBlanks(question, response, manual)` gives the score of a fill-in response with the instructor score of each pending blank, keyed by blank id, combined by the question's strategy (`docs/question-types/fill-in.md`, "Blank scores"). It throws `ResponseError` for a malformed response, `NotAutoGradable` for a pending blank missing from `manual`, and a plain `RangeError` (not a `GradingError`) for a key that is not a pending blank or a score outside [0, 1].
- `scoreBlanks(question, response)` gives the `BlankScore` (`score` and `feedback`) of each blank of a fill-in response, keyed by blank id, with `null` for a pending blank. It throws `ResponseError` like `scoreResponse`, but not `NotAutoGradable`, so a host can show the settled blanks of a pending response. `QuestionScore.blanks` holds the same map for a settled fill-in response.
- `publicForm(question)` gives the question as a student may see it, without the answer key, feedback, comments, `author` and `meta` (`docs/public-form.md`). A numeric question gets its effective `domain` and `decimalPlaces`; an ordering question gets a sorted `pool` in place of `lines` and `extra`. Short-answer and ordering questions and each short answer blank carry their effective `unmatched`; a fill-in question has none of its own. An ordering question under `lenient` or `strict` carries `maxLevel`, the deepest level a student may set. A choice without an id throws `MissingIdError`. Types: `PublicQuestion` and one per question type.
- `correctResponses(question)` gives the responses that score 1, derived from the answer key. A fill-in question gives a record from blank id to the responses of that blank.
- `@mdq-format/core/solid`: SolidJS components, first the base ones (`Markdown`, `Score`, `Feedback`, `Mark`). They emit semantic `mdq-*` classes and keep state in `data-*` attributes. Text comes from a `Messages` dictionary (English by default, `ptBR` included), set by the optional `MdqProvider` or by the `messages` prop of each component. The `"solid"` export condition ships JSX for the consumer to compile.
- `MultipleChoice` in `@mdq-format/core/solid`: renders a `PublicMultipleChoiceQuestion` in `answer`, `readonly` or `review` mode. In review it marks the choices of `result.correct` and the wrong pick, with text for screen readers, and shows every feedback message of the result.
- `TrueFalse` in `@mdq-format/core/solid`: renders a `PublicTrueFalseQuestion` with one three-state toggle per statement (true, false, abstained). In review it marks each judged statement against `result.correct`. An abstained statement has no key in the response.
- `MultipleSelection` in `@mdq-format/core/solid`: renders a `PublicMultipleSelectionQuestion` with one checkbox per choice. In review it judges each choice by its ticked state against `result.correct`, so a correct choice left unticked is marked wrong.
- `ShortAnswer` in `@mdq-format/core/solid`: renders a `PublicShortAnswerQuestion` as one text input. It warns as the student types with `preAccept` and `preReject` (through `prevalidateText`), and in review it marks the verdict and lists the accepted answers. Also `Pending` and the `PendingResult` type for a response that waits for an instructor.
- `Numeric` and `NumericInput` in `@mdq-format/core/solid`: render a `PublicNumericQuestion` as one box with its unit. The box sends a response string only when the text is a valid response for the domain, and `null` otherwise. In review it marks the verdict from the score and shows the expected value.
- `Essay` in `@mdq-format/core/solid`: renders a `PublicEssayQuestion` as a text box, and shows the submitted text by `content` (Markdown, plain or code) outside `answer` mode. A pending result shows a badge and no feedback; the answer key is a second panel in review.
- `Code` in `@mdq-format/core/solid`: renders a `PublicCodeQuestion` as a code box that starts with the code of `template`, with the example regions of `publicTests` after the stem. Outside `answer` mode it shows the code in a block. A code response is pending in review (the component runs nothing); the reference solution is a second panel. `QuestionView` renders `code` questions with it.
- `FillIn` and `ChoiceSelect` in `@mdq-format/core/solid`: render a `PublicFillInQuestion` as a sentence with its blanks in place (a choice picker, a numeric box or a text box). A `[^slug]` is a blank only in the plain text of a paragraph, as the spec says. In review, `result.blanks` (from `scoreBlanks`) marks each blank as correct, partial, incorrect or pending (an empty blank has no mark) and lists the feedback of each blank under its label; `result.correct` (from `correctResponses`) lists the expected answers per blank. `FillInResult` extends `QuestionScore` with `correct`; `PendingFillInResult` takes `blanks` and `correct`, so a half-pending response still shows its settled blanks. Types: `FillInKey`.
- `Ordering` in `@mdq-format/core/solid`: renders a `PublicOrderingQuestion`. The student starts from the whole pool and orders it with buttons (move up, move down, leave out, use, and indent and outdent under `lenient` and `strict`) that have the line text in their names, with a polite live region that announces each change and the focus kept on the moved line. A line left out goes to a "Not used" list, which is how a distractor is dropped. A text answer stays a valid outline. `readonly` and `review` show the lines without controls; a review shows every accepted order and no per-line verdict, and its `result` may be pending (`unmatched: manual`).
- `QuestionView` in `@mdq-format/core/solid`: renders a question with the component of its `type`. A type it does not know gets a note instead.
- `css/plain.css` and `css/daisyui.css`: a `.mdq-markdown` block has no margin at its first and last child, and the feedback in daisyUI keeps the color of its box.
- Every component and `MdqProvider` take `locale` (`"en"` or `"pt-BR"`) to pick a shipped dictionary by name. Unlike `messages`, it survives the serialization of an Astro island's props.
- `mdq/css/plain.css` (minimal, functional styles) and `mdq/css/daisyui.css` (daisyUI 5, through the consumer's Tailwind v4 build).
- `package.json` has an `exports` map: `.`, `./solid` and `./css/*`.
- `load(source, {format, kind})` returns `{document, diagnostics}` for YAML, JSON or Markdown text, or a mapping. `parse` returns the raw document, `assertValid` throws `InvalidDocumentError` on an error diagnostic.
- Model rules beyond the Zod schemas (unique ids, regexes that compile, numeric answers, blank markers, ordering outlines, schedule fields). `validateDocument` and `load` report each one with its own diagnostic code.
- `lint(document)`, `lintQuestion` and `lintExam` report the `warning` and `info` diagnostics. `load` adds them to a valid document.
- `scoreResponse` scores every question type, `prevalidate` checks `preAccept` and `preReject`, and `scoreResponses` scores an exam. `gradingFor`, `shuffleFor`, `resolveQuestion`, `effectiveGrading` and `effectiveShuffle` apply the inheritance of an exam.
- A malformed response is a `ResponseError`. A multiple-selection or ordering response must be an array, not a string or a mapping.
- Numeric answers, responses and tolerances use exact arithmetic (new dependency `fraction.js`). No value is held as a `number`.
- Pattern matching for short-answer and fill-in questions: exact and inexact comparison (`matches`, `normalizeText`, `settleResponse`, `scoreText`) and regex patterns (allow-list of flags and syntax).
- `normalize(question)` gives the canonical form of a question. `withIds(document)` fills in choice ids and the positional `q<n>` ids of an exam. `automation(question)` and `blankAutomation(blank, unmatched)` give `automatic`, `semi-automatic` or `manual`.
- `resolveExam` replaces `include` and `includeAll` entries with the questions of a `QuestionBank`. Also `DictLoader`, `selectRandom`, `IncludeNotFoundError`, the `includeAll` query language (`parseQuery`, `Query`, `isStandardQuery`, `QuerySyntaxError`) and an `empty-include-all` warning.
- Exam parser: `parseExam`, `parseExamDocument` and `parseDocument`, which uses `isExam` to tell an exam from a question. It reads the H1 title, instructions, `===` and `---` question blocks, `include` and `includeAll`, `locale` and `author` inheritance, and the canonical `start` and `duration`.
- Parsers for short-answer, ordering and fill-in questions, and for the optional `## [answer-key]` section of an essay.
- `Diagnostic` and parser warnings (`redundant-id`, `detached-tag`, `setext-heading`, `malformed-separator`, `separator-before-include`). The parse functions take a list to append them to.
- `ParseError.code`, `ParseError.path` and `ParseError.line`. New errors: `YamlSyntaxError`, `ForeignChoiceMarkerError`, `UndefinedBlankError`, `InvalidDocumentError`, `MissingIdError` and `UnresolvedInclude`.
- `findUnicodeSpaces`, `reconstructBlocks`, `findForbiddenElements`, `findAnswerKeyForbiddenElements`, `findStrayChoiceMarkers`, `parseNumericAnswer` and `parseNumericString`.
- New dependency `yaml` (YAML 1.2 Core).
- `load` option `ids`: `"fill"` returns `withIds(document)`; an exam with `includeAll` gives an `unresolved-include-all` error.

### Changed

- The question format follows the new spec: the stem is every block before the body (no `preamble`), an essay's `input` is `content`, a numeric value takes an exponent, a choice marker is normalized with NFKC, tags are lower case, and a tag in the epilogue is `detached-tag`.
- The frontmatter and `load` read YAML 1.2 Core: `yes`, `no`, `2026-03-10` and `1:30` are strings, `010` is 10, scalar keys become strings, and a repeated key, a non-scalar key or a tag outside the Core schema is a `yaml-syntax-error`.
- A frontmatter key that is not a field of the question type is an `invalid-frontmatter-field` error. `id` in the frontmatter and as a slug is a `redundant-id` warning.
- The exam key `include-all` is now `includeAll`; `include-all` is an `unknown-include-field` error.
- A short-answer body always gives `accept` (a pattern on the tag line is one entry). `oneOf`, `regex` and `openEnded` are gone from the schema.
- A blank `[ ]` multiple-choice marker omits `score`. A marker outside the grammar of the type is a `ForeignChoiceMarkerError`.
- A numeric `answer` is a string when a number would lose the written value (`3/4`, `2.50`, an integer outside 32 bits), and it also accepts a string in the numeric body grammar. The domain is `decimal` when the absolute tolerance has a decimal point. A `unit` accepts any non-space characters except brackets and parentheses (`µm`, `°C`).
- Grammar whitespace is only space and tab. Another Unicode space is text, and a leading BOM is removed.
- Empty free-text fields (`comment`, `epilogue`, `answerKey`, `instructions`, feedback) are schema errors, and an empty frontmatter comment is not stored. `tags` must be unique and `weight` must be a number.
- A lone digit or symbol as a choice text gets a fixed id (`1` is `one`, `-` is `hyphen`).
- Parse error messages quote the source as Python `repr` does, so they match mdq-py.
- `DictLoader` indexes only the sources that `load` accepts as a question, and `resolveExam` applies the model rules (a shared question id is an error).
- `normalize()` gives what a render and parse give: it strips the spaces around choice texts, patterns and the `feedback` and `comment` of choices, patterns and ordering alternatives, fills `domain` and `decimalPlaces` of numeric questions and blanks and the `marker` of true/false statements, and puts a numeric `answer` in the form a render and parse keep (`"100"` becomes `100`, `"1.50e3"` stays a string). A whole number outside the 32-bit range counts as a float, since a JS number cannot tell `2` from `2.0`.
- A frontmatter `type` that disagrees with the body is one `parse-error` instead of `schema-error` entries. A frontmatter error is reported together with a body `parse-error`, in that order. The message of `invalid-frontmatter-field` says "an essay".

### Removed

- The `js-yaml` dependency. `loadYaml` throws `YamlLoadError` (and `DuplicateKeyError`, which extends it) instead of `YAMLException`.
- `splitFrontmatter`, `extractComment`, `loadFrontmatterYaml`, `normalizeTags`, `buildChoices`, `inferChoiceType`, `parseItem`, `splitListItems` and `BRACKET_ITEM_RE` are no longer exported. `loadYaml` reads YAML text.
- The `preamble` field of a question.

### Fixed

- An exam block with a frontmatter error and a parse error reports both: the frontmatter errors of the block (path `questions.<i>.<key>`) come with the parse error.
- The literal text of a regex body is normalized to NFC, run by run between escapes, so a body written in NFD matches an NFC response.
- `normalize` keeps a float numeric answer a float: a whole float is written `1e3`, not `1000.0`, and a missing `domain` is the inferred one (`"1e3"` is `decimal`, `1.0e+20` is `integer`).
- `isExam` ignores lines inside code blocks, so `# comment` in a fenced block no longer makes a question load as an exam.
- A trailing code line of Unicode whitespace (NBSP) is kept in the reconstructed text.
- An `[essay]` tag followed by `## [answer-key]` with no blank line in between is still an answer key.
