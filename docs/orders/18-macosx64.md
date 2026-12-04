# ЗАКАЗ 18: `macosX64` в `net-interfaces`

## Задача

Добавить таргет `macosX64` (Intel-мак). Это последняя незакрытая цель в
библиотеке — все остальные уже есть.

## Контекст

`pw.binom.net:interfaces:1.0.0` — зависимость `net-socket`, из-за которой
`net` не может объявить `macosX64`:

```
Couldn't resolve dependency 'pw.binom.net:interfaces:1.0.0'
The dependency should target platforms: [linuxArm64, linuxX64, macosArm64, macosX64]
Unresolved platforms: [macosX64]
```

Репозиторий: `https://github.com/caffeine-mgn/net-interfaces` (GitHub, не
Gitea!). Публикуется в **Maven Central** через vanniktech, версия — из тега.

## Что уже проверено (не перепроверять)

```
сборка на маке:  :compileKotlinMacosX64  → BUILD SUCCESSFUL
артефакт:        build/classes/kotlin/macosX64/main/klib/net-interfaces/default/
                   targets/macos_x64/included/libnetif.a
тесты:           :macosArm64Test  16/16 (5+8+3), failures=0
                 :macosX64Test    SKIPPED   ← Rosetta на arm-маке, это норма
```

⚠️ **Cinterop `netif` не собирается на Linux** — только на маке. Все Apple-
проверки делать через `ssh subochev@mac.xx`, клон `~/net-interfaces` уже есть.

## Пункт 1. Объявить таргет

Файл: `build.gradle.kts`

```kotlin
    macosArm64()
    macosX64()
```

⚠️ Порядок: `macosArm64` перед `macosX64` — так в остальных наших
библиотеках.

## Пункт 2. Source sets

Ничего менять не нужно: `nativeMain` уже общий для всех native-таргетов,
`macosX64Main` унаследует его автоматически через `applyDefaultHierarchyTemplate`
(или ручную иерархию — проверить по файлу, как сделано).

Проверить, что `:compileKotlinMacosX64` видит `NetworkInterfaces.native.kt`
и `Routing.native.kt` из `nativeMain`.

⚠️ Если в `build.gradle.kts` есть блок вида
`sourceSets.matching { it.name.startsWith("macos") }.configureEach { dependsOn(...) }`
— таргет подхватится сам. Если перечисление руками
(`listOf("macosArm64")`) — добавить `macosX64` в список.

## Пункт 3. README

Файл: `README.md` (и `README.ru.md`, если есть)

Таблица «Supported targets», строка macOS:

```markdown
| macOS | `macosArm64`, `macosX64` |
```

⚠️ Проверить, есть ли `README.ru.md`. Если есть — править оба.

⚠️ Версию в README не менять: она подставляется из тега.

## Пункт 4. CI release

Файл: `.github/workflows/release.yml`

Строка 105: `runs-on: macos-latest`. Публикация уже идёт с мака — значит
`macosX64` попадёт в неё автоматически после объявления таргета.

⚠️ Проверить шаг, который проверяет артефакты после публикации (если есть) —
там может быть список платформ, куда нужно добавить `macosx64`.

```bash
grep -n "macosarm64\|macosx64\|for target in" .github/workflows/release.yml
```

⚠️ Артефакт в Maven Central называется `net-interfaces-macosx64`. Не
`macosX64` — строчными.

## Пункт 5. Проверка

### На маке (обязательно)

```bash
ssh subochev@mac.xx
cd ~/net-interfaces
git pull            # или сбросить и склонировать заново

./gradlew :compileKotlinMacosX64 :compileKotlinMacosArm64 --no-daemon
# BUILD SUCCESSFUL

find build/classes/kotlin/macosX64 -name "*.a"
# targets/macos_x64/included/libnetif.a   ← ОБЯЗАТЕЛЬНО проверить наличие

./gradlew :macosArm64Test --no-daemon
# 16 тестов, failures=0

./gradlew :macosX64Test --no-daemon
# SKIPPED — Rosetta, это норма. НЕ считать провалом.
```

⚠️ `BUILD SUCCESSFUL` без `find ... *.a` ничего не доказывает: cinterop может
тихо отключиться (`cross compilation ... has been disabled`). Это уже было
дефектом дважды.

### На Linux (не сломать)

```bash
./gradlew :compileKotlinLinuxX64 :compileKotlinLinuxArm64 :compileKotlinMingwX64 --no-daemon
./gradlew :linuxX64Test --no-daemon
# число тестов не должно уменьшиться
```

⚠️ Apple-задачи на Linux будут SKIPPED/disabled — это норма, не падение.

## Пункт 6. Релиз

Это **Maven Central**, не Nexus. Публикация — тегом:

```bash
git tag 1.0.1        # или 1.1.0, если считаем minor
git push origin 1.0.1
# GitHub Actions release.yml отработает: test → publish с macos-latest
```

⚠️ Креды для Maven Central в CG-секретах GitHub (`OSSRH_USERNAME`,
`OSSRH_PASSWORD`, `SIGNING_*`). Ничего не хардкодить.

⚠️ **Проверить фактом**, что артефакт появился:

```bash
V=1.0.1
for t in macosx64 macosarm64 linuxx64 linuxarm64 mingwx64; do
  printf "%-12s " "$t"
  curl -s -o /dev/null -w "%{http_code}\n" \
    "https://repo1.maven.org/maven2/pw/binom/net/net-interfaces-$t/$V/net-interfaces-$t-$V.klib"
done
```

Должно быть всё `200`. Maven Central индексируется с задержкой — подождать
5-15 минут, повторять.

⚠️ Если `macosx64` не появился, а остальные есть — таргет не объявился или
CI не подхватил. Разбираться, не «подождать ещё».

## Пункт 7. После релиза — вернуть `net` к macosX64

Когда `interfaces` с `macosX64` опубликован:

1. в `net-socket/build.gradle.kts` поднять `pw.binom.net:interfaces` на новую
   версию;
2. в `net-core`, `net-socket`, `net-coroutines` объявить `macosX64()`;
3. **пока НЕ входит** в `jniTargets` для `net-core`? Проверить: если JNI-
   библиотека `net-jni` собрана только под `macos-arm64`, потребитель на
   Intel-маке `net-core` получит её, но `native/macos-x64/libnet-jni.dylib`
   не найдёт. Значит либо собрать оба `.dylib` (кросс arm64→x64 на маке
   работает — Xcode SDK умеет), либо не обещать JNI на Intel.

⚠️ Это пункт для ОТДЕЛЬНОГО заказа по `net`. Здесь — только `interfaces`.

## Чего НЕ делать

- НЕ пробовать собрать Apple-таргеты на Linux — они молча отключаются.
- НЕ менять версию в `build.gradle.kts` (она из тега).
- НЕ публиковать в Nexus — `interfaces` живёт в Maven Central.
- НЕ считать `macosX64Test SKIPPED` провалом.
- НЕ трогать остальные таргеты.
- НЕ добавлять `macosX64` в `net` в этом заказе.

## Отчёт

1. `find build/classes/kotlin/macosX64 -name "*.a"` — путь и размер.
2. `:macosArm64Test` — число тестов, failures.
3. `:macosX64Test` — SKIPPED или запустился (и почему).
4. Номер тега и прогон CI (id + статус).
5. Таблица Maven Central: 5 платформ, коды ответов.
6. Есть ли `README.ru.md` и обновлён ли он.
