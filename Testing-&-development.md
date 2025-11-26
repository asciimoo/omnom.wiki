Use [manage.sh](https://github.com/asciimoo/omnom/blob/master/manage.sh) to run tests or create test/production artifacts.

Currently the following commands are available:

```
help                 - Display help

Dependencies
------------------
install_js_deps      - Install or install frontend dependencies (required only for development)
install_test_deps    - Install or install test dependencies

Tests
-----
run_unit_tests       - Run unit tests
run_e2e_tests        - Run browser tests
start_test_server    - Launch test server

Build
-----
build_css            - Build css files
build_addon          - Build addon
build_test_addon     - Build test addon
build_addon_artifact - Build addon artifacts to distribute to addon stores
build_addon_doc      - Build addon/js module documentation

Other
-----
sync_translations    - Synchronize translations from weblate

```