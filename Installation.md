## Requirements
Before installing, make sure you have Frappe installed.

## Installation Steps
You can install this app using the [bench](https://github.com/frappe/bench) CLI:

```bash
cd $PATH_TO_YOUR_BENCH
bench get-app https://github.com/rareMaxim/frappe_msdoc_template --branch develop
bench --site my.site.net install-app frappe_msdoc_template
```