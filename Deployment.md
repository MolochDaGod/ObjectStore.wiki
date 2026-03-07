# Deployment

How to deploy ObjectStore and publish the NPM package.

---

## GitHub Pages (Primary — Static API)

ObjectStore is deployed via GitHub Pages for maximum availability.

**Live URL:** https://molochdagod.github.io/ObjectStore

### Deploy

Push to `main` — GitHub Actions deploys automatically:

```bash
git add .
git commit -m "feat: update ObjectStore data

Co-Authored-By: Oz <oz-agent@warp.dev>"
git push origin main
```

CDN propagation takes 1–5 minutes. Verify at:
- API: https://molochdagod.github.io/ObjectStore/api/v1/weapons.json
- Docs: https://molochdagod.github.io/ObjectStore/docs/
- Sprites: https://molochdagod.github.io/ObjectStore/SPRITE_DATABASE.html

---

## NPM Package Publishing

Publish `@grudgstudio/core` to the public NPM registry.

### First-Time Setup
```bash
npm login
```

### Publish
```bash
npm publish --access public
```

### Version Bumps
```bash
npm version patch  # 2.2.0 → 2.2.1 (bug fixes)
npm version minor  # 2.2.0 → 2.3.0 (new features)
npm version major  # 2.2.0 → 3.0.0 (breaking changes)
```

ObjectStore follows [Semantic Versioning](https://semver.org/).

---

## Vercel (Preview Deployments)

For testing branches before merging to `main`:

```bash
# Install CLI
npm i -g vercel

# Preview deploy
vercel

# Production deploy
vercel --prod
```

Preview URLs are auto-generated per branch/PR.

---

## Release Process

### 1. Update Version

Bump the version in `package.json` and any API JSON files that track versions.

### 2. Update CHANGELOG.md

```markdown
## [2.3.0] - 2026-03-07

### Added
- New feature description

### Changed
- Updated behavior

### Fixed
- Bug fix description
```

### 3. Create Git Tag

```bash
git tag -a "v2.3.0" -m "Release v2.3.0 - Description

Co-Authored-By: Oz <oz-agent@warp.dev>"
git push origin "v2.3.0"
```

### 4. Create GitHub Release

```bash
gh release create "v2.3.0" \
  --title "v2.3.0 - Release Title" \
  --notes "## What's New
- Feature 1
- Feature 2

**Deployment**: https://molochdagod.github.io/ObjectStore

Co-Authored-By: Oz <oz-agent@warp.dev>"
```

---

## Deployment Order (Multi-Project)

When releasing changes that affect the ecosystem:

1. **ObjectStore** — Deploy first (source of truth). Wait for CDN.
2. **GrudgeStudioNPM** — Publish after ObjectStore is live.
3. **Warlord-Crafting-Suite** — Update after SDK is published.
4. **Game Clients** (Unity/WebGL) — Deploy last.

---

## Post-Deployment Verification

```bash
# Check API
curl https://molochdagod.github.io/ObjectStore/api/v1/weapons.json

# PowerShell
Invoke-RestMethod https://molochdagod.github.io/ObjectStore/api/v1/weapons.json

# Check sprites
curl -I https://molochdagod.github.io/ObjectStore/icons/weapons_full/Sword_01.png
```

---

## Rollback

If something breaks after deployment:

```bash
# Revert the last commit
git revert HEAD
git push origin main

# Deprecate a bad NPM version
npm deprecate "@grudgstudio/core@2.3.0" "Rolled back — use 2.2.0"
```

---

## Release Checklist

### Pre-Release
- [ ] All tests pass
- [ ] CHANGELOG.md updated
- [ ] Version bumped in package.json
- [ ] Documentation updated
- [ ] Icons/sprites validated
- [ ] API endpoints tested

### Release
- [ ] Git tag created
- [ ] GitHub Release created
- [ ] Deployed to GitHub Pages
- [ ] NPM package published (if applicable)

### Post-Release
- [ ] Wiki updated
- [ ] Integration projects notified
- [ ] Dependent repos updated
- [ ] Monitor for issues

---

## Local Development Server

For offline development and testing:

```bash
node server.js
```

Runs at `http://localhost:3000` with:
- Full static file serving
- Asset search API (`/api/assets/search`)
- Asset lookup by UUID (`/api/assets/:uuid`)
- Category listing (`/api/assets/categories`)
- CORS enabled
