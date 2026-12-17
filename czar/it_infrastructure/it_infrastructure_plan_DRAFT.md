# Czar IT Infrastructure: Draft Plan

**Status:** DRAFT for review. Nothing has been installed, and nothing has been changed on Czar's network.
**Date:** 2026-12-17
**Scope:** Barebones management of about 200 Czar workstations. This is a side project with low priority.
**Budget:** Under $500 to build, under $250/month to run.

---

## 1. Goals (in priority order)

1. **Asset tracking:** know what machines exist, who has them, their Windows edition, and their warranty and age.
2. **Standardized imaging:** one base Windows image, deployed over the network.
3. **Group Policy:** domain sign-ins, plus per-team browser bookmarks, home page and restrictions.
4. **Patching:** Windows and third-party updates, with inventory and remote access.

## 2. Proposed stack (free/open-source)

| Function | Tool | Notes |
|---|---|---|
| Directory / Group Policy | **Samba AD domain controller** | One OU and security group per Marketing team. GPOs are managed from a Windows admin PC with RSAT (GPMC). Chrome/Edge settings need their ADMX templates loaded into the central store. |
| Imaging | **FOG Project** | PXE network imaging. One sysprepped base image. Per-team apps are added after imaging via GPO and winget scripts. |
| Asset tracking | **Snipe-IT** (lean) or **GLPI** | Snipe-IT is simpler for asset lifecycle and check-in/out. GLPI adds agent-based inventory and helpdesk but is heavier. Tactical RMM already provides live hardware/software inventory, which favours Snipe-IT. |
| Patching / inventory / remote | **Tactical RMM** (self-hosted) | Works on Windows Home and Pro. Needs a domain name, three subdomains (api / rmm / mesh) and a Let's Encrypt cert. Verify that its license terms cover internal business use (they are believed to). |
| Third-party apps | **winget** (via Tactical RMM scripts or GPO startup scripts) | Installs and updates per-team app lists. |

**Windows Home caveat:** Home machines can't join a domain, so they get Tactical RMM and asset tracking but no GPO. Upgrade to Pro case by case (see the cost table and open questions).

## 3. Hardware

| Machine | Role | Spec | Notes |
|---|---|---|---|
| Spare workstation 1 | Linux host: Samba AD DC on the host, with Tactical RMM in a KVM VM | 16 GB RAM, 256 GB SSD | 16 GB is enough (DC ~2 GB, TRMM VM 4–6 GB). |
| Spare workstation 2 | FOG server (+ Snipe-IT in Docker) | 16 GB RAM, 256 GB SSD + **new 1 TB drive** for images | Images are typically 20–40 GB each, so 1 TB holds plenty. |
| Later | Second DC | Any spare PC | See the redundancy risk in §7. |

Run the test setup in the office near a network drop. Production placement is decided later.

**Alternative for Tactical RMM:** a small cloud VPS (~$6–12/mo) instead of the VM. This avoids opening inbound ports at the office and lets off-site laptops check in. Still well under the monthly budget.

## 4. Phases

### Phase 0: Decide and prepare (no network changes)
- Answer the open questions in §6, especially the Windows edition count and DHCP ownership.
- Get approval (who signs off is itself an open question).
- Register or choose a domain name. Pick an AD realm as a subdomain (e.g. `ad.<czar-domain>`), not the bare public domain.
- Buy the 1 TB drive (plus a UPS and backup drive if approved).

### Phase 1: Asset tracking
- Stand up Snipe-IT (or GLPI) on Machine 2.
- Define asset fields: asset tag, serial, model, Windows edition, assigned user, team, location, purchase date, warranty end.
- Bulk-import an initial list (spreadsheet → CSV import).
- Label machines with asset tags as they are touched.

### Phase 2: Standardized imaging
- Install FOG on Machine 2 with the 1 TB drive mounted for `/images`.
- Agree a PXE approach with whoever owns DHCP: DHCP options 66/67, or FOG's dnsmasq proxyDHCP (which leaves the existing DHCP server alone). Handle both UEFI (`ipxe.efi`) and legacy (`undionly.kpxe`) clients.
- Build the reference image: Windows Pro, latest updates, baseline apps, no team-specific content. Then sysprep and capture.
- Test-deploy to 2–3 spare or test machines before any staff machine.
- Write a one-page "reimage a machine" runbook.

### Phase 3: Group Policy and domain sign-ins
- Install the Samba AD DC on Machine 1. Configure DNS (clients need to use the DC for AD DNS, or conditional forwarding from the existing DNS).
- Create OUs and groups per Marketing team, plus a Staging OU for newly joined machines.
- Load the Chrome/Edge ADMX templates. Build one GPO per team (bookmarks, home page, restrictions) and one baseline GPO for all machines.
- Pilot with one team (5–10 Pro machines) before rolling out further.
- Set up backups of Samba (`samba-tool domain backup`) and SYSVOL from the start.

### Phase 4: Patching, inventory and remote access
- Deploy Tactical RMM (VM on Machine 1, or a VPS). Set up DNS records and the Let's Encrypt cert (DNS challenge).
- Create patch policies: a pilot ring first, everyone else a few days later, with defined maintenance windows.
- Push agents via GPO (Pro) or a manual install / FOG post-image snippet (Home).
- Add winget scripts for third-party updates.

