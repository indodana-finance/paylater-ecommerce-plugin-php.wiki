## Directory Structure

For any ecommerce plugin, the directory structure will be:

```
PROJECT_DIR
├── PLUGIN_NAME
    ├── plugin
    ├── upload
    ├── vendor
    ├── composer.json
    ├── composer-lock.json
    ├── README.md
```

`PLUGIN_NAME` must be **lowercased** and has format `<ecommerce-name>v<major-version>`.   
Example: `woocommercev4`, `opencartv1`

To explain what each file/directory inside `PLUGIN_NAME` is used for:
- **plugin**: consists of plugin-related code (logic, UI, etc). The structure of this directory must resemble `upload` directory because, during the build, the content of this directory will be copied to `upload` directory. 
- **upload**: consists of files/directories that you will serve as building blocks of your ecommerce site
- **vendor**: consists of dependencies and it's `autoload`. During the build, `vendor` directory will be copied to somewhere inside `plugin` directory as the sibling of plugin's `autoload`
- **composer.json** & **composer-lock.json**: list of composer dependencies
- **README.md**: plugin's specific documentation

## Setup the Site

Please follow **README.md** for the specific ecommerce plugin for more details.

## Running the Site

We're using `Makefile` to install dependencies, build and run the site. Our conventions are:
```shell
# We'll be using Woocommerce V4 as the example

# Install dependencies. Format: <PLUGIN_NAME>-install-dependencies
$ make woocommercev4-install-dependencies

# Build. Format: <PLUGIN_NAME>-build
$ make woocommercev4-build

# Run. Format: <PLUGIN_NAME>-serve
$ make woocommercev4-serve
```

To simplify the development, we hardcoded the deployment port for each plugin to ensure that running multiple ecommerce sites not clashed:

| Plugin         | Port |
| -------------- | ---- |
| Opencart V1    | 6101 |
| Opencart V2    | 6102 |
| Woocommerce V3 | 6203 |
| Woocommerce V4 | 6204 |
| Magento V1     | 6301 |