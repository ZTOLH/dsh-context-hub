[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Context Hub

Bütün kompaksiya, xeyrliyyat və təcrübələri bir DSH paketində birlikdə birləşdirən bir plugin: bir dəfə installe edilir, ana bilgisayarda tək build qaydası olmadan, sadə ESM JavaScript ilə işlənir və məlumatlar yerli SQLite-də saxlanır

## Öňki aýratynlyklar

- Xeyrliyyat: əməlde və ya bitdikdə, hazır model strukturlaşdırılmış xeyrliyyatı çıxarır və 5 kvalitet kriteriyasına görə yazılır SQLite-də
- Təqdim: hibrid sözdən + FTS5 trigram nəzərə alma, sinonim genişlənməsi, əsasın və zamanın azalması ilə, vektor mənfiyyətindən istifadə edilə bilər; sonrakı addım üçün yalnız referans kimi daxil edilir
- Täküz qalıbı: context_hub_probe, öz təyin edilmiş sorgularla top-k hit nöqtəsini sinir; context_hub_explain, əsas elementlərin nöqtələrini təqdim edir
- Qərariyyat: sessiya/projekt/global dərəcələri, TTL arxivləşməsi, kapasitetin çıxarılması və çatışma üstünlüyü qalıbı
- Birləşmə: yerli DSH birləşməsini yenidən istifadə edir; kompaktor ilə: hub, summarize() funksiyasını əhatə edir və ötürülən əsasları axtarılabilir xəbərlər kimi saxlayır
- Qısdırılmış ərzin qaytarma: tam sessiya logunu axtarır, qısdırılmış ərzini daxil edir və sıra ərzində, ötürülən əsasda və ya geri qaytarılabilir açma ilə əsas mətni qaytarmaq
- Məlumatlar və nəzərə alma: kontekst səhifəsi və ümumi token, təşkilin tərkibini, çıxarılma qalıbını, suyu, qısdırılmış ərz, son birləşmə, xeyliyyatın tərkibini, mesaj indeksini, maliyyə nəzəriyyatını, yumuşaq silinməni, nəzərə alma zincirini və JSON eksportunu əhatə edir
- Qısa qalıb: bir əsas qaytarma yığılmaz 1200 token və 4000 ms; səhvlər zamanında heç bir şey yığılmaz və yalnız qaytarma-səhvləri qeyd olunur

## Tizden başlamak

Yüklə (npm, minimal paket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Yox, Market yerindən -> Index əlavə et -> Context Hub; yerli dizinlər və.tgz arxivləri ilə məlumatlar da dəstəklənir
Mənbəni dəyişdikdə yenidən yükləmək üçün yenidən yükləmək olmadan: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Komandalar: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`

## Çykgytlar

DeepSeek Harness, paket dəstəyi ilə; Node.js/npm üçün yükləmə; yerli vektorlar üçün `cd embed && npm install --ignore-scripts`

## Ýapyklamalar

- ctx.tools.register-də `parameters` / `output.schema` standart JSON Schema (`required: [...]` massiv) olmalıdır
- Tam doqulat va təyinatlar Simplified Chinese va Ingiliz dili dəstələrində docs/ va docs/i18n/ kataloqlarında yerləşir.

## Lisans we kreditler

Repositorydə LICENSE ni görün; npm-da dsh-context-hub kimi nəşr olunub.

---

Galyberse - de, bu barada köpräk bilmek üçin [Gümraçlanan Çinçe okamak](../../../README.md)

