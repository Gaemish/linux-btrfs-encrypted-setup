# linux-btrfs-encrypted-setup
This project documents the configuration and daily use of a Linux system utilizing full-disk encryption (LUKS) combined with the Btrfs filesystem. The setup emphasizes data security, snapshot-based recovery, and system resilience.
# Linux Encrypted Btrfs System (LUKS + Snapshot Management)

## Overview

This project documents the configuration and daily use of a Linux system utilizing full-disk encryption (LUKS) combined with the Btrfs filesystem. The setup emphasizes data security, snapshot-based recovery, and system resilience.

The system is used in a real-world desktop environment running Arch-based distributions (Manjaro, Garuda Linux).

---

## Objectives

* Secure system data using full-disk encryption (LUKS)
* Leverage Btrfs for advanced filesystem features
* Enable snapshot-based rollback and recovery
* Maintain a flexible and recoverable Linux environment
* Gain hands-on experience with modern Linux storage technologies

---

## System Environment

* Distribution: Arch-based (Manjaro, Garuda Linux)
* Storage: SSD with full-disk encryption
* Filesystem: Btrfs

---

## Encryption (LUKS)

* Full-disk encryption configured using LUKS
* Protects data at rest in case of device loss or unauthorized access
* Integrated into system boot process

---

## Btrfs Configuration

* Filesystem: Btrfs
* Subvolume structure used to separate system components
* Enables flexible data management and snapshot capabilities

### Typical Subvolume Layout

* `/` (root)
* `/home`
* Additional subvolumes for system organization and recovery

---

## Snapshot Management

* Utilized Btrfs snapshot functionality for system state preservation
* Created snapshots prior to major updates or system changes
* Performed snapshot-based rollback and recovery when needed

### Use Cases

* Recovery from failed system updates
* Restoring previous working system states
* Testing system changes with safe rollback capability

---

## System Maintenance & Workflow

* Regular system updates on Arch-based distributions
* Snapshot creation prior to updates to ensure recoverability
* Troubleshooting and recovery using snapshot rollback
* Monitoring system performance and filesystem behavior

---

## Key Features

* Full-disk encryption for data security
* Snapshot-based rollback and recovery
* Flexible filesystem management with Btrfs
* Resilient system design for experimentation and testing

---

## Troubleshooting & Lessons Learned

* Managing system recovery after failed updates
* Understanding Btrfs subvolume behavior
* Balancing performance and snapshot frequency
* Ensuring proper boot configuration with encrypted systems

---

## Future Improvements

* Automate snapshot creation and cleanup
* Integrate advanced snapshot tools (e.g., Snapper/Timeshift)
* Expand backup strategy beyond local snapshots
* Explore Btrfs send/receive for remote backups

---

## Summary

This project demonstrates hands-on experience with modern Linux storage technologies, including encryption and advanced filesystem features. It highlights practical system administration skills, particularly in system recovery, data protection, and maintaining a stable Linux environment.

---
