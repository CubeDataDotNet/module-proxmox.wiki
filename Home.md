Welcome to the module-proxmox wiki!

Instructions for VNC Usage:
`/*`
`For the first you need:`
`1. Create User group "VNC" –> Datacenter / Permissions / Group`
`2. Create new user -> Datacenter / Permissions / Users - select Group: "VNC", Realm: pve`
`3. Create new Role -> Datacenter / Permissions / Roles - select Name: "VNC", Privilegies: VM.Console (only)`
`3. Add permision to access VM -> Datacenter / Node / VM / Permissions / Add Group Permissions - select Group: "VNC", Role: "VNC"`
`*/`

Source this was adapted from: https://github.com/ZzAntares/ProxmoxVE/issues/17