<img src="assets/audio-to-text.webp" width="100%" alt="Audio to Text · EXPC — кинолента превращается в текст / film turns into text">

**[Русский](#русский) · [English](#english)**

## Русский

Audio to Text превращает аудио и видео в текст на компьютере под Windows. Программа разделяет реплики по говорящим, переводит речь на русский и сохраняет результат в **TXT, DOCX или JSON**. Обработку можно возобновить после перерыва.

**Опубликованы исходники 2.0.5.** Разработка интерфейса приостановлена. Проверки завершены частично. Готового portable-пакета, релизного тега и экспериментальной версии 2.0.6 в публикации нет.

### Как это работает

- FFmpeg извлекает звук. faster-whisper распознаёт речь с поддержкой **NVIDIA CUDA**, а pyannote разделяет реплики по говорящим.
- NLLB переводит текст на русский на **CPU**. Для терминологии доступны словари TCM.
- Интерфейс написан на Rust и Slint (2.0.5). Версия движка Python зафиксирована на 1.5.7.

<table><tr>
<td width="52%"><img src="assets/video-ru.webp" width="100%" alt="Три участника видеозаписи по очереди говорят. В субтитрах рядом с каждой репликой появляется номер спикера."></td>
<td><strong>Из видео в текст</strong><br><br>В интервью участвуют трое. Когда один собеседник сменяет другого, в расшифровке появляется номер нового спикера. Так проще найти вопрос и ответ на него.</td>
</tr></table>

<details>
<summary>Подготовка среды и запуск из исходников</summary>

Нужны отдельно подготовленные Python venv, FFmpeg/FFprobe, совместимые NVIDIA/CUDA библиотеки, разрешённые загрузки моделей и `vendor/text_lid/langid` 1.1.6. Модели, vendor, venv, input/output, кэши, логи и личная конфигурация исключены из Git. Токен Hugging Face хранится только в локальном окружении. Инвентаризация ниже не является инструкцией воспроизводимой установки с нуля.

Для текущего backend используется локальная копия `config_v157.example.json` под именем `config_v157.json`; существующую конфигурацию не перезаписывайте. Старые тесты могут требовать аналогичные копии v155/v156. Приватные роли говорящих и словари храните вне Git. Сборке UI нужны Rust и Windows SDK resource compiler; Cargo.lock включён.

После подготовки среды `Audio2Text.bat` вызывает `START_V157.bat` для запуска движка.

</details>

<details>
<summary>Проверки и лицензирование</summary>


Rust: **34 PASS / 1 GUI-тест пропущен**, fmt и Clippy PASS; есть предупреждение компилятора о замене hardlink на копирование. Последняя проверка включённых Python-тестов: **155 PASS / 1 ошибка окружения**, всего 156; создание hardlink завершается WinError 5. При публикации Python/backend не изменялись. LIVE GUI, перенос на другой компьютер и portable gate не подтверждены. Полная автономная проверка чистого clone не заявляется; некоторые тесты требуют локальной среды. Не запускайте пропущенный Explorer-тест без отдельного разрешения.

**LICENSE собственного кода отсутствует: владелец отложил решение.** Публикация не означает предоставление проектом открытой лицензии. Зависимости и модели сохраняют собственные условия. Slint требует выбора и соблюдения подходящей лицензии, включая атрибуцию при Royalty-Free варианте. Веса NLLB используют CC-BY-NC-4.0. Бинарные зависимости и модели не распространяются. Подробности: [аудит лицензий](docs/DEPENDENCY_LICENSES.md).

</details>

## English

Audio to Text transcribes audio and video locally on Windows. It labels speakers, translates speech into Russian and exports **TXT, DOCX or JSON**. You can resume interrupted jobs.

**Source code 2.0.5** · UI development is paused and validation is partial. This publication excludes portable builds, release tags and experimental version 2.0.6.

### How it works

- FFmpeg extracts audio. faster-whisper transcribes speech with **NVIDIA CUDA** support, and pyannote labels speakers.
- NLLB translates text into Russian on the **CPU**. TCM terminology dictionaries are included.
- The Rust/Slint interface is at 2.0.5. The Python backend is frozen at 1.5.7.

<table><tr>
<td><strong>From audio to text</strong><br><br>The same conversation continues in an audio file. Each speaker gets a separate line in the Russian transcript, so you can follow the exchange without replaying the recording.</td>
<td width="52%"><img src="assets/audio-en.webp" width="100%" alt="A microphone picks up three voices. Their lines appear one by one in a Russian transcript."></td>
</tr></table>

<details>
<summary>Environment and launch from source</summary>

Supply a separately provisioned Python venv, FFmpeg/FFprobe, compatible NVIDIA/CUDA libraries, authorized model downloads and `vendor/text_lid/langid` 1.1.6. Models, vendor payloads, environments, input/output, caches, logs and private configuration are excluded. Keep Hugging Face credentials in the local environment. The inventory below is observational, not a complete lock or verified fresh-install recipe.

Use a local copy of `config_v157.example.json` named `config_v157.json`; preserve any existing configuration. Older tests may need equivalent v155/v156 copies. Keep private speaker roles and dictionaries outside Git. UI builds require Rust and the Windows SDK resource compiler; Cargo.lock is included.

Once the environment is ready, `Audio2Text.bat` calls `START_V157.bat` to launch the backend.

</details>

<details>
<summary>Validation and licensing</summary>


Rust: **34 PASS / 1 GUI test ignored**, fmt and Clippy PASS, with compiler warnings about hardlink-to-copy fallback. Latest included Python regression run: **155 PASS / 1 environment error**, 156 executed; hardlink creation fails with WinError 5. Python/backend code did not change during publication. LIVE GUI, fresh-machine deployment and full portable acceptance remain unverified. Some tests require the local runtime; a self-contained clean-clone test suite is not claimed. Do not run the ignored Explorer test without separate authorization.

**No project LICENSE has been selected; the owner deferred that decision.** Publication does not grant an open-source license from this project. Dependencies and models retain their own terms. Slint requires an appropriate license route and compliance, including attribution under its Royalty-Free option. NLLB weights use CC-BY-NC-4.0. Neither dependency binaries nor model weights are distributed here. See the [license audit](docs/DEPENDENCY_LICENSES.md) for scope and outstanding binary-distribution checks.

</details>

<details>
<summary>Проверенная конфигурация / Observed runtime inventory</summary>


Python 3.12.10; NVIDIA RTX 5060 / driver 616.92; torch/torchaudio 2.11.0+cu128; faster-whisper 1.2.1; ctranslate2 4.8.1; pyannote.audio 4.0.7; transformers 5.0.0; sentencepiece 0.2.1; numpy 2.4.6; librosa 0.11.0; soundfile 0.14.0; python-docx 1.2.0; psutil 7.2.2.

Графика интерфейса и общие словари включены. Бинарные сборки, частные медиаданные и связанный с ними тест исключены. Правила `.gitattributes` сохраняют исходные байты для проверки SHA256. Временные данные тестов размещаются в `tests/.runtime`.

Required UI source artwork is included; compiled artifacts are not. `.gitattributes` preserves exact bytes for frozen-source SHA256 validation. Included dictionaries contain generic terminology mappings. Private regression media and its dedicated test remain outside Git. Test scratch data belongs in ignored `tests/.runtime`.

</details>

## Документы / Project records

- [Состояние проекта · Current checkpoint](docs/EXPC_CHECKPOINT.md)
- [Отложенные задачи · Paused backlog](docs/EXPC_BACKLOG.md)
- [Аудит публикации · Public audit](docs/PUBLIC_AUDIT_V205.md)
- [Лицензии зависимостей · Dependency licenses](docs/DEPENDENCY_LICENSES.md)
- [Зависимости Rust для Windows · Windows Rust dependency inventory](docs/DEPENDENCY_LICENSES_WINDOWS.json)
- [Проверка версии · Baseline validation](docs/GIT_BASELINE_V205.md)
- [Хеши исходников · Source SHA256 manifest](docs/V205_SOURCE_SHA256.json)
