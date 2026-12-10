# Larp 1.3.1-rc.2 (GTX 16xx / no-DXR 1.1) — готовая сборка

> Полная сборка на базе **Larp v1.3.1-rc.2** с фиксами для видеокарт без DXR Tier 1.1 (например, **GTX 1660 SUPER 6 GB**).  
> Full build based on **Larp v1.3.1-rc.2** with fixes for GPUs without DXR Tier 1.1 (e.g. **GTX 1660 SUPER 6 GB**).

---

## Русский

### Что внутри
Это **готовая сборка** (все файлы уже на месте), не патч. В неё уже включено:

- Патченный `bin/larp.exe` (база **v1.3.1-rc.2**).
- Фиксы **PR #1918 + PR #4576** для GPU без inline ray tracing (`!host_inline_rt()`).
- Папка `bin/shader-replace/no-rt/` (5 DXIL + `heap-2097152/`).

На RTX / DXR 1.1 поведение не должно меняться.

### Что исправляет
- Тёмные/сломанные тени и освещение в интерьерах на GTX 16xx (no-DXR 1.1).
- Белые полы/стекло и пересвет «небом» в помещениях.
- Мерцающие чёрные точки по краям геометрии.
- Отключены мёртвые RT-проходы на no-RT GPU (небольшой плюс к FPS).

### Как установить / запустить
1. Скачайте и распакуйте сборку.
2. Запускайте как обычный Larp (`bin/larp.exe` / ваш обычный ярлык или скрипт).
3. Ничего дополнительно копировать не нужно — все нужные файлы уже внутри.

### Рекомендуемые настройки (6 GB VRAM)
В `options.ini`:

- `stream_budget = 2000`–`2500` (можно оставить `default`, но если текстуры мигают/пропадают на 6 GB — поставьте **2000–2500**).

В игре (меню **F10**):

- **Глобальное освещение (Global Illumination)** = **High / Высокое**.

Опционально: профиль Xbox Series S (`preset = s`) — легче для 6 GB VRAM.

### Первый запуск
Первый запуск может быть **долгим** (компиляция шейдеров/пайплайнов на no-DXR GPU). Это нормально, просто подождите.

### Известная проблема: чёрный экран телефона
В этой сборке приоритет отдан фиксу освещения/интерьеров, поэтому есть компромисс:

- ✅ Белые полы/пересвет в помещениях исправлены.
- ❌ **Экран внутриигрового телефона может быть чёрным** (рамка видна, дисплей чёрный).

**Причина:** на GPU без DXR 1.1 пропускаются проходы `CS_Primary_RegisterAllocationRequests` / `CS_Primary_UpdateVirtualTable` (часть PR #4576), из-за чего часть материалов, завязанных на light-probe, теряет подсветку.

Если вам важнее рабочий телефон, нужен вариант сборки **без** пропуска этих двух проходов (но тогда в помещениях может вернуться часть белых полов/стекла/пересвета от неба).

### Откат / чистая версия
Для сравнения используйте оригинальный стоковый `larp.exe` от Larp v1.3.1-rc.2 (без этого фикса).

---

## English

### What's included
This is a **full ready-to-use build** (all files included), not a patch. It already contains:

- Patched `bin/larp.exe` (based on **v1.3.1-rc.2**).
- **PR #1918 + PR #4576** fixes for GPUs without inline ray tracing (`!host_inline_rt()`).
- `bin/shader-replace/no-rt/` folder (5 DXILs + `heap-2097152/`).

RTX / DXR 1.1 behavior should remain unchanged.

### What it fixes
- Dark/broken shadows and indoor lighting on GTX 16-series (no DXR 1.1).
- White floors/glass and indoor sky bleed.
- Flickering black spots at geometry edges.
- Skips dead RT passes on no-RT GPUs (small FPS gain).

### How to install / run
1. Download and extract the build.
2. Run it like a normal Larp build (`bin/larp.exe` / your usual shortcut or script).
3. No extra file copying needed — everything is already included.

### Recommended settings (6 GB VRAM)
In `options.ini`:

- `stream_budget = 2000` to `2500` (or keep `default`; if textures flicker/disappear on 6 GB, set **2000–2500**).

In-game (**F10** menu):

- **Global Illumination** = **High**.

Optional: Xbox Series S profile (`preset = s`) is easier on 6 GB VRAM.

### First launch
The first launch may take a **long time** (shader/pipeline compilation on no-DXR GPUs). This is normal — just let it finish.

### Known issue: black phone screen
This build prioritizes the indoor/lighting fix, so there is a tradeoff:

- ✅ White floors / indoor sky bleed are fixed.
- ❌ **The in-game phone screen may be black** (frame visible, display black).

**Cause:** on GPUs without DXR 1.1, the `CS_Primary_RegisterAllocationRequests` / `CS_Primary_UpdateVirtualTable` passes are skipped (part of PR #4576), so probe-lit materials can lose lighting.

If you need a working phone screen, use a build variant that keeps these two primary-probe passes enabled (but some indoor white floors/glass/sky bleed may return).

### Rollback / clean version
Use the original stock `larp.exe` from Larp v1.3.1-rc.2 (without this fix) for comparison.
