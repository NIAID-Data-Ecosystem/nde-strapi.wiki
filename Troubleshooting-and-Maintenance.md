## Common issues:

### Missing content:
Verify entry is published and not filtered by [permissions](https://github.com/NIAID-Data-Ecosystem/nde-strapi/wiki/api-routes)

### Build error:
Run 
```bash
yarn build --clean
rm -rf node_modules
# Re-install + build
```

## Maintenance
The staging/prod database is backed up daily.

