## [Unreleased]

### Breaking changes
- Update gem to support moj-frontend v13.x

  This updates the CSS to be compatible with the new, v13+, of moj-frontend

### Updates
- Add devsecops pre commit hooks

## [0.3.0] - 2026-09-30

- Add pod security context to deployment
- Add simplecov to flag low test coverage
- Update header to accept `service_name` and `service_url` to display the service name
- Update interruption card html to match moj-frontend documentation
- Fix bug so icons in alert are displaying correctly
- Allow alert to have no dismiss link

## [0.2.3] - 2026-08-05

- Fix release pipeline

## [0.2.2] - 2026-08-05

- Update to separate uat and prod deployments
- Add explicit resources to deployment

## [0.2.1] - 2026-07-21

- Update workflow so that release.yml will be triggered

## [0.2.0] - 2026-07-21

- Rename gemspec file to match name of gem
- Drop support for ruby v3.2 as it is EOL
- Pin github actions to specific versions and add to dependabot
- Update Ruby to 4.0.6

## [0.1.0] - 2026-07-07

- Initial release
