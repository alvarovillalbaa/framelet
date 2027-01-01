# Contributing to Framelet

Read [the repository instructions](AGENTS.md), [current evidence and known limits](README.md) and [the product contract](docs/specs/recorder.md) first. Keep each pull request focused on one change.

Keep recording and editing local. Preserve original media and retain partial packages on failure. Changes to trims or timing should include a small numerical case with expected source and edited intervals. Document camera alignment assumptions separately. Capture, device access, UI automation and signing each have distinct boundaries. Avoid incidental launches or replaying closed preview jobs.

## Review checklist

- Describe a reproducible problem or an observable documentation improvement. Include expected and actual behavior, the platform and any relevant tool versions. Use fictional examples and remove private information.
- Check the diff with `git diff --check`. For [the offline exercise](docs/launch/index.html), open the HTML locally in a browser. Try a narrow and a wide viewport, keyboard navigation and the interaction below. Keep the example standalone and free of external requests.
- With 6 seconds removed from the start and 3 from the end of take A, check that the timeline shows 21 seconds before and after swapping.
- Follow the repository’s Storage Guard and authorization boundaries for native work. List the checks that ran and any that remain unverified. Keep historical evidence intact and separate browser checks from native results.

[MIT license](LICENSE)
