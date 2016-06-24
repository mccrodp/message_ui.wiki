## Development Tasks

### Overview

* Resolve all issues in issue queue: https://github.com/mccrodp/message_ui/issues
* Go through all `@todo` items in code: https://github.com/mccrodp/message_ui

### Blockers for dev release

1. ~~Fix edit form; replication of Authoring info, see comments - perhaps a better way in D8~~
1. Fix Arguments worker class and get it functioning in tests
1. Get `drupalPostForm` call working in MessageUiPermissions test
1. ~~Get travis running tests properly again~~
1. Get all tests showing green

### To Do
1. Debug `getOwnerId()` and `setOwnerId()` on message: https://github.com/Gizra/message/issues/108
1. Get arguments on tab displaying on edit form (`buildForm()`) as in D7
1. Get arguments / tokens on save (`save()`)