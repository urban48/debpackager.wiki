    usage: debpackager [-v] [-h] {build,generate} ...

	cli tool for creating debians

	positional arguments:
	  {build,generate}

	optional arguments:
	  -v, --version     show version
	  -h, --help        show help

	build
	*****
	usage: debpackager build [-h] [--install-dependencies] [--no-clean] [-t] [-p] [-v]

	optional arguments:
	  -h, --help            show this help message and exit
	  --install-dependencies
	                        install deb dependencies before build (used for python
	                        virtualenv creation)
	  --no-clean            leave behind everything used to create the debian
	                        package
	  -t , --type           set project type, default: auto detect
	  -p , --path           set path to project, default: current location
	  -v , --version        set version manually

	generate
	********
	usage: debpackager generate [-h] [-p] [-v]

	optional arguments:
	  -h, --help       show this help message and exit
	  -p , --path      set path to project, default: current location
	  -v , --version   set version manually


There are two ways of using debpackager.

 1. building the debian package.
 2. generating all the files necessary for building a debian package.

If your project root directory contains [`project.json`] (https://github.com/urban48/debpackager/wiki/conventions-and-usage#projectjson) both commands can be executed.  
the first will create a debian package `.deb`, and the second will create a folder with all the files needed to build the debian package.

### build 
`debpackager build` will create deployable debian package, which you can then install  
(note: if installing with `dpkg -i` won't install the `deb_dependencies` set inside `project.json`  you must use `gdebi` if you want the dependencies install as well ) or upload to your repository and use `apt-get`.

### generate
`debpackager generate` will gives the ability to further customize the build, beyond the capabilities of `project.json`,  
by just generating all the files needed for building the debian package for manual editing.  
After generating and doing your changes, just run `debpackager build` and it will create a debian package based on you custom changes 




