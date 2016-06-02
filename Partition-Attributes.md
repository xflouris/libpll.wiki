# Partition Attributes

This page explains how to use properly the attributes bitvector in the partition structure. The attributes should **never** be modified directly by accessing `partition->attributes`. They are set when the partition is created as a parameter to the function `pll_partition_create`.

As a brief description, the attributes is a bitvector that contains attributes that will determine how the computations are done, like for example which vector extensions are available or whether to use or not tip pattern compression.

In the interface, the individual attributes are defined as `PLL_ATTRIB_%`. In addition to these, some especial attributes with name `PLL_ATTRIB_%_MASK` are masks that cover a section of the bitvector for isolating a particular property. For example, `PLL_ATTRIB_ARCH_MASK` covers all different attributes regarding the architecture.

## Vector extensions

| Attribute | Value | Description |
|-----------|-------|-------------|
| PLL_ATTRIB_ARCH_CPU    | 0        | Do _not_ use vector extensions |
| PLL_ATTRIB_ARCH_SSE    | (1 << 0) | Use SSE3 vector extensions |
| PLL_ATTRIB_ARCH_AVX    | (1 << 1) | Use AVX vector extensions  |
| PLL_ATTRIB_ARCH_AVX2   | (1 << 2) | Use AVX2 vector extensions |
| PLL_ATTRIB_ARCH_AVX512 | (1 << 3) | Use AVX512 vector extensions |
| PLL_ATTRIB_ARCH_MASK   |    0xF   | Mask covering all the attributes in this section |

Attributes in this section determine whether vector extensions can be used for the core pll computations or not. `PLL_ATTRIB_ARCH_CPU` is implicit as it does not involve any particular bit, so if no attribute regarding the architecture is set or the selected architecture is not available for any particular operation, pll will work with no vector extensions.

Architecture attributes are compatible between each other. That means that the attributes can be set as, for example, 

```
attributes = PLL_ATTRIB_ARCH_CPU | PLL_ATTRIB_ARCH_SSE | PLL_ATTRIB_ARCH_AVX
```

For this example, the fastest available implementation (among AVX, SSE and CPU) will be selected in runtime for each operation.

## Tip pattern compression

| Attribute | Value |
|-----------|-------|
| PLL_ATTRIB_PATTERN_TIP | (1 << 4) |

//TODO: Complete

## Ascertainment bias correction

See [Ascertainment bias correction]([API Reference](https://github.com/xflouris/libpll/wiki/Ascertainment-bias-correction) section for specific information.

| Attribute | Value | Description |
|-----------|-------|-------------|
| PLL_ATTRIB_ASC_BIAS_LEWIS       | (1 << 5) | Use Lewis correction |
| PLL_ATTRIB_ASC_BIAS_FELSENSTEIN | (2 << 5) |  |
| PLL_ATTRIB_ASC_BIAS_STAMATAKIS  | (3 << 5) |  |
| PLL_ATTRIB_ASC_BIAS_MASK        | (7 << 5) |  |
| PLL_ATTRIB_ASC_BIAS_FLAG        | (1 << 8) |  |
