# Thread pools

## twisted.reactor thread pool

### Configured ###

In pixelated/application.py, functions _start_in_multi_user_mode and start_user_agent_in_single_user_mode.

### Used ###

1. service/pixelated/resources/contacts_resource.py: [ContactsResource.render_GET](https://github.com/pixelated/pixelated-user-agent/blob/28341464bf5dd3d9a2600a2cf8a08ee411cf848c/service/pixelated/resources/contacts_resource.py#L30):

        d = deferToThread(lambda: _search_engine.contacts(query))

1. service/pixelated/resources/tags_resource.py: [TagsResource.render_GET](https://github.com/pixelated/pixelated-user-agent/blob/a919d12ddb7c688c2e7fb01b8768dab8be9f5c39/service/pixelated/resources/tags_resource.py#L29):

        d = deferToThread(lambda: _search_engine.tags(query=query, skip_default_tags=skip_default_tags))