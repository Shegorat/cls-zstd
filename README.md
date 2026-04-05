# cls-zstd

**cls-zstd** is an implementation of the **Zstandard (zstd)** compression algorithm for **FreeArc**.

Based on **zstd v1.5.7** from the official repository:  
https://github.com/facebook/zstd

---

## Parameters

| Parameter     | Description                                                                 |
|---------------|-----------------------------------------------------------------------------|
| `l=[N]`       | Compression level (1–22)                                                     |
| `ws=[N]`      | Window size (10–30)                                                          |
| `hs=[N]`      | Hash size (6–30)                                                            |
| `cs=[N]`      | Chain size (6–29)                                                           |
| `strategy=[X]`| Match finding strategy (`fast`, `dfast`, `greedy`, `lazy`, `lazy2`, `btlazy2`, `btopt`, `btultra`, `btultra2`) |
| `ldm`         | Enable long distance matching                                                |

---

## Example

```cmd
arc.exe a -ep1 -dses --dirs -s; -lc- -di -i2 -r -m=zstd:l=22 data.arc packeddata\*
```

---

## Support the Project

[![Support on Patreon](https://c5.patreon.com/external/logo/become_a_patron_button.png)](https://www.patreon.com/Shegorat)

If you find this project useful, consider supporting development on Patreon.
