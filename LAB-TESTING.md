# Lab testing: DR planned failover

This file exists only on `test/dr-planned-failover-lab`. It is a handoff for the lab run and
must not go upstream.

## What this branch contains

`upstream/master` plus two branches, each meant to become its own upstream PR:

| Branch | Change | Upstream reference |
| --- | --- | --- |
| `feature/774-dr-planned-failover` | New `planned_fail_over` tag in the `disaster_recovery` role, its own pause prompt, README section, changelog fragment | oVirt/ovirt-ansible-collection#774 |
| `fix/dr-running-vms-list` | The saved list of running VMs was always empty; a leftover list from another direction was reused | no issue filed yet |

Nothing here has run against a real engine. Both changes were checked with ansible-lint and
with the role's oVirt modules replaced by stubs, on ansible-core 2.16.

## Lab needed

- Two engines ("primary", "secondary"), one host each. Nested VMs are fine.
- One NFS export or iSCSI LUN that both sites can reach. Real replication is not required:
  the planned flow removes the domain from the primary before the pause, so the same storage
  can be imported on the secondary.
- At least one data domain with three small VMs: one highly available and running, one plain
  and running, one shut down.
- ansible-core 2.14 to 2.18 on the machine that runs the playbook. See "Known, not addressed".
- A mapping var file (`ovirt-dr generate`, then edit) and a passwords file.

Install the branch as the collection, for example:

```console
$ ansible-galaxy collection install git+https://github.com/skywalkw3r/ovirt-ansible-collection.git,test/dr-planned-failover-lab --force
```

## Test cases

Run from an interactive terminal; the pause needs one.

1. **Planned failover, primary to secondary**
   `ansible-playbook dr_play.yml -t planned_fail_over` (defaults: `dr_source_map=primary`, `dr_target_host=secondary`)
   - The VMs on the primary are shut down and the mapped storage domains are removed from it. The data stays on the storage.
   - The prompt `[Planned Failover Replication Switch] ...` appears and names both setups.
   - After ENTER the domains are imported on the secondary and the templates and VMs are registered.
   - The two VMs which were running are started, the highly available one first. The VM which was down stays down.
   - The `dr_running_vms` file (default `/tmp/ovirt_dr_running_vm_list`) is gone at the end.
2. **Fail back, secondary to primary**: `./ovirt-dr failback`. Same checks in the other direction, with the old prompt `[Failback Replication Sync] ...`.
3. **Repeat an unfinished run**: start case 1, abort at the pause (Ctrl+C, then A), run it again.
   - A message says the saved list from the first run is kept, with its timestamp.
   - The VMs from the first run are started although they were already down when the second run began.
4. **Leftover list from the other direction**: abort a fail back at the pause, bring the VMs back up by hand, then run case 1.
   - No "Keeping the list" message. The VMs which are running on the primary now are the ones that get started.
5. **Unchanged tags**: `-t fail_over` and `-t clean_engine` behave as on `master`.
6. **Read-only source (the reporter's case, needs real replication)**: switch the replication during the pause so that the primary LUN becomes read-only, then continue.

## Questions the lab has to answer

- After case 1, are VMs started twice? `recover_engine.yml` starts registered VMs whose OVF says `up`,
  then `run_unregistered_entities.yml` starts the saved list. With the stubs both happen. On a real
  engine the OVF is probably updated after the shutdown and says `down`, which would make the saved
  list the only thing that starts VMs. If so, before the list fix no VM was started at all after a fail back.
- Does `clean/update_ovf_store.yml` ever do anything? It loops with `storage` but the update task
  reads `iscsi_storage`, which is not defined there, and its search uses `storage.name=` for a
  storage domain. Check whether the task is skipped, fails, or works.
- Is the wording of the new prompt clear enough for a storage administrator?

## Known, not addressed

- ansible-core 2.19 and later: the role stops early because it uses strings as conditions
  (`dr_force: "True"` and similar). `master` fails there too, earlier. Not part of these branches.
- The `ovirt-dr` script has no planned failover action. `fail_over.py` and `fail_back.py` are also
  changed by oVirt/ovirt-ansible-collection#806, so that was left out to avoid conflicts.

## After the lab run

- Add a `Tested on oVirt Engine <version> (<OS>).` line to both commits.
- Once the issue for the list fix exists, add `Fixes: #<number>` to that commit and rename its
  changelog fragment to start with the number.
- Decide between `Refs: #774` and `Fixes: #774` on the planned failover commit.
- Open the two PRs from `feature/774-dr-planned-failover` and `fix/dr-running-vms-list`, not from this branch.
- File the issue for the list fix before its PR. Nothing has been posted upstream yet.
- When the planned failover PR is opened, post the workaround comment on issue 774. Its wording still needs approval.
