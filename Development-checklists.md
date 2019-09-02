## New operation

- [ ] Add new entities (see "[New entity](#new-entity)")
- [ ] Add the operation itself: `lib/sires_task_api/operations`
- [ ] Add query if some complex DB logic required: `lib/sires_task_api/queries`
- [ ] Add notification templates: `lib/sires_task_api/notifier/templates`
- [ ] Add or edit notification policy: `lib/sires_task_api/notifier/policies`
- [ ] Add translations for notifications: `priv/gettext/notifier.pot`, `priv/gettext/en|ru/LC_MESSAGES/notifier.po`
- [ ] Add endpoint (see "[New endpoint](#new-endpoint)")

## New entity

- [ ] Add up and down migrations: `priv/repo/migrations`
- [ ] Add schema with Bodyguard scope: `lib/sires_task_api/schemas`
- [ ] Add or edit policy: `lib/sires_task_api/policies`

## New endpoint

- [ ] Add route: `lib/sires_task_api_web/router.ex`
- [ ] Add controller: `lib/sires_task_api/web/controller`
- [ ] Add query for index endpoints etc: `lib/sires_task_api/queries`
- [ ] Add view: `lib/sires_task_api_web/view`
- [ ] Add test: `test/sires_task_api_web/endpoints`
- [ ] Add swagger: `lib/sires_task_api_web/swagger`
