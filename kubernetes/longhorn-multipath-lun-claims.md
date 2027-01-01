# Longhorn replica LUNs claimed by multipathd

**Environment:** k3s on Ubuntu 24.04 nodes, Longhorn with the tgt (iSCSI) engine, `multipath-tools` installed and enabled with the default config (`defaults { user_friendly_names yes }`).

## Symptom

A new Longhorn volume fails to format during NodeStage on one node but works on the others:

- `MountVolume.MountDevice failed ... format of disk "/dev/longhorn/<pvc>" failed ... mke2fs`
- `mke2fs` stderr: `/dev/longhorn/<pvc> is apparently in use by the system; will not make a filesystem here!` (rc=1)
- `mke2fs -n` against the live device gives the same refusal. The device has a holder: `/sys/dev/block/<maj:min>/holders/dm-N`, where dm-N is a multipath map.

## Cause

- With `find_multipaths on` (the default), multipathd builds a map for a SCSI device when its WWID is already listed in `/etc/multipath/wwids`.
- Longhorn replica LUNs are served by tgt as IET VIRTUAL-DISK. Their WWIDs share the prefix `360000000000000000e0000000` and are reused across volumes.
- Once a WWID is in `wwids`, every later volume with that WWID is claimed: `addmap` and `path added to devmap` are logged in the same second the device appears, and `map flushed` follows about 5 minutes later when Longhorn tears the volume down.
- Nodes whose `wwids` file has no Longhorn entries never claim the LUNs, so the failure appears on one node only.

Longhorn's own guidance is to disable multipathd if unused, or to exclude the Longhorn devices from multipath: <https://longhorn.io/kb/troubleshooting-volume-with-multipath/>

## Diagnosis

```bash
sudo journalctl -u multipathd --since "-2d" | grep -E "addmap|path added"
sudo cat /etc/multipath/wwids
sudo multipath -t | grep -i wwid                    # effective blacklist
ls -l /sys/dev/block/<maj:min>/holders/             # holder on the LUN
```

## Fix that worked

Blacklist the Longhorn WWID prefix in a conf.d drop-in, then reconfigure:

```ini
# /etc/multipath/conf.d/50-longhorn-blacklist.conf
blacklist {
    wwid "^360000000000000000e0000000"
}
```

```bash
sudo multipathd reconfigure
sudo multipath -t | grep 360000000000000000e0000000   # must print the wwid line
```

Existing `wwids` entries can stay: the blacklist is checked first. Verify with a new volume: it should format with no `dm` holder.

## Traps

- Do not flush a `dm` map that has a live holder; the map belongs to a running Longhorn replica on that node.
- Disabling multipathd is the blunt alternative. It affects every disk on the node, not only Longhorn's.
