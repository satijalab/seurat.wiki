The `Assay` class is where expression data is stored.

## Slots

| Slot | Function |
| ---- | -------- |
| `counts` | Stores unnormalized data such as raw counts or TPMs |
| `data` | Normalized data matrix |
| `scale.data` | Scaled data matrix |
| `key` | ... |
| `var.features` | A vector of features identified as variable |
| `meta.features` | Feature-level meta data |

## Data Access

Accessing data from an `Assay` object is done in several ways. Expression data is accessed with the `GetAssayData` function. Pulling expression data from the `data` slot can also be done with the single `[` [extract operator](https://www.rdocumentation.org/packages/base/versions/3.5.1/topics/Extract). Adding expression data to either the `counts`, `data`, or `scale.data` slots can be done with `SetAssayData`. New data must have the same cells in the same order as the current expression data. Data added to `counts` or `data` must have the same features as the current expression data.

```R
# The following examples use the RNA assay from the PBMC 3k dataset
> rna
Assay data with 13714 features for 2638 cells
Top 10 variable features:
 PPBP, DOK3, NFE2L2, ARVCF, YPEL2, UBE2D4, FAM210B, CTB-113I20.2, GBGT1,
 GMPPA
> rna[1:3, 1:3]
3 x 3 sparse Matrix of class "dgCMatrix"
              AAACATACAACCAC AAACATTGAGCTAC AAACATTGATCAGC
AL627309.1                 .              .              .
AP006222.2                 .              .              .
RP11-206L10.2              .              .              .
> GetAssayData(object = rna, slot = 'scale.data')[1:3, 1:3]
              AAACATACAACCAC AAACATTGAGCTAC AAACATTGATCAGC
AL627309.1       -0.06547546    -0.10052277    -0.05804007
AP006222.2       -0.02690776    -0.02820169    -0.04508318
RP11-206L10.2    -0.03596234    -0.17689415    -0.09997719
# SetAssayData example...
```

Feature-level meta data can be accessed with the double `[[` [extract operator](https://www.rdocumentation.org/packages/base/versions/3.5.1/topics/Extract). Adding feature-level meta data can be set using the double `[[` [extract operator](https://www.rdocumentation.org/packages/base/versions/3.5.1/topics/Extract) as well. The `HVFInfo` function serves a specific version of the double `[[` [extract operator](https://www.rdocumentation.org/packages/base/versions/3.5.1/topics/Extract), pulling certain columns from the meta data.

```R
> colnames(x = rna[[]])
[1] "mean"              "dispersion"        "dispersion.scaled"
> head(x = rna[[c('mean', 'dispersion')]])
                     mean dispersion
AL627309.1    0.013555659   1.432845
AP006222.2    0.004695980   1.458631
RP11-206L10.2 0.005672517   1.325459
RP11-206L10.9 0.002644177   0.859264
LINC00115     0.027437275   1.457477
NOC2L         0.376037723   1.876440
> head(x = rna[['mean', drop = TRUE]])
   AL627309.1    AP006222.2 RP11-206L10.2 RP11-206L10.9     LINC00115
  0.013555659   0.004695980   0.005672517   0.002644177   0.027437275
        NOC2L
  0.376037723
# Add meta data example
```

The vector of variable features can be pulled with the `VariableFeatures` function. `VariableFeatures` can also set the vector of variable features.

```R
> head(x = VariableFeatures(object = rna))
[1] "PPBP"   "DOK3"   "NFE2L2" "ARVCF"  "YPEL2"  "UBE2D4"
# Set variable features example
```

The key ...

```R
> Key(object = rna)
"rna_"
> Key(object = rna) <- 'myRNA_'
> Key(object = rna)
"myRNA_'
```

## Object interaction



## Methods

Methods for the `Assay` class can be found with the following:

```R
library(Seurat)
utils::methods(class = 'Assay')
```
