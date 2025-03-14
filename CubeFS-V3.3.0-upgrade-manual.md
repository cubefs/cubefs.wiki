# 1. Background

In this version, the format of the snapshot data sent by the raft leader of the metaPartition to followers has changed. When upgrading from a previous version to V3.3.0, compatibility with metaNode must be considered. Otherwise, issues may arise during the raft snapshot synchronization of metaPartition.

**Introduction to mp raft snapshot synchronization format versions:**

- **V0**: The format prior to V3.3.0.
- **V1**: The new format in V3.3.0, which adds transaction-related fields, a cursor field, and a format version field.

**Compatibility issues with metaPartition raft snapshot synchronization:**

- When a metaNode before V3.3.0 acts as a follower, it can only receive snapshots in the V0 format. If the leader sends snapshots in the V1 format, the follower will fail to recognize the new fields, resulting in snapshot synchronization failure.
- When V3.3.0 acts as a follower, the code has already considered compatibility and can receive snapshots in both V0 and V1 formats.
- When V3.3.0 acts as a leader, the snapshot format can be specified in the configuration file. See details below.

| No. | Leader Version/Snapshot Format | Follower Version | Can Follower Receive Snapshot? |
|:----|:-------------------------------|:------------------|:-------------------------------|
| 1   | Pre-V3.3.0 / V0                | Pre-V3.3.0        | Yes                            |
| 2   | Pre-V3.3.0 / V0                | V3.3.0            | Yes                            |
| 3   | V3.3.0 / V0                    | Pre-V3.3.0        | Yes                            |
| 4   | V3.3.0 / V1                    | Pre-V3.3.0        | Error, fails                   |
| 5   | V3.3.0 / V1                    | V3.3.0            | Yes                            |

Only scenario No. 4 will result in an error. Therefore, the key to the upgrade process is to avoid this situation, i.e., during the coexistence of old and new versions of metaNodes, ensure that the new version leader does not send snapshots in the V1 format.

# 2. Conditions for Applying This Upgrade Guide

The following conditions must all be met (AND relationship):

- Current running version: Less than V3.3.0
- Target upgrade version: V3.3.0, or future versions of V3.3.0 without specific upgrade requirements
- Transaction functionality has not been enabled (e.g., upgrading to V3.3.0, rolling back, and then upgrading again)

# 3. Upgrade Steps

Transaction functionality must not be enabled during the upgrade. It can only be enabled after the upgrade is complete.

**(1) Upgrade dataNode:**

Upgrade in the regular manner, no special requirements.

**(2) Upgrade metaNode**

1. Specify the raft snapshot format version as V0 in the metaNode configuration file, and upgrade all metaNodes one by one:

   - Modify the configuration file: Add the following line to the metaNode configuration file to specify the raft snapshot format version as V0:
     ```json
     "raftSyncSnapFormatVersion": 0,
     ```
   - Note: When upgrading through a continuous deployment platform, modify the configuration file via the configuration center.

   Other notes:

   - This configuration item only affects the snapshot format sent when acting as a leader. V3.3.0, when acting as a follower, can receive snapshots in both V0 and V1 formats without any configuration.
   - Specifying the raft snapshot format version as V0 ensures that the new version metaNode, when acting as a raft leader, sends snapshots in the old format (without sending new fields), allowing lower-version followers to receive snapshots normally.
   - The new version metaNode code has been designed for compatibility, allowing it to receive snapshots in the old format when acting as a follower.

2. After all metaNodes have been upgraded, specify the raft snapshot format version as V1 in the configuration file, and restart each metaNode to apply the changes:

   - Modify the configuration file: Remove the `"raftSyncSnapFormatVersion"` item from the metaNode configuration file, so that the raft snapshot format version defaults to V1.
   - Note: When upgrading through a continuous deployment platform, modify the configuration file via the configuration center.

   Other notes:

   - This step of modifying the configuration file and restarting is to ensure that mp synchronization uses the new format.
   - When the mp leader restarts and sends snapshots in the V1 format (including new fields), followers that have not yet restarted can still receive snapshots in both V0 and V1 formats, as V3.3.0 followers are designed to handle both formats.

After all restarts, metaNodes will use the new format for mp raft snapshot synchronization.

**(3) Upgrade master:**

Upgrade in the regular manner, no special requirements.

# 4. Rollback Steps

**(1) Disable transaction functionality for all volumes**

If the following conditions are met, you need to disable transaction functionality for all volumes on the master:

- The master has been upgraded to V3.3.0.
- Transaction functionality is enabled for some volumes.

If these conditions are not met, skip this step.

**(2) Rollback metaNode steps:**

1. Specify the raft snapshot format version as V0 in the metaNode configuration file, and restart all metaNodes one by one:

   - Modify the configuration file: Add the following line to the metaNode configuration file to specify the raft snapshot format version as V0:
     ```json
     "raftSyncSnapFormatVersion": 0,
     ```
   - Note: When upgrading through a continuous deployment platform, ensure that the configuration file modifications take effect.

2. Replace each metaNode with the old version one by one.

3. Modify the configuration file to remove the `"raftSyncSnapFormatVersion"` item.

   - When upgrading through a continuous deployment platform, modify the configuration file via the configuration center.

**(3) Rollback steps for other modules:**

Upgrade in the regular manner, no special requirements.

# 5. Testing Instructions

(1) Focus on the metaNode upgrade steps:

- During the coexistence of old and new versions of metaNodes: Ensure that snapshot synchronization does not result in errors, panics, or business issues.
- During the period when new version metaNodes are configured to send snapshots in the V1 format, and some have restarted while others have not: Ensure that snapshot synchronization does not result in errors, panics, or business issues.

(2) Test the upgrade and rollback of other modules:

- The descriptions in the upgrade and rollback steps, including the "regular manner, no special requirements" for non-metaNode modules, are expectations. Actual results need to be tested.

(3) Differentiate rollback scenarios based on whether transaction functionality has been enabled:

- After transaction functionality is enabled, new content will appear in the persisted metadata and mp raft snapshot synchronization. Therefore, rollback scenarios should be differentiated based on whether transaction functionality has been enabled.
- During the rollback process, pay attention not only to metaNodes but also to interactions between different modules to ensure there are no issues.

- All services use the configuration here. After modification, redeploy or restart on the continuous deployment platform to pull the new configuration.