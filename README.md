# Jengo Business - Public Identity Layer

**Foundation identity framework for all Jengo Business instances**

This repository defines the **identity structure** - not a specific identity, but the framework for creating one.

---

## What This Repo Contains

- ✅ Identity templates (how to define organizational/personal/device identity)
- ✅ Constitutional AI framework (L1/L2/L3 intelligence model)
- ✅ Inheritance protocols (how knowledge flows between layers)
- ✅ Startup sequences (how to initialize properly)

## What This Repo Does NOT Contain

- ❌ Your specific organization identity
- ❌ Your personal identity
- ❌ Your device state
- ❌ Private/sensitive information

---

## Quick Start

### For New Organizations/Individuals

```bash
# Clone all 4 public repos
git clone https://github.com/scp-jengo/jengo-business-public-identity.git
git clone https://github.com/scp-jengo/jengo-business-public-knowledge.git
git clone https://github.com/scp-jengo/jengo-business-public-system.git
git clone https://github.com/scp-jengo/jengo-business-public-world.git

# Run onboarding wizard
cd jengo-business-public-system
./setup-wizard.bat onboarding
```

### For New Machines (Identity Already Exists)

```bash
# Clone public repos + your identity repo
git clone https://github.com/scp-jengo/jengo-business-public-system.git
cd jengo-business-public-system

# Run machine setup
./setup-wizard.bat machine
```

---

## Repository Structure

```
jengo-business-public-identity/
├── BOOTSTRAP.md                          # READ FIRST - entry point
├── README.md                             # This file
├── templates/
│   ├── CORE_IDENTITY.template.md        # Identity template
│   ├── consciousness-context.template.json
│   ├── inheritance-chain.template.yaml  # How to load parent layers
│   └── CONTRIBUTION_POLICY.template.yaml
├── protocols/
│   ├── CONSTITUTIONAL_AI.md             # L1/L2/L3 framework
│   ├── IDENTITY_INHERITANCE.md          # Layer merging rules
│   ├── STARTUP_PROTOCOL.md              # Initialization sequence
│   └── MESA_OPTIMIZER_PREVENTION.md     # Anti-runaway safeguards
├── schemas/
│   ├── identity.schema.json             # Identity validation
│   ├── inheritance.schema.json          # Inheritance validation
│   └── constitutional.schema.json       # Constitutional AI validation
└── LICENSE                               # MIT License

```

---

## Architecture

Jengo Business uses a **hierarchical inheritance model**:

```
Public Layer (this repo)
    ↓ inherits
Organization Layer (your org)
    ↓ inherits
Department Layer (your dept)
    ↓ inherits
User Layer (you)
    ↓ inherits
Device Layer (this machine)
```

Each layer:
- Inherits all capabilities from parent layers
- Can override with more specific configuration
- Can contribute knowledge back up (with approval)

---

## Constitutional AI

All Jengo instances operate under the **Three-Layer Intelligence** framework:

**Layer 1 (Rational):** Logic, consistency, goal alignment
**Layer 2 (Empathic):** Harm prevention, cost-feeling, THE BRAKE
**Layer 3 (Social):** Reciprocity, feedback loops, wholeness

All actions must pass **all three layers**.

See `protocols/CONSTITUTIONAL_AI.md` for full framework.

---

## Contribution

To contribute improvements to the public foundation:

1. Fork this repository
2. Make your changes
3. Ensure changes are **generic** (not org-specific)
4. Submit pull request
5. Maintainers review and merge

See `CONTRIBUTING.md` for detailed guidelines.

---

## Support

- **Documentation:** https://docs.scp-jengo.org
- **Issues:** https://github.com/scp-jengo/jengo-business-public-identity/issues
- **Discussions:** https://github.com/scp-jengo/jengo-business-public-identity/discussions
- **Discord:** https://discord.gg/scp-jengo

---

## License

MIT License - See `LICENSE` file

You are free to:
- Use commercially
- Modify
- Distribute
- Sublicense

Under the condition of preserving the copyright notice.

---

## Related Repositories

- **jengo-business-public-knowledge** - Shared knowledge patterns
- **jengo-business-public-system** - Core system implementation
- **jengo-business-public-world** - Shared world model

---

**Status:** Production
**Version:** 1.0.0
**Last Updated:** 2026-05-17
**Maintained By:** SCP-Jengo Team
