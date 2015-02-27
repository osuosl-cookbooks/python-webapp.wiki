This cookbook will use [Test-Driven Development](http://en.wikipedia.org/wiki/Test-driven_development).

This means that every new feature should be preceded by tests that test for the existence of the feature. Don't implement a Flask LWRP unless you test for the sucess of a Flask LWRP!

## Writing Serverspec tests

At its most basic, a serverspec test is a test that whatever you wanted to happen to your system happened to it. 

Tests live in `test/integration/<suite name>/serverspec/<test set name>`, and are named `short_description_spec.rb`. When making a new set of tests, give it a logical name, like "flask-lwrp", or "selinux".

[Serverspec home page](http://serverspec.org/)  
[Getting Started tutorial](http://serverspec.org/tutorial.html)  
[Resource types](http://serverspec.org/resource_types.html)  

Note: when writing tests, do not use a suite name with a dash! This will make testing very annoying. Instead, use underscores: `django_lwrp`.

### Example test: Postgres with Postgis

```
require 'serverspec'
set :backend, :exec

describe 'install and start the Postgres database' do
  describe service('postgresql-9.3') do
    it { should be_running }
  end
  describe port(5432) do
    it { should be_listening }
  end
end

describe 'create Postgis extension to database and create table' do
  describe command("runuser -l postgres -c 'psql whats_fresh -c \"\\dx\"'") do
    its(:stdout) { should match /(.*?)postgis(.*)/ }
  end
end
```

## Using your virtual machine

Once you've got some tests written, you should run them. (Duh.) We use `kitchen` to develop, so get out your handy command line -- it's time to roll!

*Note that all `kitchen` commands support the use of regex and partial matching. `dev` matches `develop`, so you don't need to type it out each time.*

To run all tests on the `develop` suite, you can use the following command:

`$ kitchen test dev`

This will **destroy your machine** when finished, if the tests complete successfully. If you plan on doing more test development, you can use

`$ kitchen verify dev`

This will converge your virtual machine if it is not converged already, and then run your testing suite.

To log into your virtual machine to manually run commands:

`$ kitchen login dev`

When you are done with a machine, you can destroy it. This is especially important if you are using your machine locally:

`$ kitchen destroy dev`



