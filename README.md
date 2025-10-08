# AI Rules Test Repository

Test repository for ARM (AI Rules Manager) with grug-brained-dev rules.

## Repository Structure

### Legacy Format (v1.x)
- `rules/cursor/grug-brained-dev.mdc` - Cursor rules for grug-brained development
- `rules/amazonq/grug-brained-dev.md` - Amazon Q rules for grug-brained development
- `rules/copilot/grug-brained-dev.instructions.md` - GitHub Copilot instructions for grug-brained development

### Resource Format (v2.x+)
- `rulesets/grug-brained-dev.yml` - Ruleset specification with grug-brained principles
- `promptsets/code-review.yml` - Promptset specification for code review prompts

## Version History

- **v1.0.0** - Initial release with basic grug rules
- **v1.1.0** - Added task management rules
- **v1.0.1** - Bug fixes in grug rules
- **v2.0.0** - **BREAKING**: Introduced URF format with structured rules
- **v2.1.0** - Added clean code rules

## Resource Format Benefits

- **Structured Resources**: Consistent metadata and priority system for rulesets and promptsets
- **Multi-tool Support**: Single source compiles to cursor, amazonq, copilot formats
- **Priority Management**: Rulesets have explicit priority and enforcement levels
- **Scope Definition**: Rules specify which files they apply to
- **Unified Management**: Both rulesets and promptsets managed through same interface
