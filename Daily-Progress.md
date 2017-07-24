```
Friday 7/14/17:
I am having trouble running the Genome Research paper's UMI-tools. After following the INSTALL instructions from their repository I am given the following error:

[garrettp@n2010 UMI-tools]$ python setup.py install --garrettp
('Version detected:', LooseVersion ('0.6'))
Traceback (most recent call last):
  File "setup.py", line 15, in <module>
    "umi_tools requires setuptools 1.1 higher")
ImportError: umi_tools requires setuptools 1.1 higher

I also had trouble installing setuptools and was given a permission error. I have not been able to get around the permission error to install setuptools yet.

When I try to index the example.bam file by following their instruction

samtools index example.bam

I get an error because I don't have the samtools command.
```
```
Monday 7/17/17
Genome Research UMI-tools: Created an issue on github to resolve why I haven't been able to install setup.py
$ python setup.py install --user
returns a lengthy error ending with 
IOError: Could not build the egg.
```
```
Tuesday 7/18/17
Determined that my problem is that I don't have permission to update setuptools.
Contacted HPC support for help.
Continued revising "extract reads" wiki
```
```
Wednesday 7/19/17
Troubleshot umi_tools
```
```
Thursday 7/20/17
Studied the biological terms from UMI-Reducer extract reads wiki.
installed umi_tools, but couldn't run commands.
```
```
Friday 7/21/17
Annotated Reviewer Comments on UMI-Reducer
Annotated extract reads wiki
```
```
[garrettp@n2192 UMI-tools]$ python setup.py install
Extracting in /tmp/tmpIWTp8a
Now working in /tmp/tmpIWTp8a/setuptools-10.0
Building a Setuptools egg in /u/home/g/garrettp/CSH_UMI-Tools/UMI-tools
warning: no files found matching '*.txt' under directory 'tests'
warning: no files found matching 'entries*' under directory 'setuptools/tests'
warning: no files found matching '*.zip' under directory 'setuptools/tests/svn_data'
/u/home/g/garrettp/CSH_UMI-Tools/UMI-tools/setuptools-10.0-py2.7.egg
running install
error: can't create or remove files in install directory

The following error occurred while trying to add or remove files in the
installation directory:

    [Errno 13] Permission denied: '/u/home/s/serghei/anaconda2/lib/python2.7/site-packages/test-easy-install-14953.write-test'

The installation directory you specified (via --install-dir, --prefix, or
the distutils default setting) was:

    /u/home/s/serghei/anaconda2/lib/python2.7/site-packages/

Perhaps your account does not have write access to this directory?  If the
installation directory is a system-owned directory, you may need to sign in
as the administrator or "root" account.  If you do not have administrative
access to this machine, you may wish to choose a different installation
directory, preferably one that is listed in your PYTHONPATH environment
variable.

For information on other options, you may wish to consult the
documentation at:

  https://pythonhosted.org/setuptools/easy_install.html

Please make the appropriate changes for your system and try again.


```

