## TO JOIN DEVELOPMENT

If you'd like to contribute to modlunky2 here are some steps to setup your environment.

VirtualEnv
While not required, a virtualenv is a nice way to keep this projects dependencies isolated from the rest of your system. This step is optional but recommended

In the root directory you can make a virtualenv. It will be excluded from commits by default

python -m venv venv
Whenever developing the project you'll want to activate the virtualenv in your terminal. This is platform dependent and there are more comprehensive docs available here: https://docs.python.org/3/library/venv.html

⚠️ If you're using PowerShell on Windows you might need to run Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser. More information on execution policy is available in the link above.

Platform	Shell	Command to activate virtual environment
POSIX	bash/zsh	$ source /bin/activate
fish	$ source /bin/activate.fish
csh/tcsh	$ source /bin/activate.csh
PowerShell Core	$ /bin/Activate.ps1
Windows	cmd.exe	C:> \Scripts\activate.bat
PowerShell	PS C:> \Scripts\Activate.ps1
Setup
Once you have your virtual environment setup and activated you'll want to finish setting up the development environment.

> git clone https://github.com/spelunky-fyi/modlunky2/
> cd modlunky2
> pip install -r requirements.txt
> python setup.py develop
This will install any dependencies as well as setting up links on your path to your local source files. Once this is done you'll be able to execute the binaries right from your path after any changes to the source without the need to build or install anything. If you add new source files you may have to run python setup.py develop again to make sure they're linked.

Running Locally
modlunky2 --install-dir="C:\Program Files (x86)\Steam\steamapps\common\Spelunky 2" --debug
Building Distributions
PyPI
python setup.py sdist
python -m twine upload .\dist\modlunky2-$VERSION.tar.gz
EXE
pyinstaller --clean .\pyinstaller-cli.py --add-data "src\modlunky2\static;static" --add-data "src\modlunky2\templates;templates