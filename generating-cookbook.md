[root@shilpakavirayani3 chef]# chef generate cookbook /home/user/CHEF/chef/workstation
Generating cookbook workstation
- Ensuring correct cookbook file content
- Ensuring delivery configuration
- Ensuring correct delivery build cookbook content
Your cookbook is ready. Type `cd /home/user/CHEF/chef/workstation` to enter it.
There are several commands you can run to get started locally developing and testing your cookbook.
Type `delivery local --help` to see a full list.
Why not start by writing a test? Tests for the default recipe are stored at:
test/smoke/default/default_test.rb
If you'd prefer to dive right in, the default recipe can be found at:
recipes/default.rb
[root@shilpakavirayani3 chef]# 

.
├── apache.rb
├── gaurds.rb
├── hello.rb
├── motd
├── nodes
│   └── shilpakavirayani3.mylabserver.com.json
└── workstation
    ├── Berksfile
    ├── chefignore
    ├── LICENSE
    ├── metadata.rb
    ├── README.md
    ├── recipes
    │   ├── default.rb
    │   ├── learn.rb
    │   └── nodes
    │       └── shilpakavirayani3.mylabserver.com.json
    ├── spec
    │   ├── spec_helper.rb
    │   └── unit
    │       └── recipes
    │           └── default_spec.rb
    └── test
        └── smoke
            └── default
                └── default_test.rb
10 directories, 16 files
[root@shilpakavirayani3 chef]# 