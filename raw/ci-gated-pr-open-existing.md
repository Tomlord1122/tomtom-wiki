# Existing integration PR

When `gh pr create` says a pull request for the integration branch into the default branch already exists, the push already landed on that open PR. Do not open a second PR.

1. `gh pr view <number> --json state,title,url,headRefOid` and match `headRefOid` to the SHA just pushed.
2. Write the updated body to a file. Pass `--body-file` to `gh pr edit`.
3. Do not inline the body as `gh pr edit --body "$(cat <<'EOF' ...)"`. An apostrophe in the body makes `sh` stop with `unexpected EOF while looking for matching`, and the edit never runs.
