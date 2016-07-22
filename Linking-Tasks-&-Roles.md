## Play certain role(s) before another role

Role [depdencies](http://docs.ansible.com/ansible/playbooks_roles.html#role-dependencies) allow you to automatically pull in other roles when using a role. Role dependencies are stored in the `meta/main.yml` file contained within the role directory. This file should contain a list of roles and parameters to insert before the specified role, such as the following in an example `roles/myapp/meta/main.yml`:

## Run task(s) at the end of a play
[Handlers](http://docs.ansible.com/ansible/playbooks_intro.html#handlers-running-operations-on-change) are lists of tasks, not really any different from regular tasks, that are referenced by a globally unique name. Handlers are what notifiers notify. If nothing notifies a handler, it will not run. Regardless of how many things notify a handler, it will run only once, after all of the tasks complete in a particular play.
