# Contributing

Thank you for helping to improve the B-FOREST SOPs. Field experience is especially useful: tell us where a step is
unclear, does not work in the field, or does not match the forms or the dashboard.

## Report a problem or suggest a change

* Open a [GitHub issue](https://github.com/FaunaFlora-IP/Bforest-SOP/issues).
* Give the SOP code (for example `NURSERY-002`), the step number, the language, what is wrong and what you suggest.
* Field team members without a GitHub account can send the same details to the B-FOREST team.

## Make a change

1. Create a branch from `main`, for example `fix/nursery-002-step-7`.
2. Edit the English page in `en/` first (the master), then the matching page in `id/`.
3. Run `quarto render` and check both languages.
4. Open a pull request that says what changed and why. Keep one topic per pull request.

## Writing style

* Short, numbered steps that start with a verb.
* Plain language that a field team can follow.
* Keep SOP codes, form numbers and table numbers as they are.

## Changes that affect the dashboard

If you change a form, a field name, a code list or an ID format, say so in the pull request. The B-FOREST dashboard
may need the same change.

## Data that must never be published

This repository is public. Do not add to files, issues or pull requests:

* names, signatures or identity numbers of landholders, staff or suppliers;
* planting-block IDs that contain a person's name, or block maps;
* coordinates of threatened species, camera traps or recorders;
* filled-in forms, passwords or access tokens.

Add photographs only with permission, and blur faces and vehicle number plates where needed.

## Licence of contributions

By contributing, you agree that your contribution is licensed under [CC BY 4.0](LICENSE).