### Phase 5: Hardening and redundancy (later)
- Second DC. Note that Samba does not replicate SYSVOL, so plan rsync/robocopy sync.
- Off-site backups. Document a restore test.
- Review which machines are still on Home and budget their upgrades.

## 5. Build checklist

**Prep**
- [ ] Open questions in §6 answered
- [ ] Approval obtained
- [ ] Domain name chosen; AD realm and NetBIOS name decided
- [ ] Static IPs reserved for Machine 1, Machine 2 and the TRMM VM
- [ ] 1 TB drive purchased (UPS / backup drive if approved)
- [ ] Spare workstations wiped; Linux (Debian/Ubuntu LTS) installed

**Asset tracking**
- [ ] Snipe-IT installed and admin account secured
- [ ] Asset fields and categories defined
- [ ] Initial inventory imported
- [ ] Asset-tag labelling process agreed

**Imaging**
- [ ] FOG installed, `/images` on the 1 TB drive
- [ ] PXE method agreed with the DHCP owner and tested on an isolated port or VLAN first
- [ ] Reference image built, sysprepped, captured
- [ ] Test deploy to 2–3 machines succeeded (UEFI + legacy if both exist)
- [ ] Reimage runbook written

**Group Policy**
- [ ] Samba AD DC provisioned; DNS working
- [ ] OUs and groups per team created
- [ ] Admin PC with RSAT/GPMC; Chrome/Edge ADMX in the central store
- [ ] Baseline and per-team GPOs created
- [ ] Pilot team joined and verified
- [ ] DC backup job scheduled and one restore tested

**Patching / RMM**
- [ ] DNS records (api / rmm / mesh) and cert issued
- [ ] Tactical RMM installed; MFA on admin accounts
- [ ] Patch policies and rings defined
- [ ] Agents deployed to pilot, then everyone
- [ ] winget update scripts scheduled

## 6. Open questions

1. **Windows edition count:** how many of the ~200 machines are Home vs Pro? This drives the cost of the GPO phase heavily (see §8).
2. **Network and DHCP for PXE:** who runs DHCP and DNS today (router, firewall, ISP box, another server)? May we add PXE options, or should FOG use proxyDHCP? Are there VLANs? Is Secure Boot on (FOG's iPXE usually needs it off during imaging)?
3. **Who approves?** Who signs off on (a) the plan, (b) spending, (c) changes to the production network, (d) reimaging staff machines?
4. **Licensing for imaging:** how are the machines licensed (OEM digital licenses, retail, volume)? Reimaging with a single image is fine when the edition matches the machine's digital license, but confirm before mass deployment.
5. **Teams:** how many Marketing teams are there, and what exactly does each need (bookmarks, home page, restrictions, apps)? Who owns each list?
6. **Where does Tactical RMM live:** on-prem VM or a small VPS? Do any machines leave the office (laptops, remote staff)?
7. **Domain name:** use an existing Czar domain (subdomain) or register a new one? Who controls DNS for it?
8. **Existing identity:** is there any Microsoft 365 / Entra ID tenant? If so, consider whether Entra join plus Intune would be better than Samba AD long-term (it costs money per user, so it's outside this budget).
9. **Backups and power:** is a UPS and an off-site backup acceptable within budget?
10. **Admin access:** who besides you gets admin rights to each system, and how are those credentials stored?

## 7. Risks

- **Single domain controller:** if Machine 1 dies, domain sign-ins rely on cached credentials only. Mitigate with backups now and a second DC in Phase 5.
- **Samba SYSVOL not replicated:** a second DC needs a manual sync job.
- **Re-used desktops as servers:** no ECC memory or redundant disks. Keep backups, and consider a UPS.
- **PXE on the production network:** a misconfigured DHCP option can disrupt booting. Test on an isolated port or VLAN first.
- **Home edition share:** if many machines are Home, GPO coverage stays partial unless upgrades are funded.
- **Bus factor:** a side project run by one person. Keep runbooks in this folder.

## 8. Cost estimate

Prices are rough estimates to be checked before purchase.

**One-time (build)**

| Item | Est. cost | Required? |
|---|---|---|
| 2 spare workstations | $0 (re-used) | Yes |
| 1 TB drive for FOG images (SSD or HDD) | $50–70 | Yes |
| Domain name (if a new one is needed) | $10–20 (first year) | Probably |
| UPS for the two servers | $80–120 | Recommended |
| External backup drive (1–2 TB) | $50–70 | Recommended |
| Asset-tag labels | $15–25 | Recommended |
| Patch cables / small switch for test bench | $0–30 | Maybe |
| **Total** | **~$205–335** | Under the $500 cap |

**Not included:** Windows Home → Pro upgrades at about **$99 each** (retail). Even 3 upgrades would push past the $500 cap. They should be a separate, case-by-case budget line (open question 1).

**Monthly (run)**

| Item | Est. cost/month | Required? |
|---|---|---|
| Software (Samba, FOG, Snipe-IT/GLPI, Tactical RMM) | $0 | Yes |
| Domain renewal (amortized) | ~$1–2 | Probably |
| VPS for Tactical RMM (optional alternative to the VM) | $6–12 | Optional |
| Off-site backup storage (e.g. ~1 TB object storage) | $6–10 | Recommended |
| Power for two desktops running 24/7 | ~$10–25 | Yes |
| **Total** | **~$17–49** | Well under the $250 cap |

## 9. Next step

**Stop here for review.** Nothing proceeds until the open questions are answered and the plan is approved.
