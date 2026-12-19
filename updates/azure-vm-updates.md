# Azure VM Updates

Generated: 2026-12-19 05:49:10 UTC

Source: Azure Resource Graph patchassessmentresources. This report is read-only: it does not install patches and does not reboot VMs.

## Summary

| Metric | Value |
| --- | ---: |
| VMs with patch assessment | 23 |
| OK | 4 |
| Updates pending | 6 |
| Reboot pending | 0 |
| Assessment warnings/errors | 13 |
| Assessment not succeeded | 2 |
| VMs with Ubuntu ESM required patches | 11 |
| Costo mensual AZ acumulado | USD 1,215.62 |
| Total security updates | 1428 |
| Total critical updates | 0 |
| Total pending patches listed | 1444 |

## Automation and backups

| Metric | Value |
| --- | ---: |
| Published runbooks | 9 |
| Runbooks whose latest job completed | 5 |
| Runbooks whose latest job failed | 3 |
| Protected VMs | 0 |
| Backups reported healthy by Azure | 0 |
| Backups outside their RPO threshold | 0 |

## VM Detail

| VM | OS | Status | Security | Critical | Other | ESM | Reboot | Last assessment | Notes |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- | --- | --- |
| WebSrv-AppCoupon-srv | Linux | assessment_warning | 329 | 0 | 80 | 239 | False | 2026-12-18T04:15:25Z | 2 error/s reported. The latest 2 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| Webserver-Ar-Dev | Linux | assessment_warning | 272 | 0 | 0 | 272 | False | 2026-12-18T03:03:42Z | 1 error/s reported. The latest 1 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| snipe-inventario-srv | Linux | assessment_warning | 223 | 0 | 0 | 223 | False | 2026-12-18T10:32:47Z | 1 error/s reported. The latest 1 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| Greenpos-Chile-srv | Linux | assessment_warning | 211 | 0 | 0 | 211 | False | 2026-12-18T14:00:49Z | 1 error/s reported. The latest 1 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| FGARGv2 | Linux | assessment_warning | 206 | 0 | 0 | 206 | False | 2026-12-18T13:58:18Z | 1 error/s reported. The latest 1 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| middleware-integracion-prod-srv | Linux | updates_pending | 106 | 0 | 13 | 0 | False | 2026-12-18T21:41:14Z |  |
| salvemoslosglaciares-srv | Linux | assessment_warning | 21 | 0 | 0 | 11 | False | 2026-12-18T20:04:16Z | 1 error/s reported. The latest 1 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| migracion-hubspotmagma-srv | Linux | assessment_warning | 15 | 0 | 0 | 11 | False | 2026-12-18T14:07:33Z | 1 error/s reported. The latest 1 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| forms-magma-api-srv | Linux | assessment_warning | 12 | 0 | 0 | 2 | False | 2026-12-18T18:03:58Z | 1 error/s reported. The latest 1 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| middleware-integracion-srv | Linux | updates_pending | 9 | 0 | 13 | 0 | False | 2026-12-18T07:43:16Z |  |
| Dominga-HDD-VM | Linux | updates_pending | 9 | 0 | 0 | 0 | False | 2026-12-19T04:58:36Z |  |
| FGARG-v2-2024 | Linux | updates_pending | 9 | 0 | 0 | 0 | False | 2026-12-18T16:51:04Z |  |
| openvpn-gpandino | Linux | assessment_warning | 3 | 0 | 18 | 2 | False | 2026-12-17T13:20:32Z | 1 error/s reported. The latest 1 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| middleware-gui-srv | Linux | updates_pending | 1 | 0 | 0 | 0 | False | 2026-12-17T09:03:47Z |  |
| Monitores-Grafana-srv | Linux | assessment_warning | 1 | 0 | 0 | 1 | False | 2026-12-18T02:59:35Z | 1 error/s reported. The latest 1 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| snipeit-prod-srv | Linux | assessment_warning | 1 | 0 | 0 | 1 | False | 2026-12-17T05:07:59Z | 1 error/s reported. The latest 1 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| ADDI-2024-srv | Windows | updates_pending | 0 | 0 | 0 | 0 | False | 2026-12-18T14:51:34Z |  |
| devapp-greenpeace-cl-srv | Linux | assessment_attention | 0 | 0 | 0 | 0 | False | 2026-12-18T13:33:44Z | 2 error/s reported. The latest 2 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| UniFi-Controller-VM | Linux | assessment_attention | 0 | 0 | 0 | 0 | False | 2026-12-18T03:01:29Z | 2 error/s reported. The latest 2 error/s are shared in detail. To view all errors, review this log file on the machine: /var/log/azure/Mi... |
| datagpfr | Linux | ok | 0 | 0 | 0 | 0 | False | 2026-12-17T03:56:56Z |  |
| greenpos-colombia-srv | Linux | ok | 0 | 0 | 0 | 0 | False | 2026-12-19T00:12:05Z |  |
| middleware-staging | Linux | ok | 0 | 0 | 0 | 0 | False | 2026-12-17T05:02:08Z |  |
| netskope-publisher | Linux | ok | 0 | 0 | 0 | 0 | False | 2026-12-17T04:10:39Z |  |

## Notes

- `assessment_warning` usually means Azure completed the assessment but the Linux patch extension reported package-level errors. In this environment many are Ubuntu `Security-ESM` packages that require Ubuntu Pro/ESM or an OS upgrade path.
- `updates_pending` means Azure has assessed pending updates. This workflow does not apply them.
- Missing VMs are VMs without a recent Azure patch assessment result in Resource Graph.
