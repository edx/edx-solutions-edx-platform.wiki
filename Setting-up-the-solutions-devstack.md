Start with a shiny new upstream devstack via instructions at: [Configuration repo wiki](https://github.com/edx/configuration/wiki/edX-Developer-Stack)

Then checkout solutions in your edx-platform repo. If you want to support multiple remotes, we recommend making 'origin' point to edx-solutions and have 'upstream' point to edx/edx-platform. To do so, on your host, change directories to where devstack checked out edx/edx-platform.

```
cd ~/devstack/edx-platform (for example, in case your Devstack is built in ~/devstack, otherwise, change this path)
git remote add solutions https://github.com/edx-solutions/edx-platform.git
git remote rename origin upstream
git remote rename solutions origin
git checkout origin/master
```


Next, ```vagrant ssh`` into the Vagrant box, then we have to clear and rebuild the Python dependencies. To do this: as the vagrant user, run:
```
sudo virtualenv --clear /edx/app/edxapp/venvs/edxapp
sudo chown edxapp:edxapp -R /edx/app/edxapp/venvs/edxapp
sudo su edxapp	#make sure prompt reads ~/edx-platform
pip install -r requirements/edx/paver.txt
unset NO_PREREQ_INSTALL
paver install_prereqs
pip install -r requirements/edx/custom.txt
# Clear out any existing precompiled Python files.
find . -name '*.pyc' -print -delete
```

Finally give the same treatment to the db. The correct way to do this would involve

    mysql -uedxapp001 -ppassword edxapp -e 'DROP DATABASE edxapp;CREATE DATABASE edxapp;'
    
but then paver seems unable to rebuild on MySQL. The reason behind this is that django-openid-auth uses `models.TextField(max_length=2047)` as a foreign key field and MySQL doesn't like it. Per MySQL's documentation:

> Index prefixes on foreign key columns are not supported. One consequence of this is that BLOB and TEXT columns cannot be included in a foreign key because indexes on those columns must always include a prefix length.

To solve that, modify /edx/app/edxapp/venvs/edxapp/lib/python2.7/site-packages/django_openid_auth/models.py, so that `UserOpenID.claimed_id` becomes `CharField`:

    class UserOpenID(models.Model):
        user = models.ForeignKey(User)
        claimed_id = models.CharField(max_length=2047, unique=True)
        display_id = models.TextField(max_length=2047)
        
There's a little problem here: it still won't work. This broken snippet is given here to draw your attention to the fact that steps to fix it could potentially lead to incorrect behavior of openid authentication. Django does not support `unique=True` on `CharFields` longer than 255 characters, so there are two options:

* Set `unique=False` losing identity integrity and potentially allowing multiple users have same claimed_id
* Set `max_length=255` losing precision and potentially truncating longer claimed_id

Yet another alternative would be to switch to SQLite. However, tests will still be run using MySQL, so be cautious here. To use SQLite, simply change `DATABASES` setting to SQLite both in `~/lms.auth.json` and `~/cms.auth.json`:

```
    "DATABASES": {
        "default": {
            "ENGINE": "django.db.backends.sqlite3",
            "NAME": "edxapp.db"
        },
    }
```

Finally, run `paver update_db --settings=devstack` to populate your choice of database with initial data and tables.

The only way to reliably create new users is manually via the lms, so **do not opt to create a superuser when you are asked**. We will create one later.

Start a new shell with `vagrant ssh` and change to the forum user with `sudo su forum`. Check out the [solutions comment service][solutions-comment], run `bundle install` and then `ruby app.rb -p 18080`. We need to leave this running so that the user will be registered with the comment service when it is created in the LMS.

**Back in the other shell**, go ahead and run the LMS with `paver devstack lms`. Register a user named `staff`. Once you have done so, an 'email' will be printed to your console. Follow the link to activate the user. Once activated, assign superuser privileges via sqlite with:

    sqlite3 edxapp.db <<<'update auth_user set is_superuser=1, is_staff=1 where username="staff";'

...or MySQL with:

    mysql -uedxapp001 -ppassword edxapp -e 'UPDATE auth_user set is_superuser=1, is_staff=1 WHERE username="staff";'
    
[solutions-comment]: https://github.com/edx-solutions/cs_comments_service