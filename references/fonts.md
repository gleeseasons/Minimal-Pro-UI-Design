# Font selection and implementation

Follow the user's stated preferences. If missing and relevant, ask system versus custom fonts, then serif versus sans-serif. These defaults apply only when no specific custom family is requested.

| Choice | Default | Notes |
| --- | --- | --- |
| System | Appropriate platform font stack | A Web sans-serif stack can be `system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`. Check script coverage on target platforms. |
| Custom sans-serif | Plus Jakarta Sans; Source Han Sans SC or Noto Sans SC for Chinese | Do not assume Plus Jakarta Sans covers Chinese. Load the required script family and align weights visually. |
| Custom serif / Chinese Song-style | Source Han Serif SC or Noto Serif SC | Use official open-source releases and appropriate regional forms, such as SC or TC. Do not redistribute system SimSun files as an open-source font. |

For other scripts, choose an appropriately licensed family with verified coverage and record the pairing. Do not force Chinese font downloads for a project without Chinese content.

## Official sources

- [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans), [SIL OFL 1.1 license](https://github.com/tokotype/PlusJakartaSans/blob/master/OFL.txt).
- [Source Han Serif](https://github.com/adobe-fonts/source-han-serif), with font releases and license information.
- [Source Han Sans](https://github.com/adobe-fonts/source-han-sans).
- [Noto CJK](https://github.com/notofonts/noto-cjk), including Sans and Serif; [Serif license](https://github.com/notofonts/noto-cjk/blob/main/Serif/LICENSE) is SIL OFL 1.1.

## Implementation

1. Inspect existing font resources and loading conventions; reuse authorized, appropriate versions. Verify each selected file's source, license, script coverage, and weights. A font name alone is not evidence of permission.
2. Load fonts through the project's stack using self-hosting or suitable hosting. If resources are unavailable, report the limitation and actual fallback. Setting font-family alone does not prove the family loaded.
3. On the Web, provide fallbacks and `font-display: swap`. Load only needed weights and character sets; avoid downloading complete CJK families for a small amount of text. Respect licensing when subsetting.
4. When distributing font files, retain their required copyright and license notices. This Skill's MIT license does not replace third-party licenses. This package does not bundle font binaries.
5. Record final families, source links, versions, licenses, loading method, fallbacks, and actual verification in MPUD.md. Distinguish Latin and other script families where relevant.
