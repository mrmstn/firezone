# Firezone (Legacy) Revival Guide

This project is a legacy version (0.7.x) of Firezone. To bring it up to date and run it securely in a modern environment, follow these steps.

## 1. Infrastructure Updates

### Docker Images
The `Dockerfile.prod` and `Dockerfile.dev` files likely reference older Elixir/Erlang images.
**Action:** Update them to use:
*   Elixir: `1.15` or `1.16`
*   Erlang/OTP: `26` (Note: OTP 26 has stricter map sorting and SSL checks, which may require code adjustments).
*   Base OS: `debian:bookworm` or `ubuntu:22.04` (Jammy) or `24.04` (Noble).

**Example `Dockerfile.prod` update:**
```dockerfile
FROM elixir:1.16-otp-26 as builder
...
```

### CI/CD
The GitHub Actions in `.github/workflows` use version 3 actions (e.g., `actions/checkout@v3`).
**Action:** Update all workflows to use `@v4`.

## 2. Backend (Elixir)

### mix.exs
Update the Elixir version requirement in `apps/fz_http/mix.exs` and `apps/fz_vpn/mix.exs`:
```elixir
elixir: "~> 1.15"
```

### Dependencies
The project relies on several forks of libraries hosted on GitHub (e.g., `openid_connect`, `samly`).
**Action:**
1.  Check if the upstream repositories have merged the changes.
2.  If yes, switch to the Hex.pm version.
3.  If no, maintain the forks or pin them to specific commits to ensure reproducibility.

**Major Dependency Bumps:**
*   `phoenix`: Already at 1.7.0. Consider bumping to `~> 1.7.14`.
*   `phoenix_live_view`: Bump to `~> 0.20` or `~> 1.0.0-rc`. This will require checking for deprecations in the view templates (though 1.7 already laid the groundwork).

## 3. Frontend (Assets)

### Node.js
We have already updated the build process to replace the deprecated `node-sass` with `sass` (Dart Sass).
**Action:** Ensure your CI/CD or build environment uses Node.js 18 (LTS) or 20 (LTS).

### Vulnerabilities
Run `npm audit` in `apps/fz_http/assets`. We resolved the immediate build failure, but keeping dependencies updated is crucial.

## 4. Code & Security

### FzWall Injection Risk
We have patched `apps/fz_wall/lib/fz_wall/cli/helpers/nft.ex` to use `System.cmd/3` with argument lists instead of shell string interpolation. This prevents command injection attacks.

**Important Note:** The `NFT_PATH` configuration environment variable must now point to the executable only (e.g., `/usr/sbin/nft` or just `nft`). It cannot contain arguments (e.g., `sudo nft`) because `System.cmd/3` treats the first argument as the executable path. If you need sudo, ensure the container runs as root (standard for Firezone).

### OTP 26 Compatibility
If upgrading to Erlang OTP 26, watch out for:
*   Map key ordering changes (if tests rely on specific JSON order).
*   SSL/TLS defaults (more secure by default).
