# Shiken

**Shiken** is pronounced *shee-ken* (試験), Japanese for “test” or “exam.”

A visual test studio for building, organizing, running, and reviewing UI test suites with [autopilot](https://github.com/ajinasokan/autopilot).

## Starting idea

- Build editable test flows from actions, assertions, variables, and conditional branches.
- Group reusable flows into suites and run them on simulators or devices.
- Inspect each run visually, including screenshots and failures.
- Optionally record an app session to draft steps, then refine the flow in the editor.

The recorder is an authoring aid; the visual flow editor is the core of the product. This repository is a fresh exploration, separate from Blackbox.

## Example flow

Here's how a sign-in test would work in the proposed editor.

1. Enter an email address, leave the password empty and tap Sign in.
2. Check that the password field shows a validation message.
3. Fill in the password from a test variable and tap Sign in again.
4. Check that the home screen opens.

If the last check fails, the run view would show the screenshot from that
step alongside the expected result.

## License

MIT
