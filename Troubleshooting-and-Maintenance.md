

### 🟢 Health Check Endpoints
Use the following routes to monitor system health:
| ENV          | URL                                                    |
|--------------|--------------------------------------------------------|
| Development: | https://nde-dev.biothings.io/strapi/api/health         |
| Staging:     | https://data-staging.niaid.nih.gov/strapi/api/health   |
| Production:  | https://data.niaid.nih.gov/strapi/api/health           |

> **📝 Note:** The backend team has set up Slack alerts that trigger based on these health check URLs.


## Common issues:
### Missing content:
Verify entry is in a [viewable publication state](https://github.com/NIAID-Data-Ecosystem/nde-strapi/wiki/Workflow%3A-Creating-content#publication-states) and not filtered by [permissions.](https://github.com/NIAID-Data-Ecosystem/nde-strapi/wiki/Environments-and-Permissions#permissions)

### API Endpoint error:
Verify that the queried endpoint contains the correct publication state (e.g. `status=draft` or `status=published`).

### Build error:
Run 
```bash
yarn build --clean
rm -rf node_modules
# Re-install + build
```

## Maintenance
The staging/prod database is backed up daily.

