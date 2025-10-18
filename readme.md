# Opentofu for Proxmox VE (PVE) — How to deploy

This guide shows how to setup OpenTofu for PVE.

## 1. Set up user role
```bash
pveum role add `$TofuRole$` -privs "Datastore.AllocateSpace Datastore.Audit Pool.Allocate Sys.Audit Sys.Console Sys.Modify VM.Allocate VM.Audit VM.Clone VM.Config.CDROM VM.Config.Cloudinit VM.Config.CPU VM.Config.Disk VM.Config.HWType VM.Config.Memory VM.Config.Network VM.Config.Options VM.Migrate VM.Monitor VM.PowerMgmt SDN.Use"
```
where:
- `$TofumRole$` is the name you want to give the role.

## 2. Add user
```bash
pveum user add `$TofuUser$`@pve
```
where:
- `$TofuUser$` is the name you want to give the user in 'pve' environment.

## 3. Add API token

```bash
pveum user token add $TofuUser$@pve `$TofuAPItoken$` --privsep 0
```
ehere:
- `$TofuAPItoken$` is the name you give the token. Avoid spaces and special characters.
- `--privsep 0` turns off special privileges.

### Troubleshooting
If you get an error such as "user XXX@pve has valid credentials but cannot retrieve user list, check privilege separation of api token’, check if special privileges are turned off. You can modify the value in the web interface, under ‘DataCenter’ -> ‘Permissions’ -> ‘API Tokens’ -> <token Name> and uncheck the box


