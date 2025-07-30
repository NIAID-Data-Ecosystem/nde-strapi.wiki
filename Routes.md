## Environment Routes

The following table lists the URLs for accessing the Strapi Admin Panel and the associated API base URLs for each environment.

| NIAID Data Ecosystem Environment | Admin Panel URL                                                           | API Base URL                                                                            |
|-------------|---------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| Production  | [strapi.nde.biothings.io](https://strapi.nde.biothings.io/admin)          | [data.niaid.nih.gov/strapi/api](https://data.niaid.nih.gov/strapi/api)                  |
| Staging     | [strapi.nde.biothings.io](https://strapi.nde.biothings.io/admin)          | [data-staging.niaid.nih.gov/strapi/api](https://data-staging.niaid.nih.gov/strapi/api)  |
| Development | [strapi.nde-dev.biothings.io](https://strapi.nde-dev.biothings.io/admin)  | [nde-dev.biothings.io/strapi/api](https://nde-dev.biothings.io/strapi/api)              |

📝 **The staging and production environments share a strapi application and database**.
[Additional configuration information for the NIAID Data Ecosystem can be found here](https://github.com/NIAID-Data-Ecosystem/nde-portal/wiki/Configuring-your-environment).

### 📈 Check system health:

Refer to [this table for health check endpoints for each environment](https://github.com/NIAID-Data-Ecosystem/nde-strapi/wiki/Troubleshooting-and-Maintenance#-health-check-endpoints).


## API Routes

For a full list of api routes, see [content-types](Content-Types-(Schema)).

### Permissions
Strapi automatically provides an API to query your data but must be enabled by navigating to `Settings` > `Roles` > `Public` (for public routes) and `Settings` > `Roles` > `Authenticated` (for routes that require authentication) that you wish to enable.

![Example of permissions list](https://github.com/NIAID-Data-Ecosystem/nde-strapi/assets/25373313/ba4328b9-87be-4500-aa17-a011dd10f74f)

---

## 📖 Relevant Strapi Documentation
- [REST API reference](https://docs.strapi.io/cms/api/rest)