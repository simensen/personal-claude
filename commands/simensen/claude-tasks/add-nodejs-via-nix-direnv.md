# PRD: Add Node.js via nix-direnv to Projects

## Overview

This document describes the process of setting up Node.js development environment using nix-direnv for consistent, reproducible development across team members and different machines.

## Problem Statement

Node.js projects often suffer from version inconsistencies across different development environments. Developers may have different Node.js versions installed, leading to compatibility issues, build failures, and "works on my machine" problems.

## Solution

Implement nix-direnv with Nix flakes to provide:

- Consistent Node.js and package manager versions
- Automatic environment activation when entering project directory
- Declarative, reproducible development environments
- No need for manual Node.js installation or version management tools

## Requirements

### Functional Requirements

1. **New Project Setup**: Create `.envrc` and `flake.nix` files for projects without existing Nix configuration
2. **Existing flake.nix Enhancement**: Modify existing `flake.nix` files to include Node.js when missing
3. **Package Manager Support**: Include both npm and pnpm options based on project needs
4. **Version Flexibility**: Support different Node.js versions (16, 18, 20, latest)

### Technical Requirements

1. **File Creation**:
   - `.envrc` with `use flake` directive
   - `flake.nix` with appropriate Node.js version and package manager

2. **Existing File Handling**:
   - Detect existing `flake.nix`
   - Parse buildInputs to check for Node.js presence
   - Add Node.js/pnpm without breaking existing configuration

## Implementation Steps

### Scenario 1: New Project (No existing flake.nix)

1. **Create .envrc**:

   ```bash
   echo "use flake" > .envrc
   ```

2. **Create flake.nix**:

   ```nix
   {
     description = "Node.js development environment";

     inputs = {
       nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
       flake-utils.url = "github:numtide/flake-utils";
     };

     outputs = { self, nixpkgs, flake-utils }:
       flake-utils.lib.eachDefaultSystem (system:
         let
           pkgs = nixpkgs.legacyPackages.${system};
         in
         {
           devShells.default = pkgs.mkShell {
             buildInputs = with pkgs; [
               nodejs_20
               pnpm
             ];

             shellHook = ''
               echo "Node.js development environment loaded"
               echo "Node.js version: $(node --version)"
               echo "pnpm version: $(pnpm --version)"
             '';
           };
         });
   }
   ```

3. **Update .gitignore**:
   - Check if `.gitignore` exists in project root
   - If missing, create new `.gitignore` with `.direnv` entry
   - If exists, check if `.direnv` is already ignored
   - If not present, append `.direnv` to existing `.gitignore`
   
   ```bash
   # Check and create/update .gitignore
   if [ ! -f .gitignore ]; then
     echo ".direnv" > .gitignore
   elif ! grep -q "^\.direnv$" .gitignore; then
     echo ".direnv" >> .gitignore
   fi
   ```

### Scenario 2: Existing flake.nix without Node.js

1. **Check for .envrc**:
   - If missing, create with `use flake`
   - If exists but doesn't contain `use flake`, add it

2. **Update .gitignore**:
   - Check if `.gitignore` exists in project root
   - If missing, create new `.gitignore` with `.direnv` entry
   - If exists, verify `.direnv` is not already present
   - Append `.direnv` to .gitignore only if missing
   
   ```bash
   # Ensure .direnv is ignored
   if [ ! -f .gitignore ]; then
     echo ".direnv" > .gitignore
   elif ! grep -q "^\.direnv$" .gitignore; then
     echo ".direnv" >> .gitignore
   fi
   ```

3. **Modify existing flake.nix**:
   - Parse existing buildInputs
   - Add `nodejs_20` and `pnpm` to buildInputs list
   - Preserve existing packages and configuration
   - Add shellHook if missing, or extend existing one

### Scenario 3: Existing flake.nix with Node.js

1. **Validate Configuration**:
   - Check Node.js version compatibility
   - Ensure package manager is included
   - Verify .envrc exists and is correct
   - **Validate .gitignore Configuration**:
     - Confirm `.gitignore` exists in project root
     - Verify `.direnv` entry is present and correctly formatted
     - Check for common variations (`.direnv/`, `/.direnv`, etc.)
     - Ensure no conflicts with existing ignore patterns

## Acceptance Criteria

### Must Have

- [ ] Creates functional `.envrc` file
- [ ] Creates or modifies `flake.nix` with Node.js support
- [ ] Preserves existing flake configuration when modifying
- [ ] Includes appropriate package manager (npm/pnpm)
- [ ] **Properly manages .gitignore**:
  - [ ] Creates `.gitignore` if missing
  - [ ] Adds `.direnv` entry without duplicates
  - [ ] Preserves existing .gitignore content and formatting
- [ ] Works with nix-direnv when entering directory

### Should Have

- [ ] Detects project's package manager preference (package-lock.json vs pnpm-lock.yaml)
- [ ] Supports Node.js version specification
- [ ] Provides helpful shellHook output
- [ ] Handles edge cases (malformed flake.nix, permission issues)

### Could Have

- [ ] Auto-detects required Node.js version from package.json engines field
- [ ] Supports additional Node.js tools (yarn, bun, etc.)
- [ ] Includes development tools (eslint, typescript) based on project dependencies

## Test Cases

1. **New Project**: Empty directory → functional nix-direnv setup
2. **Existing Non-Nix Project**: package.json exists → adds Nix without breaking npm workflow
3. **Existing Nix Project**: flake.nix exists but no Node.js → adds Node.js to existing setup
4. **Complete Nix Project**: everything exists → validates and reports status
5. **Gitignore Edge Cases**:
   - Project with no .gitignore → creates new .gitignore with .direnv
   - Project with .gitignore but no .direnv entry → adds .direnv entry
   - Project with .gitignore containing .direnv → no changes made
   - Project with malformed .gitignore → handles gracefully without corruption

## Success Metrics

- Developer can enter project directory and have correct Node.js version available
- No manual Node.js installation required
- Consistent behavior across different machines
- Zero conflicts with existing project configuration

## Dependencies

- nix package manager installed on developer machine
- nix-direnv extension configured
- Basic understanding of Nix flakes (for maintenance)

## Risks and Mitigations

| Risk                             | Impact | Mitigation                                         |
| -------------------------------- | ------ | -------------------------------------------------- |
| Existing flake.nix corruption    | High   | Always backup before modification, validate syntax |
| Wrong Node.js version            | Medium | Allow version specification, default to LTS        |
| Developer unfamiliarity with Nix | Low    | Provide clear documentation and examples           |

