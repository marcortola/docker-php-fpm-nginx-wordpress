# php-fpm-nginx-wordpress

The WordPress image published as `marcortola/php-fpm-nginx-wordpress:<php>` and `<php>-debug`,
built on the `marcortola/php-fpm-nginx` tags (marcortola/docker-php-fpm-nginx): `Dockerfile`,
`rootfs/` and the weekly rebuild in `.github/workflows/ci.yml`. The README is the reference for
the first-start install, subdirectory serving and non-root mode.

## Checks

- CI builds every PHP version and target and runs the root and non-root install checks on a
  pull request; leave that build to CI.

## Rules

- A merge to `main` publishes every tag, so a pull request keeps each tag runnable for the
  sites built on it.
- A change the base image's tags need lands in marcortola/docker-php-fpm-nginx first.
- Actions stay pinned by full commit SHA with the release as a comment.
- Commit titles follow Conventional Commits.

## Hardening

The image follows version 5.6.0 of the infrastructure hardening playbook
(`marcortola/boilerplates`, `saas/infrastructure/docs/hardening-playbook.md`).
