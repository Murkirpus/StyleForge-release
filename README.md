# StyleForge: готовые сборки

Здесь лежат собранные версии **StyleForge** для Windows x64. Это бесплатный конструктор стилей Yamaha (`.sty`): открываете несколько стилей, перетаскиваете из них секции и партии в свой, правите ноты и сохраняете готовый стиль.

[English below](#english)

![Главное окно StyleForge](images/styleforge-main-window.webp)

## Скачать

**[Последняя версия → Releases](https://github.com/Murkirpus/StyleForge-release/releases/latest)**, файл `StyleForge-<версия>-x64.zip`.

1. Распакуйте папку куда угодно и запустите `styleforge.exe`. Устанавливать ничего не нужно.
2. Вверху справа выберите «Выход»:
   - **MIDI-порт** клавиатуры или модуля: стиль звучит на инструменте;
   - **Компьютер (банк SF2)**: стиль звучит через звуковую карту. Банк выбирается в «Настройках», в архиве его нет. Подойдёт, например, [NeoGM](https://musical-artifacts.com/artifacts/2373) (2,7 ГБ).
3. Нажмите «Добавить стили…» или перетащите файлы `.sty` в окно.

Подробное описание и список клавиш лежат в `README.md` внутри архива.

## Что умеет

![Редактор нот](images/styleforge-note-editor.webp)

- Собирает стиль из секций и отдельных партий разных стилей. Исходные файлы не меняются.
- Играет собранное сразу, с аккордами от MIDI-клавиатуры или кнопок на экране.
- Редактор нот, запись с клавиатуры, квантование, голоса, громкость, эффекты и правила CASM.
- Сохраняет SFF2 (CASM v2) и SFF1 (CASM v1).
- Русский и английский язык.

## Состав архива

- `styleforge.exe`: программа;
- `libfluidsynth-3.dll`, `sndfile.dll`: [FluidSynth](https://github.com/FluidSynth/fluidsynth) 2.6.4 и [libsndfile](https://github.com/libsndfile/libsndfile) из официального выпуска FluidSynth для Windows x64, без изменений (LGPL 2.1, текст лицензии в `licenses`). Нужны только для звука через банк SF2.

Подробнее: [статья о StyleForge на murkir.com](https://murkir.com/styleforge-konstruktor-stilej-yamaha-sty). Играть готовыми стилями можно в [RustHost](https://github.com/Murkirpus/RustHost-release).

Связаться: [murkir.com](https://murkir.com/), Telegram [@Murkir_Security](https://t.me/Murkir_Security).

Yamaha — торговая марка Yamaha Corporation. Программа с ней не связана.

---

# English

Ready builds of **StyleForge** for Windows x64, a free constructor of Yamaha styles (`.sty`). Drag sections and parts of several styles into your own, play it at once, edit the notes and save the style as SFF2 or SFF1.

**[Download the latest version](https://github.com/Murkirpus/StyleForge-release/releases/latest)**, unpack it anywhere and run `styleforge.exe`. The language is chosen in Settings («Настройки», top right). Then choose the output: a MIDI port, or the computer with an SF2 bank of yours (none is included).

Yamaha is a trademark of Yamaha Corporation. This program is not affiliated with it.
