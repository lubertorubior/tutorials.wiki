# Linux commands to manipulate VCF files

## Count variants:
If file is in VCF format (.vcf):
```
grep -v "^#" inputfile.vcf | wc -l
```
If file is in gzip format (.gz):
```
zcat inputfile.gz | grep -v "^#" | wc -l
```

## Count variants which pass the filters:
```
grep -v "^#" inputfile.vcf | grep 'PASS' | wc -l
```

## Count variants per chromosome:
```
grep -v "^#" inputfile.vcf | cut -f 1 | sort | uniq -c
```

## Show all variants:
```
grep -v "^#" inputfile.vcf | more
```

## Show the list of samples:
```
grep "#CHROM" inputfile.vcf | cut -f 10- | xargs -n 1
```

