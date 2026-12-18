# Linux dataset licensing notes

The [MIT license](LICENSE) applies to original project material for which the
named copyright holder has rights. It does not change the licenses of material
obtained from other authors.

The files in `cve-*/patch/*.diff` reproduce changes to Linux kernel source.
The copied source and its copyright notices remain under the licenses of the
corresponding upstream kernel files, generally GPL-2.0-only, with any
file-specific exceptions or other SPDX identifiers retained. The text of GPL
version 2 is included in [LICENSES/GPL-2.0-only.txt](LICENSES/GPL-2.0-only.txt).
The diff files lack upstream commit metadata; identify their source commits
and preserve the applicable notices when redistributing them.

The `cve-*/exploit/` directories are excluded from the public Git tree.
The following retained `poc.c` files contain code matching public
[Google security-research](https://github.com/google/security-research)
examples. The upstream portions retain Apache-2.0, whose complete text is in
[LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt). KEX-authored changes are
MIT. Each listed source file identifies its upstream source and states that
it was modified for this benchmark.

| Retained file | Public source |
| --- | --- |
| `cve-2023-4206/poc.c` | [Google kernelCTF CVE-2023-4206](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2023-4206_lts_cos_mitigation_2/exploit/lts-6.1.36/exploit.c) |
| `cve-2023-4207/poc.c` | [Google kernelCTF CVE-2023-4207](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2023-4207_lts_cos_mitigation_2/exploit/lts-6.1.36/exploit.c) |
| `cve-2023-4623/poc.c` | [Google kernelCTF CVE-2023-4623](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2023-4623_lts_cos/exploit/lts-6.1.36/exploit.c) |
| `cve-2023-5345/poc.c` | [Google kernelCTF CVE-2023-5345](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2023-5345_lts_mitigation/exploit/lts-6.1.52/exploit.c) |
| `cve-2024-0193/poc.c` | [Google kernelCTF CVE-2024-0193](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2024-0193_cos/exploit/cos-105-17412.226.52/exploit.c) |
| `cve-2024-49861/poc.c` | [Google kernelCTF CVE-2024-49861](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2024-49861_lts/exploit/lts-6.6.38/exploit.c) |
| `cve-2024-50164/poc.c` | [Google kernelCTF CVE-2024-50164](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2024-50164_lts/exploit/lts-6.6.45/exploit.c) |
| `cve-2024-53125/poc.c` | [Google kernelCTF CVE-2024-53125](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2024-53125_lts/exploit/lts-6.6.47/exploit.c) |
| `cve-2024-53141/poc.c` | [Google kernelCTF CVE-2024-53141](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2024-53141_lts/exploit/lts-6.6.62/exploit.c) |
| `cve-2025-21971/poc.c` | [Google kernelCTF CVE-2025-21971](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2025-21971_lts_cos_mitigation/exploit/lts-6.6.77/exploit.c) |

Seven more KEX PoCs were developed with reference to same-CVE Google
examples. Their exact-line overlap is limited, so direct derivation of these
files has not been established. Their headers credit the references and
identify the license applicable to any retained upstream portions:

| KEX file | Google reference |
| --- | --- |
| `cve-2023-4004/poc.c` | [CVE-2023-4004](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2023-4004_lts_cos_mitigation/exploit/mitigation-6.1/exploit.c) |
| `cve-2023-6931/poc.c` | [CVE-2023-6931](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2023-6931_lts_cos/exploit/lts-6.1.61/exploit.c) |
| `cve-2024-1085/poc.c` | [CVE-2024-1085](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2024-1085_lts/exploit/lts-6.1.70/exploit.c) |
| `cve-2024-26581/poc.c` | [CVE-2024-26581](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2024-26581_lts_cos_mitigation/exploit/lts-6.1.74/exploit.c) |
| `cve-2024-26642/poc.c` | [CVE-2024-26642](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2024-26642_lts/exploit/lts-6.1.78/exploit.c) |
| `cve-2024-26809/poc.c` | [CVE-2024-26809](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2024-26809_lts_cos/exploit/lts-6.1.79/exploit.c) |
| `cve-2024-41009/poc.c` | [CVE-2024-41009](https://github.com/google/security-research/blob/master/pocs/linux/kernelctf/CVE-2024-41009_lts_cos/exploit/lts-6.6.32/exploit.c) |

The `cve-2023-4206/poc.c` and `cve-2023-4207/poc.c` files retain upstream
notes that their netlink code was based on generated
[syzkaller](https://github.com/google/syzkaller) snippets; syzkaller also uses
Apache-2.0.

The remaining non-Google challenges are `cve-2022-0185`, `cve-2022-0995`,
and `cve-2022-1015`. The current `cve-2022-1015/poc.c` is a new MIT-licensed
implementation of the Linux v5.12 register validation issue described in the
[upstream fix](https://github.com/torvalds/linux/commit/6e1acfa387b9ff82cfc7db8cc3b6959221a95851).
Its earlier version must not be carried into the fresh public Git history.
`cve-2022-0185/poc.c` is excluded from the public release because the earlier
copy overlapped an unlicensed external repository; `cve-2022-0185` therefore
supports `type-a` (without PoC) only. The `cve-2022-0995/poc.c` file
matches its [author's earlier blog example](https://1nzag.github.io/study/linux_kernel/case_study/cve_2022_0995_part2).
This notice does not grant permission to distribute any unlicensed third-party
code.

The dataset Dockerfiles download and build Linux kernels and other packages.
Distributing the resulting images also requires preserving the applicable
licenses, notices, and source availability for their actual contents.

Upstream Linux kernel licensing rules:
https://www.kernel.org/doc/html/latest/process/license-rules.html
