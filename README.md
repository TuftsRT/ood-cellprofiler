# CellProfiler Open OnDemand App

This repository contains an Open OnDemand Batch Connect app for running the
[CellProfiler](https://cellprofiler.org/) desktop GUI in an XFCE desktop
session on the Tufts HPC Slurm cluster.

The app starts a VNC desktop on a compute node, loads the
`cellprofiler/<version>` module, and opens CellProfiler. Users connect to it
from their browser through noVNC.

## Features

- Launches CellProfiler `4.2.6` in a lightweight XFCE desktop.
- Finds Slurm partitions, GPU types, CPU, memory, and wall-time limits when
  the form loads, through a shared resource-discovery partial.
- Warns when the selected GPU type is unavailable, and updates GPU, core,
  memory, and hour limits when the partition changes.
- Optional GPU request (specific type, `any`, or none for CPU partitions).
- Optional "Request priority start" checkbox that submits with
  `--qos=interactive` and limits the resource fields to that QOS.
- Optional email notification when the session starts.

## Repository Layout

- `manifest.yml`: Open OnDemand app metadata.
- `form.yml.erb`: Launch form.
- `form.js`: Browser logic for resource discovery, GPU availability warnings,
  and interactive-QOS limits.
- `submit.yml.erb`: Slurm submission template (time, CPUs, memory, partition,
  GPU `gres`/constraint, and QOS) using the `vnc` Batch Connect template.
- `template/before.sh.erb`: Exports the `module` function to the job.
- `template/script.sh.erb`: Starts XFCE, then loads and runs CellProfiler.
- `template/config/`: XFCE menu and terminal configuration used by the
  desktop session.
- `icon.png`: App icon.

## Requirements

- Open OnDemand with Batch Connect and VNC support (TurboVNC and websockify
  on the compute nodes).
- Slurm scheduler.
- XFCE (`xfce4-session`, `xfdesktop`, `xfconf-query`) and `dbus-launch` on the
  compute nodes.
- A `cellprofiler/<version>` module on the compute nodes.
- The shared site partials:
  - `/etc/ood/config/apps/dashboard/batch_connect/partials/resource_discovery.erb`
  - `/etc/ood/config/apps/dashboard/batch_connect/partials/partition_qos.rb`

## Usage

1. Choose a partition, wall time, cores, memory, and (optionally) a GPU type.
2. Set the VNC resolution and pick the CellProfiler version.
3. Optionally check **Request priority start** for a short, small session.
4. Launch, wait for the session to start, then click **Launch CellProfiler**
   to open the desktop in your browser.

## Site-Specific Configuration

These values are hardcoded for Tufts and need to be changed for another site:

- `form.yml.erb`: `cluster: "pax"`, the paths to the partials, and the
  version list.
- `submit.yml.erb`: `cluster: "pax"`, the email address domain
  (`@tufts.edu`), and the `partition_qos.rb` path.
- `template/script.sh.erb`: the `cellprofiler/<version>` module name.

To add a CellProfiler version, install the matching module and add it to the
`version` options in `form.yml.erb`.

## Troubleshooting

- **Desktop opens but CellProfiler does not appear**: check `output.log` in
  the session directory to confirm that `module load cellprofiler/<version>`
  succeeded on the compute node.
- **Session never starts**: the requested resources may exceed what the
  partition or the interactive QOS allows. Lower them or uncheck
  **Request priority start**.
- **Blank or broken desktop**: confirm XFCE and `dbus-launch` are installed
  on the compute node.

## License

MIT. See `LICENSE.txt`.
