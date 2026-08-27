# Ceph Self-Healing: A Hands-On Failure Simulation

A follow-up to [ceph-handson](https://github.com/joshjan20/ceph-handson), this project answers the question that started that whole effort: what actually happens, mechanically, when a storage node fails?

📖 **Read the write-up:** [index.md](index.md) (or view it live via GitHub Pages once enabled)

## What's inside

- Taking a live Ceph node down on purpose and watching the cluster detect and report it
- Proving data stays fully accessible while a node is offline
- Watching the cluster automatically resync and self-heal once the node returns
- A grounded answer to "how does S3-style durability actually work under the hood"

## Related

- [ceph-handson](https://github.com/joshjan20/ceph-handson): the full cluster setup, including real troubleshooting (SSH keys, udev bugs, a Grafana cert issue, and more)
