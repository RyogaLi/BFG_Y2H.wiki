Description for `parse_sam.py`

Sample header: run with `--no-sq` to not include the `@SQ`

```
@HD	VN:1.0	SO:unsorted
@SQ	SN:1dn	LN:63
@SQ	SN:2dn	LN:63
@SQ	SN:3dn	LN:63
```

Sample read:

```
'NS500310:165:H7T5HBGX3:1:11101:26156:1042', '0', '1487dn', '1', '255', '63M13S', '*', '0', '0', 'CTCCANGGTTAGGCAGATGCCAATACGAAGAAATTGACACGAAACAATCGCACTATCCCGCTGATAACTTCGTATA', 'A/AAA#/AEEAEEEEEA/E/AE//E//A//EEEEEEE<<A//EAE/E<E/EEEEE/AAEEAEEEE/AAAEEE6EEE', 'AS:i:118', 'XN:i:0', 'XM:i:2', 'XO:i:0', 'XG:i:0', 'NM:i:2', 'MD:Z:5G16T40', 'YT:Z:UU'
```

**`MAPQ` score**

log10 of (1 - probability of correctly mapping some random read) * -10

> MAPQ: MAPping Quality. It equals −10 log10 Pr{mapping position is wrong}, rounded to the nearest integer. A value 255 indicates that the mapping quality is not available.