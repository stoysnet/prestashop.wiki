This repository is where our fork for Prestashop is located. We share all core changes to Prestashop, but we also need to avoid sending pull requests to the core devs that contain our modules, etc. The solution to this is we have added two branches `beta` and `stable` which contain proprietary modules, whereas the default branch like `1.6` does not contain the proprietary modules.


* `beta` is where features begin development (or in other feature branches)

* `stable` is where they are moved after they have been quality tested

* `1.6` is where commits that don't touch proprietary modules go upstream

