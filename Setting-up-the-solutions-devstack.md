Follow the instructions about prerequisites at the [Configuration repo wiki](https://github.com/edx/configuration/wiki/edX-Developer-Stack). When you get to the section about the Vagrant file, stop, and do this instead:

    mkdir solutions
    cd solutions
    curl -L https://raw.githubusercontent.com/edx/configuration/master/vagrant/release/devstack/Vagrantfile > Vagrantfile
    vagrant plugin install vagrant-vbguest
    OPENEDX_RELEASE="named-release/birch" vagrant up vagrant up

...to make sure you're building on top of the birch release, which the solution's devstack is based on. **NOTE: There appears to currently be a bug with Birch devstack provisioning that requires you to shut down the box, boot into Single User Mode using the VM, install OpenSSH server, and change the Vagrant user's password to something you can remember before shutting it down, running `vagrant up` again, then `vagrant ssh` to input the password in order to get in. This will cause the proper key exchange and you won't have to use the password after that.**

Then checkout solutions in your edx-platform repo. If you want to support multiple remotes, we recommend making 'origin' point to edx-solutions and have 'upstream' point to edx/edx-platform. To do so, on your host, change the directories to where devstack checked out edx/edx-platform.

```
cd ~/solutions/edx-platform  # for example, in case your Devstack is built in ~/devstack, otherwise, change this path
git remote add solutions https://github.com/edx-solutions/edx-platform.git
git remote rename origin upstream
git remote rename solutions origin
git fetch origin
git checkout -b master origin/master
```


Next, `vagrant ssh` into the Vagrant box, then we have to update the Python dependencies. As the vagrant user, run:
```
sudo su edxapp	#make sure prompt reads ~/edx-platform
unset NO_PREREQ_INSTALL
# Clear out any existing precompiled Python files.
find . -name '*.pyc' -print -delete
paver install_prereqs
# Clean out all files which aren't tracked by git, like old precompiled python files and some generated CSS.
git clean -fx
```

We also have to turn on some features in the lms.env.json file before re-generating the database. Add to the FEATURES section of the lms.env.json file:

```
        "API": true,
        "MARK_PROGRESS_ON_GRADING_EVENT": true,
        "SIGNAL_ON_SCORE_CHANGED": true,
        "STUDENT_GRADEBOOK": true,
        "STUDENT_PROGRESS": true,
        "ORGANIZATIONS_APP": true,
        "PROJECTS_APP": true,
```

Also, as the first entry in the lms.env.json diction, add:

```
"ADDL_INSTALLED_APPS": ["progress", "organizations"],
```

We will now need to update the DB to include these applications and the custom fields we've added to other apps:

```
paver update_db --settings=devstack
```

We also use a forked version of the cs_comment_client repo. To use that, in your host:

```
cd ~/devstack/cs_comments_service # For example, in case your Devstack is built in ~/devstack, otherwise, change this path
git remote add solutions https://github.com/edx-solutions/cs_comments_service.git
git remote rename origin upstream
git remote rename solutions origin
git fetch origin
git checkout master
git reset --hard origin/master
```

[solutions-comment]: https://github.com/edx-solutions/cs_comments_service

After all of these steps, you may want to run all unit tests to verify the integrity of the runtime environment:

```
paver test_python
```