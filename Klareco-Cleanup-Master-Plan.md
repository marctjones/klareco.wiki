# Klareco Cleanup Master Plan

# Klareco Cleanup Master Plan

## Goal

Clean up accumulated technical debt from exploration cycles and establish clear architecture documentation.

## Strategy

**Principle**: Default to NOT keeping things, explicitly choose what to keep.

## Phases (In Order)

### Phase 1: Document Current Plan
- Create clear CURRENT_PLAN.md describing multi-model semantic architecture
- Identify what M0/M1/M2/M3 actually means in current approach
- Document what's IN SCOPE vs OUT OF SCOPE

### Phase 2: Raw Data Preservation
- Inventory all untracked raw data files in `data/raw/`
- Identify which raw sources we want to keep (expensive to re-download)
- Organize raw data properly
- Delete raw data we don't need
- **CRITICAL**: These are NOT in git, so deletion is permanent

### Phase 3: Untracked Data Cleanup
- Clean up other untracked data files (indexes, caches, intermediate files)
- Organize or delete DBs
- Document what each data directory contains

### Phase 4: Model Preservation
- Inventory trained models in `models/`
- Identify which trained models we want to keep
- Delete obsolete models
- Document what each model is

### Phase 5: Wiki Reorganization
- Keep: General educational content (AI models, Esperanto grammar, training techniques)
- Keep: Background that informed decisions (even if we decided NOT to do it)
- Update: Current design and architecture pages
- Archive/Delete: Obsolete implementation approaches
- Integrate: Notes that should become wiki pages

### Phase 6: Issues/Notes Cleanup
- **Default: Close everything**
- Explicitly identify which issues to keep open
- Identify missing issues we need to create
- Integrate notes into wiki where appropriate
- Close all session notes and historical tracking

### Phase 7: Git Branch Migration
- Create new branch from scratch
- **Default: Don't move anything**
- Explicitly move over only files we want to keep
- Fix problems as we encounter them (create issues or fix immediately)
- Eventually rebase master onto this clean branch

## Inventory Summary

**Current State (From Analysis):**
- 72 Python scripts (estimate 52 to delete/archive)
- 33 Shell scripts (estimate 20 to delete/archive)
- 13 docs/ files (estimate 6 to delete/archive)
- 47 wiki pages (estimate 20+ to archive)
- 100+ open issues (estimate 60+ to close)
- Multiple data directories (many obsolete)

**Estimated Cleanup Impact:**
- 60-70% reduction in repository noise
- Clear focus on current multi-model architecture
- Single source of truth for plan

## Risk Mitigation

1. **Backup everything first** (full tar + git branch)
2. **Archive, don't delete** (initially)
3. **Test incrementally**
4. **Document decisions**
5. **Special care for untracked files** (no git safety net)