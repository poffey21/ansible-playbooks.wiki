
#### [Project Layout](http://docs.ansible.com/ansible/playbooks_best_practices.html#directory-layout)
```
production                # inventory file for production servers
staging                   # inventory file for staging environment

group_vars/
   all                    # variables for all hosts 
                          # *[can be a directory too](http://hakunin.com/six-ansible-practices#path-to-success-2)
   group1                 # here we assign variables to particular groups
   group2                 # group_vars 
host_vars/
   hostname1              # if systems need specific variables, put them here
   hostname2              # ""

library/                  # if any custom modules, put them here (optional)
filter_plugins/           # if any custom filter plugins, put them here (optional)

site.yml                  # master playbook
webservers.yml            # playbook for webserver tier
dbservers.yml             # playbook for dbserver tier

roles/
    common/               # this hierarchy represents a "role"
        tasks/            #
            main.yml      #  <-- tasks file can include smaller files if warranted
        handlers/         #
            main.yml      #  <-- handlers file
        templates/        #  <-- files for use with the template resource
            ntp.conf.j2   #  <------- templates end in .j2
        files/            #
            bar.txt       #  <-- files for use with the copy resource
            foo.sh        #  <-- script files for use with the script resource
        vars/             #
            main.yml      #  <-- variables associated with this role
        defaults/         #
            main.yml      #  <-- default lower priority variables for this role
        meta/             #
            main.yml      #  <-- role dependencies

    webtier/              # same kind of structure as "common" was above, done for the webtier role
    monitoring/           # ""
    fooapp/               # ""
```

#### [Directives](http://docs.ansible.com/ansible/playbooks_directives.html)

- [Play](http://docs.ansible.com/ansible/playbooks_intro.html#playbook-language-example)
- [Role](http://docs.ansible.com/ansible/playbooks_roles.html#roles): Roles are ways of automatically loading certain vars_files, tasks, and handlers based on a known file structure.
- [Block](http://docs.ansible.com/ansible/playbooks_blocks.html#blocks): logical grouping of tasks and even in play error handling
- [Task](http://docs.ansible.com/ansible/playbooks_intro.html#tasks-list): Tasks are executed in order, one at a time, against all machines matched by the host pattern, before moving on to the next task.
  - [Includes](http://docs.ansible.com/ansible/playbooks_roles.html#task-include-files-and-encouraging-reuse)

####[Variable Precedence](http://docs.ansible.com/ansible/playbooks_variables.html#variable-precedence-where-should-i-put-a-variable)


- role defaults [[1](http://docs.ansible.com/ansible/playbooks_variables.html#id9)] `playbook/roles/<role_name>/defaults/main.yml`
- inventory vars [[2](http://docs.ansible.com/ansible/playbooks_variables.html#id10)] `/etc/ansible/vars`
- inventory group_vars `/etc/ansible/group_vars`
- inventory host_vars `/etc/ansible/host_vars`
- playbook group_vars `playbook/group_vars`
- playbook host_vars `playbook/host_vars`
- host facts
  - [automatically via setup](http://docs.ansible.com/ansible/playbooks_variables.html#information-discovered-from-systems-facts)
  - [remotely-defined](http://docs.ansible.com/ansible/playbooks_variables.html#local-facts-facts-d) `/etc/ansible/facts.d`

- [registered vars](http://docs.ansible.com/ansible/playbooks_variables.html#registered-variables): valid on the host the remainder of the playbook run
- set_facts
- play vars
- play vars_prompt
- [play vars_files](http://docs.ansible.com/ansible/playbooks_variables.html#variable-file-separation)
- role and include vars
- block vars (only for tasks in block)
- task vars (only for the task)
- [extra vars](http://docs.ansible.com/ansible/playbooks_variables.html#passing-variables-on-the-command-line) (always win precedence) `ansible-playbook --extra-vars` or `ansible-playbook -e`

#### [Scopes](http://docs.ansible.com/ansible/playbooks_variables.html#variable-scopes)

- Global: this is set by config, environment variables and the command line
- Play: each play and contained structures, vars entries, include_vars, role defaults and vars.
  - If roles/x/tasks/main.yml exists, tasks listed therein will be added to the play
  - If roles/x/handlers/main.yml exists, handlers listed therein will be added to the play
  - If roles/x/vars/main.yml exists, variables listed therein will be added to the play
  - If roles/x/meta/main.yml exists, any role dependencies listed therein will be added to the list of roles.
  - Any copy, script, template or include tasks (in the role) can reference files in roles/x/{files,templates,tasks}/ (dir depends on task) *without* having to path them relatively or absolutely

- Host: variables directly associated to a host, like inventory, facts or registered task outputs
  - Inventory (`/etc/ansible/hosts`)
    - `hostname connection:local|ssh|ansible`
	
http://stackoverflow.com/questions/24250418/finding-file-name-in-files-section-of-current-ansible-role
