## Proxmox LXC Storage Management: TrueNAS SMB/CIFS Passthrough Guide

This guide details the standard procedure for mounting external network shares (TrueNAS SMB/CIFS) to a Proxmox host and passing them through to an unprivileged LXC container. This method ensures maximum security by allowing the Proxmox hypervisor to manage the network file system, while the LXC and its Docker containers safely consume local bind mounts.

### Phase 1: Mount the TrueNAS Share to the Proxmox Host

Before an unprivileged LXC can access network storage, the storage must first be mounted directly to the Proxmox bare-metal host.

1. Navigate to the Proxmox Web UI.
2. Select **Datacenter** in the left-hand navigation pane.
3. Go to **Storage** > **Add** > **SMB/CIFS**.
4. Configure the mount details:
   * **ID:** Enter a clear identifier without spaces (e.g., `TrueNAS-Media`). Proxmox will use this exact name to create the folder directory at `/mnt/pve/<ID>`.
   * **Server:** The IP address of your TrueNAS server (e.g., `10.92.20.10`).
   * **Username / Password:** Your TrueNAS credentials (e.g., `docker`).
   * **Share:** Click the dropdown to query TrueNAS. Select the target share from the populated list.
   * **Content:** Select **VZDump backup file** (or **Snippets**). 
   * **Nodes:** Leave as All (or select your specific node).
5. Click **Add**. 

**Important Note on the "Content" Type:** You must select *VZDump backup file* or *Snippets*. If you select *Disk image* or *Container*, Proxmox will assume this share is meant for hosting virtual machines and will attempt to format or write virtual disks to your TrueNAS dataset.

---

### Phase 2: Pass the Mount into the LXC (Bind Mounting)

Once the share is mounted to the host at `/mnt/pve/<ID>`, you must punch a hole through the LXC's isolation to pass the folder inside. There are two ways to accomplish this.

#### Option A: The CLI Method (Best for Single Mounts)
Use this method if you only need to add one or two directories quickly.

1. Select your **Proxmox Node** in the left navigation pane.
2. Click **Shell** to open the host terminal.
3. Execute the `pct set` command using the syntax below:

```bash
pct set <VMID> -mp<NUMBER> /mnt/pve/<PROXMOX_ID>,mp=<LXC_PATH>
```

**Example:**
```bash
pct set 100 -mp0 /mnt/pve/TrueNAS-Media,mp=/mnt/media
```
* **`<VMID>`**: The ID number of your LXC (e.g., `100`).
* **`-mp0`**: The mount point slot. Increment this for each new mount (`-mp1`, `-mp2`, etc.).
* **`/mnt/pve/TrueNAS-Media`**: The physical location of the mounted share on the Proxmox host.
* **`mp=/mnt/media`**: The destination path where the folder will appear *inside* the LXC.

#### Option B: The Configuration File Method (Best for Bulk Mounts)
Use this method if you are configuring a new container with multiple network shares.

1. Open the Proxmox Node Shell.
2. Open the LXC's configuration file using `nano`:
   ```bash
   nano /etc/pve/lxc/<VMID>.conf
   ```
3. Scroll to the bottom of the file and manually append your mount points. Increment the `mp` integer for each new line:
   ```text
   mp0: /mnt/pve/TrueNAS-Media,mp=/mnt/media
   mp1: /mnt/pve/TrueNAS-Downloads,mp=/mnt/downloads
   mp2: /mnt/pve/TrueNAS-Configs,mp=/mnt/configs
   ```
4. Save the file (`Ctrl+O`, `Enter`) and exit (`Ctrl+X`).

---

### Phase 3: Apply and Configure Docker

After assigning the mount points, you must reboot the LXC container to apply the new configuration.

1. In the Proxmox Web UI, select your LXC.
2. Click **Shutdown**, wait for the container to fully power off, and then click **Start**. 
3. Log into the LXC and verify the files are present:
   ```bash
   ls -l /mnt/media
   ```

Because the Proxmox hypervisor handles the network mounting, Docker treats these directories as standard local folders. Update your `docker-compose.yml` to use local bind mounts rather than using complex CIFS volume drivers:

```yaml
    volumes:
      - /mnt/media:/data/media
```

Or, if using named volumes mapped to local paths:

```yaml
volumes:
  vol_media:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /mnt/media
```