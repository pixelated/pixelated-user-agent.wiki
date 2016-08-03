# Thread pools

## twisted.reactor thread pool

### Configured ###

In pixelated/application.py, functions _start_in_multi_user_mode and start_user_agent_in_single_user_mode.

### Used ###

1. service/pixelated/resources/contacts_resource.py: ContactsResource.render_GET:

        d = deferToThread(lambda: _search_engine.contacts(query))

1. service/pixelated/resources/tags_resource.py: TagsResource.render_GET:

        d = deferToThread(lambda: _search_engine.tags(query=query, skip_default_tags=skip_default_tags))