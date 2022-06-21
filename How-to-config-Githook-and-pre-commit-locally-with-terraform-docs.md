# Custom config hook git.

#### 1. By default, git has a folder in ".git/hooks" where hooks are located, in our case, we going to create our own folder and our custom hooks.

> Make a directory with the "githooks" name on the root of the repository.

`mkdir githooks`

> We going to in this folder with the next command.

`cd githooks`

> We need a file that creates a trigger pre-commit, for this, we need to create a file with the name pre-commit.

`touch pre-commit`

> we can edit this file and add the next lines, this will be executed before a commit.

<pre><code>
#!/bin/bash

terraform fmt -recursive
terraform init -backend=false && \
    terraform validate
terraform-docs markdown . > README.md </code></pre>

In this script, we can see that we are using some commands to verify and check if terraform is ok with the configuration, and we update the documentation on readme.md file

`terraform fmt -recursive`, make format to all files on our repo, `terraform init -backend=false && \ terraform validate` check terraform syntax with out backend connectivity, `terraform-docs markdown . > README.md` create and update de documentation of terraform, modules and files in readme.md.

> After this we need to add execution permission to this file.

`chmod +x pre-commit`

#### 2. Change config on git to config this file as a pre-commit.

> For this, we need to execute the next command to config the path of our folder and script, if this option DOESN'T WORK, copy the pre-commit file to a folder in ".git/hooks" 

`git config core.hookspath=githooks`

> To confirm if the change was applied run the next command, after this, you have to see the core.hookspath with your right path.

`git config -l`


#### 3. Install Terraform docs.

We can follow the steps from the main source on terraform docs according to your Operative System
 https://terraform-docs.io/user-guide/installation/




















