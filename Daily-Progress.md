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