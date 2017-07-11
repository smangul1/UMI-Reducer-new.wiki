The tool extractTag.py performs several tasks. First, it splits pooled reads according to barcode into separate samples. In this step, the barcode and unique molecular identifier (UMI) sequence replaces the original content of the first line of the fastq format as follows:

```
>UMI_barcode
tag sequence
-
quality score
```