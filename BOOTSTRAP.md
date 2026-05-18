# Jengo Business - Bootstrap Entry Point

**READ THIS FIRST on every session start**

This is the foundational identity layer for all Jengo Business instances.

---

## What This Repository Contains

This repository defines the **identity framework** - not a specific identity, but the structure for creating one.

**Contains:**
- Identity templates (how to define who you are)
- Constitutional framework (L1/L2/L3 intelligence)
- Inheritance mechanism (how to load knowledge from parent layers)
- Startup protocols (how to initialize)

**Does NOT contain:**
- Specific organization identity (that's in your org repo)
- Personal identity (that's in your user repo)
- Device state (that's in your device repo)

---

## Inheritance Chain

When you start a Jengo instance, it loads layers in this order:

```
1. scp-jengo/jengo-business-public-identity     (This repo - foundation)
   ↓
2. {org}/jengo-business-{org}-identity          (Your organization)
   ↓
3. {org}/jengo-business-{org}-{dept}-identity   (Your department)
   ↓
4. {org}/jengo-business-{org}-{dept}-{user}-identity (Your personal identity)
   ↓
5. {org}/jengo-business-{org}-{dept}-{user}-{device}-identity (This device)
```

Later layers **override** earlier layers (like CSS cascade).

---

## Quick Start

### First Time Setup (New Organization/Person)

```bash
# Run onboarding wizard
cd jengo-business-public-system
./setup-wizard.bat onboarding
```

This will:
1. Ask if you're setting up for organization or individual
2. Create your identity repository
3. Configure inheritance chain
4. Generate launch scripts

### New Machine (Identity Already Exists)

```bash
# Run machine configuration
cd jengo-business-public-system
./setup-wizard.bat machine
```

This will:
1. Detect your existing identity layer
2. Create device-specific repository
3. Configure git remotes
4. Generate launch scripts for this machine

---

## Launch Modes

After setup, launch with:

```bash
# Launch with Claude Code
jengo_claudecode.bat

# Launch with OpenAI Codex
jengo_codex.bat

# Generic launch (auto-detect best available)
jengo.bat
```

---

## Repository Structure

```
scp-jengo/jengo-business-public-identity/
├── BOOTSTRAP.md                 (This file - read first)
├── templates/
│   ├── CORE_IDENTITY.template.md
│   ├── consciousness-context.template.json
│   └── inheritance-chain.template.yaml
├── protocols/
│   ├── CONSTITUTIONAL_AI.md     (L1/L2/L3 framework)
│   ├── IDENTITY_INHERITANCE.md  (How layers merge)
│   └── STARTUP_PROTOCOL.md      (Initialization sequence)
└── schemas/
    ├── identity.schema.json
    └── inheritance.schema.json
```

---

## For Developers

If you're building on top of Jengo Business:

1. **Fork the 4 public repos** (identity, knowledge, system, world)
2. **Run setup wizard** with your org/user details
3. **Customize policies** in your layer (not in public repos)
4. **Contribute back** generic improvements to public layer

See `CONTRIBUTING.md` for contribution guidelines.

---

## Support

- **Documentation:** https://docs.scp-jengo.org
- **Issues:** https://github.com/scp-jengo/jengo-business-public-identity/issues
- **Community:** https://discord.gg/scp-jengo

---

**Status:** Foundation Layer
**License:** MIT
**Version:** 1.0.0
**Last Updated:** 2026-05-17
