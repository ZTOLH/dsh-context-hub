[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-context-hub — Kontekst Mərkəzi

DeepSeek Harness (DSH) üçün kontekst sıxılması, yaddaş və analitikanı bir paketdə birləşdirən tək plaqin: bir dəfə quraşdırma, host tərəfində quruluş tələb etməyən təmiz ESM JavaScript, məlumatlar yerli SQLite-da.

## Əsas Xüsusiyyətlər

- Yaddaş: turn/end zamanı cari model 5 keyfiyyət meyarından keçən strukturlaşdırılmış xatirələri çıxarır və SQLite-a yazır
- Xatırlama: açar söz + FTS5 trigram hibrid qiymətləndirməsi, sinonim genişləndirməsi, sahə çəkiləri və zaman sönümü, istəyə bağlı vektor oxşarlığı; növbəti addıma «yalnız istinad üçün» kimi daxil edilir
- Sıxılma: DSH-nin yerli kompaktlaşdırmasından istifadə edir; compactor: hub olduqda summarize() -ı əhatə edir və xülasələri axtarıla bilən xatirə kimi saxlayır
- Bərpa: sıxılmış hissələr daxil olmaqla tam jurnalda axtarış, seq aralığı, xülasə üzrə bərpa və ya N addım geri qaytarıla bilən unfold
- Analitika və audit: token sərfi, su nişanı, yaddaş tərkibi, yumşaq silmə, audit zənciri, JSON ixracı, əlaqə qrafı və mesaj indeksi
- Sərt büdcə: hər xatırlama üçün 1200 token və 4000 ms limit; 7 dilli panel, dərhal keçid

## Sürətli Başlanğıc

Quraşdırma (npm, slim paket): `plugin_manager install_bundle(target="dsh-context-hub@1.8.1")`
Və ya Marketplace → Add Index → Context Hub; yerli qovluq və ya asılılıqlarla .tgz də dəstəklənir.
Mənbəni redaktə etdikdən sonra yenidən quraşdırmadan yükləmək: `plugin_manager set_plugin(target="include:dsh-context-hub", enabled=true)`
Əmrlər: `/context-hub compact`, `/context-hub status`, `/context-hub review`, `/context-hub forget/supersede/audit/log/export`.

## Sistem Tələbləri

Paket dəstəyi olan DeepSeek Harness; quraşdırma üçün Node.js/npm; yerli vektorlar `cd embed && npm install --ignore-scripts` tələb edir.

## Qeydlər

- ctx.tools.register içindəki `parameters` / `output.schema` standart JSON Schema olmalıdır (`required: [...]` massivi).
- Tam sənədlər və spesifikasiyalar docs/ və docs/i18n/ da Çin və İngilis dillərindədir.

## Lisenziya və Kreditlər

Repozitoriyadakı LICENSE-ə baxın; npm-də dsh-context-hub adı ilə dərc olunub.

---

Bütün detallar, ekran görüntüləri və texniki qeydlər üçün baxın [Tam Çin sənədləri](../../../README.md)

