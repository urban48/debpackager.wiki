## conventions
### project.json
Like [pom.xml](https://maven.apache.org/guides/introduction/introduction-to-the-pom.html) in maven, project.json hold all the packaging, version and dependencies configuration for your project.

here is an example of project.json:  


    {
      "name": "project_foo",
      "version": "1.1.0",
      "type": "python",
      "repository_url": "https://github.com/foo/project_foo.git",
      "debians": [
        {
          "name": "service-foo",
          "install_path": "/opt/service-foo"
          "description": "my package"
          "excludes": ['tests']
        }
      ],
      "deb_dependencies": [
        "postgresql=9.3.12-0ubuntu0.14.04",
        "postgresql-contrib>=9.3+154ubuntu1",
        "libffi-dev",
      ]
    }

**name**: name of the project.  
**version**: version in SemVer standard.  
**type**: project type for running the corresponding packaging policy.    
**repository_url**(optional): project repository url.  
**debians**: array of object that define one or more debian packages to be created.  
**debians.name**: name of the debian package.  
**debians.install_path**: path to where the debian package to be extracted on installation.  
**debians.description**(optional): short description of the package(up to 60 chars).  
If none  is given or longer then 60 chars, then the description will be set to "debians.name  Package"  
**debians.excludes**: array of files or directories to be excluded from the package.  
**deb_dependencies**: array of deb dependencies to be install with the package.

### supported projects types

**python**: when type set to python debpackager will create virtualenv with dependencies from your requirements.txt file and package it along with the debian package.

**general**: will package everything in the project root directory without any other functionality.

debpackager is build so it can be easily extended with more types.

### project structure

In order to make to make your project packageable all you need to do is to add project.json to your project root directory.

If you want to make a daemon out of your code, its necessary to add another directory with few configuration files:

python daemon project example:

    .
    └── project_foo
        ├── debian
        │   ├── postinst
        │   ├── postrm
        │   ├── preinst
        │   ├── prerm
        │   ├── service-foo.init (or)
        │   └── service-foo.upstart (or)
        ├── project.json
        ├── project_src
        │   ├── file_a.py
        │   ├── file_b.py
        │   └── __init__.py
        └── tests
            ├── test_a.py
            └── test_b.py

There is a new directory in the project root called `debian` it holds the [maintainer scripts](https://wiki.debian.org/MaintainerScripts) that will run when deploying the package (any script that is not supplied will be considered empty).  
daemon run script depends on what your Linux working with, System-V script or Upstart script.

And finally to package, run from your project root: `pmg build` - it will create deployable debian, which you can then install (note: if installing with `dpkg -i` deb_dependencies won't be install, you must use `gdebi` if you want the dependencies install as well ) or upload to your repository and use `apt-get`.


## usage

    usage: debpackager build [-h] [--install-dependencies] [--no-clean] [-t] [-p] [-v]

    optional arguments:
      -h, --help            show this help message and exit
      --install-dependencies
                            install deb dependencies before build (used for python virtualenv creation)
      --no-clean            leave behind everything used to create the debian package.
      -t , --type           set project type, default: auto detect
      -p , --path           set path to project, default: current location
      -v , --version        set version manually
