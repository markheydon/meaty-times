# Scripts

## Keep (product and template)

| Script | Purpose |
| --- | --- |
| [`verify-no-em-dash.sh`](verify-no-em-dash.sh) | CI and local check for em dashes in scoped markdown |
| [`export-dev-cert-for-windows-host.sh`](export-dev-cert-for-windows-host.sh) | Export trusted ASP.NET HTTPS dev cert for Windows host trust (writes under `.local/`, gitignored) |

| Script | Purpose |
| --- | --- |
| [`Start-JekyllDocsSite.ps1`](Start-JekyllDocsSite.ps1) | Local Jekyll docs site (product) |

Optional stack removal scripts from the [full template](https://github.com/markheydon/csharp-oss-template-full) are not vendored in this product repo; Aspire and Spec Kit are in use here.