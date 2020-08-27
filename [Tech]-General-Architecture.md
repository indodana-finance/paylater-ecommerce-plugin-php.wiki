# General Architecture

[[https://github.com/indodana/paylater-ecommerce-plugin-php/blob/add_generic_product_and_tech_docs/img/tech_general-architecture.png|alt=tech_general-architecture]]

## Terms and Definitions

- E-commerce (Woocommerce/Opencart/etc) Web: E-commerce framework’s front-end and back-end which powers the merchant’s online shop website
- E-commerce (Woocommerce/Opencart/etc) Plugin: E-commerce framework specific plugin (based on our [supported E-commerce Frameworks](https://indodana.gitbook.io/indodana-paylater/integrations/e-commerce-plugins) that is developed in order to facilitate merchants to integrate with Indodana PayLater
- Plugin Common Package: Centralization of common operations of Indodana PayLater. See [IndodanaCommon]([https://github.com/indodana/paylater-ecommerce-plugin-php/wiki/%5BDevelopment%5D-Features#indodanacommon](https://github.com/indodana/paylater-ecommerce-plugin-php/wiki/[Development]-Features#indodanacommon)) for more details
- PHP SDK: Used by Plugin Common Package to perform actual API call to [Indodana API](https://indodana.gitbook.io/indodana-paylater/integrations/api-reference)