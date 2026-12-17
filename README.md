# WEIGHTERA

[Kurulum ve güncellemeler · Setup and updates](https://kenan6714.github.io/weightera/)

Türkçe · English · Français · Deutsch

Bu depo cihazın QR koduyla açılan destek sayfasını ve yayın durumunu içerir.
Çevrimdışı bağlantı kılavuzunu sayfadan indirebilirsiniz.

The support page is published from the main branch. The guide version is independent of device firmware. 

## References

[WEIGHTERA 1.1.0 · WEIGHTERA-LIB-2](WEIGHTERA-1.1.0.wtr)

Mersen ve Schunk için kod ve uygulama birlikte seçilir. GENERAL, üreticinin genel uygulama aralığını belirtir. Ticari kömür kodu değildir. Makine üreticisinin verisini öncelikli kullanın. Düz tek kömür ve oluksuz yüzey için geçerlidir. Nominal değer tolerans tanımlamaz. Önceki Mersen paketi dahildir.

| Source | Scope | Conversion to kPa |
| --- | --- | --- |
| [Mersen](https://www.mersen.com/sites/default/files/files_imported/2-ptt-carbon-brush-technical-guide-mersen.pdf#page=15) | 18 grades, pp. 15–17 | kPa |
| [Schunk](https://backend.schunk-group.com/Schunk/BU-Industry/Documents/Brochures/Current-Transmission/Schunk-Industry-Application-Recommendation-EN.pdf#page=3) | 20 grades, pp. 3–8. Current density and speed are guidelines. | hPa × 0.1 |
| [Morgan](https://www.morganelectricalmaterials.com/media/ry5jzzqg/technicalhandbookglobalproof_0.pdf#page=7) | General industrial and traction. Check exceptions for treated grades, vibration, small brushes and collector eccentricity. | gf/cm² × 0.0980665 |
| [Helwig Carbon](https://helwigcarbon.com/wp-content/uploads/2026/04/2025-Carbon-Brush-Pocket-Guide-single-pages-2.pdf#page=12) | General applications, flat brushes only | psi × 6.894757293 |
| [Electrographite Carbon Co.](https://electrographite.co.za/customer-support/additional-information-regarding-carbon-brushes/brush-pressure/) | General machine categories | cN/cm² × 0.1 |

GENERAL is an application reference, not a grade. Values from different publications are independent. Check machine specifications and operating conditions. The measurement grouping is a suggested workflow. Confirm the actual holder arrangement.

## Mersen 1.0.0
[WEIGHTERA-LIB-2](WEIGHTERA-Mersen-1.0.0.wtr) · [Mersen technical guide, pp. 15–17](https://www.mersen.com/sites/default/files/files_imported/2-ptt-carbon-brush-technical-guide-mersen.pdf#page=15)

Selected application data for flat, single brushes on plain surfaces. Verify material, speed, current density and machine specifications before use. Steel/Bronze and Steel/CuNi denote the ring materials listed by the guide. For DC light traction verify current density directly with the manufacturer. An equal lower and upper value indicates a nominal target only. No acceptance limits are inferred. This independent selection is not a certification or manufacturer endorsement.
