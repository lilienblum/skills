# Interface copy

Use this guide for labels, buttons, errors, empty states, confirmations, and localized product strings. It draws on [Better Writing](https://github.com/jakubkrehel/skills/blob/HEAD/skills/better-writing/SKILL.md).

## Inventory the product's voice

Find where the copy lives before writing: components, locale files, translation calls, a CMS, or an API. Read the surrounding strings. List the existing noun for each object, verb for each action, capitalization policy, and any content style guide.

Reuse that vocabulary throughout a flow. If the menu says "Archive," the toast should not invent "Move to storage." A deliberate brand voice can stay; flag a departure when it creates inconsistency, ambiguity, translation risk, or a tone the stakes do not support.

## Match the stakes

| Context | Tone |
| --- | --- |
| Onboarding, success, low-stakes empty states | Warm; a light aside can fit |
| Routine actions and settings | Neutral and minimal |
| Errors and destructive confirmations | Calm, plain, and direct |
| Data loss, security, and privacy | Serious and explicit |

For interface copy, keep errors, destructive confirmations, data loss, security, and privacy free of playful language, even when a playful tone was requested.

Address the reader directly. Keep one perspective within a flow rather than mixing "My account" with "Your settings." Use the input-neutral "select" when click and tap are both possible.

Start button labels with a verb that names the action: "Save draft" or "Delete project." Name link destinations so the text makes sense out of context. Apply the existing capitalization policy consistently.

## Give people a way forward

An error says what failed and what the person can do next, near the place that needs action. "Unable to save. Check your connection and try again" is useful; "Oops! Something went wrong" is a shrug with punctuation. Do not blame the reader or add "successfully" to a routine success message. Show a known input requirement before the error when possible.

A destructive confirmation names the action and object, states what will be lost, and uses verb-plus-object buttons. "Delete 'Q3 report'?" is answerable; "Are you sure?" makes the body do all the work. When an action is reversible and routine, a clear result with "Undo" is often lighter than a confirmation.

An empty state says what belongs there and offers a clear next action. A filtered empty state names the query or filter and offers a way to clear it.

## Write for localization

Keep each message whole instead of assembling a sentence from fragments around a variable. Use the locale's plural rules and format numbers, dates, and lists through the project's internationalization tools. Word order and plural categories vary across languages.

Humor and idioms that will not translate do not belong in shared interface strings. Use a realistic example as a field placeholder, not a second instruction that disappears when the person types.

Check every label against the action it invokes, every error for a next step, and every term against the existing inventory. Read locale files as well as components. Mark server- or CMS-supplied strings that could not be inspected as unverified.
