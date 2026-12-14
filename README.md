# Görüntü adli bilişimi ve sahte (deepfake) görüntü tespiti

YMH449 Görüntü İşleme Teknikleri · Hafta 14 · Sunum 6 · Ata Sakik

Bir fotoğrafı önce kendimiz sahteleştiriyoruz, sonra EXIF, hata seviyesi analizi (ELA), SIFT ile kopyala-taşı tespiti ve hazır bir yapay zekâ dedektörüyle inceliyoruz. Her yöntemin nerede işe yaradığını ve nerede yanıldığını ölçüyoruz.

[![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AtaSakik/goruntu-adli-bilisimi/blob/main/goruntu_adli_bilisimi.ipynb)

## Dosyalar

| Dosya | İçerik |
|---|---|
| `goruntu_adli_bilisimi.ipynb` | Canlı uygulama defteri (çıktıları kayıtlı) |
| `sunum.pptx`, `sunum.pdf` | Konu anlatımı slaytları (yalnızca teslim zip'inde) |
| `veri/` | Örnek görüntüler ve önceden hesaplanmış dedektör puanları |
| `requirements.txt` | Yerel kurulum için paketler |
| `LICENSE` | Kodun lisansı (MIT) |

## Kurulum

**Colab (önerilen):** Yukarıdaki düğmeye tıklayın, ardından *Çalışma zamanı → Tümünü çalıştır*. GPU gerekmez, yaklaşık bir dakika sürer. Örnek görüntüleri ilk hücre kendisi indirir.

**Kendi bilgisayarınızda:** Python 3.10 veya üzeri gerekir.

```
pip install -r requirements.txt
jupyter lab goruntu_adli_bilisimi.ipynb
```

`veri` klasörü defterin yanındaysa indirme yapılmaz. Dedektör modeli (87 MB) ilk çalıştırmada Hugging Face'ten iner, sonraki çalıştırmalarda bilgisayardan okunur.

14 Aralık 2026'da Google Colab'da ve Windows 11 üzerinde Python 3.12 ile baştan sona çalıştırılıp doğrulandı.

## Veri kaynakları ve lisanslar

| Dosya | Kaynak | Lisans |
|---|---|---|
| `veri/kapadokya.jpg` | [Wikimedia Commons, Netha Hussain, 23 Eylül 2022](https://commons.wikimedia.org/wiki/File:Aerial_view_of_Cappadocia_from_hot_air_balloon_70.jpg) | CC0 |
| `veri/voyager.png` | [Aynı seriden 72 numaralı fotoğraf](https://commons.wikimedia.org/wiki/File:Aerial_view_of_Cappadocia_from_hot_air_balloon_72.jpg), kesilip aydınlatıldı | CC0 |
| `veri/dedektor/kopek_gercek.jpg` | [Wikimedia Commons, ABD Ordusu, Genesis Gomez, 2017](https://commons.wikimedia.org/wiki/File:Army_Trials_2017_at_Fort_Bliss_170406-A-MN612-0371.jpg) | Kamu malı |
| `veri/dedektor/yuz_gercek.png` | NASA, astronot Eileen Collins (`skimage.data.astronaut`) | Kamu malı |
| `veri/dedektor/*_imagen4.webp`, `*_gptimage26.webp` | [Rapidata, Text-to-Image Human Preferences](https://huggingface.co/datasets/Rapidata/text-to-image-human-feedback-benchmark), doi:10.57967/hf/12150 | CC BY 4.0 |
| `veri/c2pa_imzali.jpg` | Kapadokya fotoğrafı, [c2pa-python](https://github.com/contentauth/c2pa-python) test sertifikasıyla imzalandı | CC0 |

Üretilmiş portrelerdeki kişiler gerçek değildir.

**Hazır model:** [CommunityForensics-DeepfakeDet-ViT](https://huggingface.co/buildborderless/CommunityForensics-DeepfakeDet-ViT) (MIT), Park ve Owens, CVPR 2025.

**Kod:** MIT lisansı.

## `dedektor_olcumu.csv` nasıl hazırlandı?

Aynı dedektör, resmî ön işlemesiyle ve 0,5 eşiğiyle 1.603 görüntüde bir kez çalıştırıldı. Dosyada görüntüler değil, yalnızca puanlar vardır.

| Kaynak | Görüntü | Lisans |
|---|---|---|
| [OpenFakeTiny](https://huggingface.co/datasets/ComplexDataLab/OpenFakeTiny) test bölümü | 641 gerçek, 609 üretilmiş | CC BY-NC 4.0 (OpenFake) |
| [DiffusionDB](https://huggingface.co/datasets/poloclub/diffusiondb), fotoğraf istemleri | 90 üretilmiş | CC0 |
| [Rapidata 2024](https://huggingface.co/datasets/Rapidata/Flux_SD3_MJ_Dalle_Human_Coherence_Dataset) | 125 üretilmiş | CDLA-Permissive-2.0 |
| Rapidata 2026, üç istem ve toplam 61 üretici | 138 üretilmiş | CC BY 4.0 |

Veri setleri farklı biçimde hazırlandığı için oranlar kesin bir sıralama değil, bir eğilim gösterir.

## Kaynaklar

1. H. Farid, "Image Forgery Detection," *IEEE Signal Processing Magazine*, 26(2), 2009. doi:10.1109/MSP.2008.931079
2. H. Farid, "Exposing Digital Forgeries From JPEG Ghosts," *IEEE Transactions on Information Forensics and Security*, 4(1), 2009. doi:10.1109/TIFS.2008.2012215
3. I. Amerini vd., "A SIFT-Based Forensic Method for Copy–Move Attack Detection and Transformation Recovery," *IEEE TIFS*, 6(3), 2011. doi:10.1109/TIFS.2011.2129512
4. J. Park, A. Owens, "Community Forensics: Using Thousands of Generators to Train Fake Image Detectors," CVPR 2025. arXiv:2411.04125
5. N. A. Chandra vd., "Deepfake-Eval-2024: A Multi-Modal In-the-Wild Benchmark of Deepfakes Circulated in 2024," 2025. arXiv:2503.02857
6. U. Ojha vd., "Towards Universal Fake Image Detectors that Generalize Across Generative Models," CVPR 2023. arXiv:2302.10174
7. C2PA, *Content Credentials: C2PA Technical Specification 2.5*, 2026. https://spec.c2pa.org
