# my-skill-101

`my-skill-101` is a small repository for custom Codex/Claude skills.

This project currently includes:
- `durian-identifier`: Identify durian type from an image and explain key characteristics.
- `it-internal-comms`: Write clear internal IT communication for manufacturing teams.

## Project Structure

```text
my-skill-101/
  README.md
  skills/
    durian-identifier/
      SKILL.md
      references/
    it-internal-comms/
      SKILL.md
      examples/
```

## Skills

### 1) durian-identifier
- Purpose: Detect possible durian variety from uploaded photos.
- Input: Durian image (whole fruit, opened fruit, or flesh).
- Output: Variety name, confidence level, and details like flavor, texture, season, and price tier.

Main file:
- `skills/durian-identifier/SKILL.md`

### 2) it-internal-comms
- Purpose: Create internal IT documents and messages.
- Use cases: Incident reports, escalation emails, weekly updates, monthly updates, leadership briefs.
- Focus: Clear communication with business and production impact.

Main file:
- `skills/it-internal-comms/SKILL.md`

## How to Use

1. Open the skill folder you want.
2. Read `SKILL.md`.
3. Follow the instructions in that file.
4. If needed, use templates or reference files inside `examples/` or `references/`.

## Requirements

- A Codex/Claude environment that supports skills.
- Basic Markdown editing.

## Contributing

1. Create or update a skill in `skills/<skill-name>/`.
2. Add a clear `SKILL.md`.
3. Add examples or references if helpful.
4. Update this `README.md` if you add a new skill.

## License

No license is defined yet. Add a `LICENSE` file if needed.
