# Overview
## Objectives
- Sync with git
- Red/Green, chroot setup for environment changes
- Backup kid's data
- setup video/games/apps/books scripts
- setup game emulation
- setup auto-download youtube videos from git repo db; host files on network?
- no/limited browser access
- lots of cli utilities and fun - sdf as inspiration
- bush into cli, not into gui

# ToDo -> Project

## Priority Recommendations

### Phase 1 (Start Here - Low Risk)
- Directory reorganization is mostly file moving
- Can be done incrementally and tested easily
- Provides foundation for other improvements

### Phase 2 (Next - Medium Risk)  
- Multi-user system adds value without major system changes
- Can be implemented and tested independently
- Improves usability significantly

### Phase 4 (High Value)
- Automated sync provides immediate operational benefits
- Reduces maintenance burden significantly
- Can be implemented without other phases

### Phase 3 (Advanced - High Risk)
- Chroot system is most complex
- Consider if simpler environment switching meets needs
- Could be deferred until other phases are stable

---

## Success Criteria

- [ ] Kids can still boot and use computers normally (no regression)
- [ ] Parents can easily log in when needed
- [ ] System updates happen automatically and safely
- [ ] Easy rollback if updates cause problems
- [ ] Reduced manual maintenance burden
- [ ] Better organization for future development