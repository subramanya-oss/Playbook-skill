# Claude Standards — Pure Reference Home Repository

A single, version-controlled source of truth for Claude Code skills, agent playbooks, profiles, rules and engineering standards.

**Design goal:** projects read this repository directly. Do not copy its contents into application repositories, create symlinks/junctions, install a plugin, or run project initialization scripts.

## 1. Recommended GitHub setup

1. Extract this ZIP.
2. Create an empty GitHub repository, for example `claude-standards`.
3. Push the extracted contents to its `main` branch.
4. Clone that repository to a stable local path:

```powershell
git clone https://github.com/YOUR_USERNAME/claude-standards.git "$HOME\claude-standards"
```

Use the same local path consistently. The examples below assume:

```text
C:\Users\<you>\claude-standards
```

## 2. One-time Claude Code user configuration

This is the only local setup. It is a manual edit, not a script, and it is done once per machine.

Open (or create):

```text
%USERPROFILE%\.claude\CLAUDE.md
```

Preserve any existing instructions. Add this line, replacing `<your-user>` with your Windows user folder:

```markdown
@C:/Users/<your-user>/claude-standards/CLAUDE.md
```

Use forward slashes. Do not put the path in quotes. Example:

```markdown
@C:/Users/alex/claude-standards/CLAUDE.md
```

On macOS/Linux, use the corresponding absolute path, for example:

```markdown
@/home/alex/claude-standards/CLAUDE.md
```

Claude Code imports this central file as user-level instructions. Because it is user-level configuration, it applies to projects opened by that Claude Code user on that machine.

If your global `CLAUDE.md` already contains instructions, append the import line; do not replace the file.

## 3. Use it from any existing project

No project initialization is required.

```powershell
cd D:\projects\my-existing-app
claude
```

The central instructions tell Claude to:
- inspect the current project before changing anything;
- identify the actual stack and application shape;
- find applicable profiles in the central repository;
- read the relevant standards, skill playbooks and agent role definitions directly from the central repository;
- keep project-specific facts and decisions in the project itself;
- never copy central standards into the project.

You do not need a project `CLAUDE.md` just to connect the central standards. If the project already has one, Claude Code loads it normally alongside the global instructions.

## 4. How to ask Claude to use a workflow

The central workflows are reference playbooks, not registered slash commands. Ask naturally, for example:

```text
Use the central project-audit playbook from my claude-standards repository.
```

```text
Use the central design-foundation playbook. Inspect the existing UI first;
do not replace the design without evidence and an approved plan.
```

```text
Implement this feature using the central implementation playbook,
then perform the independent review and correction workflow.
```

The central `CLAUDE.md` also tells Claude to select relevant playbooks automatically based on the task.

## 5. Updating the central standards

Update the central Git checkout:

```powershell
cd "$HOME\claude-standards"
git pull
```

Changes are available to the next Claude session because the global import points to that checkout. Restart an existing Claude session after changing central instructions if you want to ensure it reloads the updated context.

## 6. Project-specific information

Keep application-specific facts in the application repository, not in this shared home repository. A project may optionally maintain:

```text
my-app/
├── CLAUDE.md                 # project-only instructions, if needed
├── docs/
│   └── project-facts.md      # verified architecture, commands, contracts
└── ...
```

Do not add copied versions of central skills, profiles or standards. If a project has a `governance/project-config.json`, Claude should treat it as project metadata and validate it against the actual repository rather than trusting stale values.

## 7. Important Claude Code capability boundary

This pure-reference design does **not** register central playbooks as native `/skill-name` commands, nor does it register Markdown agent definitions as named custom subagents. Claude reads and follows those files as reference instructions. It can use available built-in subagent capabilities by passing the relevant role instructions when delegation is supported.

Native skills and named custom subagents require Claude Code to discover them from supported skill/agent locations (or a plugin/managed configuration). That would require registration or linking, which this design intentionally avoids.

Also, `CLAUDE.md` instructions guide model behaviour; they are not a security boundary or deterministic enforcement mechanism. Use tests, CI, permissions and explicit approval for actions that must be enforced.

## 8. Verify the connection

Open Claude Code in any project and ask:

```text
Show the path of the central engineering standards repository you loaded.
Summarize its project-detection procedure and list the central playbooks.
Do not modify any files.
```

You can also use `/memory` or `/context` (depending on your Claude Code version) to inspect loaded instructions and imported memory files.

## Repository update policy

- `main`: latest reviewed standards.
- Use Git tags for known-good baselines, e.g. `v1.0.0`.
- Keep project-specific decisions in each project.
- Avoid changing core standards to satisfy one project's exceptional constraint; create or update a profile when the rule is reusable.
