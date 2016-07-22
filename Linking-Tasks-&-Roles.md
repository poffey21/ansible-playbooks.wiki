
# YAML Files
```
---
# project/site.yml (playbook)
- hosts: webservers
  pre_tasks:
    - shell: echo 'hello'
  roles:
    - { role: myapp }
  tasks:
    - shell: echo 'still busy'
  post_tasks:
    - shell: echo 'goodbye'
```

```
---
# project/roles/myapp/main.yaml
# This is where you'd stick your 
# This can also belong in the tasks: section of the playbook
- name: say hi
  tags: foo
  shell: echo "hi..."
  notify: restart-handler

- name: Setup Load Balancers
  include: load_balancers.yml
- include: webservers.yml
- include: dbservers.yml
```

```
---
# project/roles/myapp/meta/main.yml
dependencies:
  - { role: common, some_parameter: 3 }
  - { role: apache, apache_port: 80 }
  - { role: postgres, dbname: blarg, other_parameter: 12 }
```

```
---
# project/roles/myapp/handlers/main.yml
- name: restart-handler
  shell: echo "Restarting Apache"
```

## Play certain role(s) before another role

Role [dependencies](http://docs.ansible.com/ansible/playbooks_roles.html#role-dependencies) allow you to automatically pull in other roles when using a role. Role dependencies are stored in the `meta/main.yml` file contained within the role directory. This file should contain a list of roles and parameters to insert before the specified role, such as the following in an example `roles/myapp/meta/main.yml`:

## Run task(s) at the end of a play
[Handlers](http://docs.ansible.com/ansible/playbooks_intro.html#handlers-running-operations-on-change) are lists of tasks, not really any different from regular tasks, that are referenced by a globally unique name. Handlers are what notifiers notify. If nothing notifies a handler, it will not run. Regardless of how many things notify a handler, it will run only once, after all of the tasks complete in a particular play.

_* A handler will run between the roles and tasks section of a playbook._ ([src](http://serverfault.com/questions/724987/ansible-role-post-tasks#comment-902768))
