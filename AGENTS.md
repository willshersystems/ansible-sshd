# AGENTS.md - Developer instructions for the ansible-sshd role

## For end users

If you just want to use this role in a playbook, not change its code, *this file isn't for you.*
See [README.md](README.md) for role variables, usage examples, and supported platforms.
See [GitHub Issues](https://github.com/willshersystems/ansible-sshd/issues) to report a bug or request a feature.

## For developers

Follow these conventions when you change this role.
See [contributing.md](contributing.md) for the full contributor guide.

### Role conventions

- The role is `ansible-sshd` (collection `willshersystems.sshd`).
  User variables are prefixed `sshd_`, internal variables `__sshd_`.
- The role is licensed under LGPL-3.0.
  Do not add license headers to new files.
- The role fingerprint string is `willshersystems:ansible-sshd`.
- The role supports many platforms (EL 6-10, Fedora, Debian, Ubuntu, SUSE, Alpine, BSDs, AIX, and others) and old Ansible versions (`min_ansible_version: "2.9"` in `meta/main.yml`).
  Do not assume systemd, RPM, or a recent OpenSSH.
  Put OS-specific values in `vars/<Distribution>[_<Version>].yml` or `vars/<os_family>[_<major_version>].yml` (for example `RedHat_9.yml`), not in tasks.
- CI sets `ANSIBLE_INJECT_FACT_VARS=false`.
  Read facts as `ansible_facts['name']`, never as top-level `ansible_name` variables.

### Generated files - do NOT edit by hand

- `templates/sshd_config.j2` and `templates/sshd_config_snippet.j2` are generated from the fragments in `meta/` (`options_body`, `options_match`, and the `*.j2` files).
- The block between `# BEGIN GENERATED __sshd_option_vars` and `# END GENERATED __sshd_option_vars` in `vars/main.yml` is generated from `meta/options_body`.
- To add or change an sshd option, edit the `meta/` sources, run `python3 meta/make_option_lists`, and commit the result.
- Verify with `python3 meta/make_option_lists --check` (also a CI job).
  It also fails if an option in `meta/options_body` is missing from `meta/argument_specs.yml` (or the reverse), or if a variable validated in `tasks/assert_role_vars.yml` is not tested in `tests/tests_invalid_input.yml`.
- Do not edit `CHANGELOG.md` or `.README.html`; the release process generates them.

### Commit messages, PR titles, and PR descriptions

- The PR title and commit titles MUST follow Conventional Commits, checked by `commitlint` with `.commitlintrc.js`:
  `<type>(<optional scope>)<optional !>: <description>`.
- Types: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`, `tests`.
- The description must not be empty, must not end with `.`, and must not be in start-case, PascalCase, or UPPER CASE.
  Header and body lines must be at most 100 characters.
- The PR description follows `.github/pull_request_template.md`: "Enhancement:", "Reason:", "Result:", and optionally "Issue Tracker Tickets (Jira or BZ if any):".
- If AI substantially generated the code, add `Assisted-by: <agent> using model(s) <model and version>` to the commit message and PR body.

### Ansible tasks - `tasks/**/*.yml`

- Use FQCNs (`ansible.builtin.*`).
  Run `ansible-lint` and `yamllint --strict`.
- Tasks must be idempotent and support check mode.
- Keep new work behind `sshd_enable`, as in `tasks/main.yml`.
- `no_log`: this role has no `sshd_secure_logging` variable.
  Existing tasks use `no_log: "{{ ansible_verbosity < 3 }}"` to hide noisy output unless run with `-vvv`.
  Follow that pattern.
  If you add a task that handles secrets, add a `sshd_secure_logging: true` variable instead.
  NEVER use hardcoded `no_log: true`.
- Install packages only with `ansible.builtin.package`, and ALWAYS pass `use:` for OSTree:

  ```yaml
  use: "{{ (__sshd_is_ostree | d(false)) | ternary('ansible.posix.rhel_rpm_ostree', omit) }}"
  ```

  `__sshd_is_ostree` is set in `tasks/variables.yml`; do not set it again.
- `shell:` tasks: ALWAYS use `cmd` and `changed_when`.
  Do NOT use `executable: /bin/bash`: bash may be missing (for example on Alpine, BSD, and AIX), so write POSIX `sh`.
  Some shells fail on `set -o pipefail`, so enable it conditionally:

  ```sh
  if set -o | grep pipefail >/dev/null 2>&1; then
    set -o pipefail
  fi
  set -eu
  ```

- Collections are optional features, listed in `meta/collection-requirements.yml`: `ansible.posix` (OSTree), `community.general` (zypper on SUSE), and `fedora.linux_system_roles` (the `firewall` and `selinux` roles).
  Prefer `ansible.builtin` when it works.
  If you add a collection, also update `tests/requirements*.yml` and the "Optional requirements" section of `README.md`.
- Call other roles by FQCN, as in `tasks/firewall.yml`, and use a unique `loop_var` such as `sshd_item`.

### Handlers - `handlers/main.yml`

- Handlers use `listen:` topics (for example, `sshd_daemon_reload`).
  Keep the existing `when:` guards.

### Test playbooks - `tests/tests_*.yml`

- NEVER call the role with `include_role`, `import_role`, or `roles:`.
  ALWAYS use the wrapper:

  ```yaml
  - name: Run role
    ansible.builtin.include_tasks: tasks/run_role_with_clear_facts.yml
    vars:
      sshd_<parameter>: <value>
  ```

  The exceptions are `tests_invalid_input.yml` (also tests the `roles:` keyword) and `tests_firewall_selinux.yml`.
- CI runs the tests on localhost, so they change the real `/etc/ssh`.
  List the files the test changes in `__sshd_test_backup_files`, include `tasks/backup.yml` first and `tasks/restore.yml` last, and tag the restore `tests::cleanup`.
- Verify results with `assert`, and cover failure cases.
  Tests must be idempotent.
- Add a case to `tests/tests_invalid_input.yml` for every new validation.

### Templates - `templates/**/*.j2`

- Config file templates start with `{{ ansible_managed | comment }}`, then `{{ "willshersystems:ansible-sshd" | comment(prefix="", postfix="") }}`.
  For `sshd_config*.j2`, change `meta/01_ansible_head.j2` and regenerate.

### Variables - `defaults/`, `vars/`, `meta/argument_specs.yml`

- User variables with a definite default go in `defaults/main.yml`.
  Internal variables (`__sshd_*`) go in `vars/`.
- The `sshd_<OptionName>` variables use the exact CamelCase sshd keyword and have NO default.
  Declare them only in `meta/argument_specs.yml`, without `default:`, and guard with `is defined` in code.
- Document every new user-facing variable in `meta/argument_specs.yml` (type, default if any, description) and in `README.md`.
- `argument_specs.yml` checks types and shapes only.
  Put cross-field or multi-type checks in `tasks/assert_role_vars.yml`.
- A new platform needs a vars file, an entry in `meta/main.yml` and the `README.md` list, and a CI matrix entry in `.github/workflows/ansible-check.yml`.

### Python and documentation

- Follow PEP 8.
  `library/sr_fingerprint.py` must stay compatible with old Python (no f-strings).
- `README.md` documents each variable under a `####` heading, with examples.
  `markdownlint` and `codespell` run in CI.
