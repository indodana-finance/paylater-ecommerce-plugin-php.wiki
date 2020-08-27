1. Create a new Git tag with format `<plugin-name>-<version>`
   - `plugin-name` must have the format `<ecommerce-name>V<major-version>`
   - `version` must follows [Semantic Versioning](https://semver.org)

   Example: `MagentoV1-1.0.0`, `OpencartV2-1.3.2`, `WoocommerceV4-2.1.13`

2. A Github release will be automatically created
   
   > Make sure that `plugin-name` is registered on our [Github Release Workflow](https://github.com/indodana/paylater-ecommerce-plugin-php/blob/master/.github/workflows/release.yml). Else, this won't work

3. Include the link of zipped file on the release to [Indodana PayLater Documentation](https://indodana.gitbook.io/indodana-paylater/integrations/e-commerce-plugins) so that the merchant can download it
