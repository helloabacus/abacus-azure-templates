# abacus-azure-templates

Public mirror of `deploy/azure/azuredeploy.json` and `deploy/azure/uiDefinition.json` from the **private** [`helloabacus/abacus-server`](https://github.com/helloabacus/abacus-server) repo.

This mirror exists for one reason: the Azure Portal's **Deploy to Azure** button fetches the template files anonymously from `raw.githubusercontent.com`, which 404s for private repos. The bootstrap scripts (which require auth) stay private and are pulled by the deployed VM with a GitHub PAT supplied as a parameter; only these two read-only template definitions live here in the open.

## Do not edit directly

These files are kept in sync by a GitHub Action in the private repo (`.github/workflows/sync-azure-templates.yml`). Any direct commits here will be overwritten on the next sync. Make changes to `deploy/azure/main.bicep` in the private repo, recompile with `az bicep build`, merge to `main`, and the workflow will mirror the result here.

## License

Same license as the parent repo.
