# История команды

Событие засчитывается, только если в issue есть ссылка на хеш/PR/review и короткое объяснение. Парная интеграция засчитывается обоим, если оба указали один хеш/PR и свою роль.

- [x] атомарные коммиты (по одному от каждого участника): @nickvlasov1 `a9b596c`; @vdanilyuk `933e036`; @Fugel7 `b5020a4`; @oneza `abc8fee`; @zhiraffik `4c77932`; @soldevvi `2bbbc91`; @joy1135 `4b65fc9`
- [x] естественный конфликт разрешён: [972dd8ac](https://github.com/Fugel7/p105/commit/972dd8ac27b307faa97e8a8f7d5f279b571a444b), [PR #3](https://github.com/Fugel7/p105/pull/3) — в `index.md` ветки серии 6 сохранены обе правки
- [ ] найдена внутренняя несогласованность: сценарий и коммит пока не зафиксированы
- [ ] git bisect: good=<hash>, bad=<hash>, culprit=<hash>
- [ ] решение: fix / revert / подтяжки — <ссылка>
- [ ] rebase: <old> → <new>
- [x] PR + review: [PR #1](https://github.com/Fugel7/p105/pull/1)–[PR #8](https://github.com/Fugel7/p105/pull/8); [review Fugel7 на PR #5](https://github.com/Fugel7/p105/pull/5#pullrequestreview-6096707424)
- [ ] cherry-pick / backport: <link>
- [ ] тег v0.4 и release notes
- [ ] TBD-шаг: короткая ветка, сразу в main — <hash>
- [ ] GitFlow-шаг: release-ветка + backport — <link>

## Рефлексия

Самым трудным оказалось параллельно менять общие `canon.md` и `index.md`. В ветке серии 6 конфликт `index.md` разрешили, сохранив изменения обеих сторон, но сюжетную согласованность отдельно не проверяли. Подтверждённых `fix`, `revert` или подтяжек пока нет. Все семь сцен влиты в `main`; перед тегом v0.4 нужно проверить сценарии непрерывности.

## Схема истории

```mermaid
gitGraph
  commit id: "skeleton"
  branch feature/canon
  commit id: "da60064 canon v1"
  checkout main
  merge feature/canon id: "a7e9a07 PR1"
  branch scene-1
  commit id: "a9b596c @nickvlasov S1"
  commit id: "eaac8ef index"
  checkout main
  branch scene/02-capitol-train
  commit id: "933e036 @vdanilyuk S2"
  checkout main
  merge scene/02-capitol-train id: "a9f7132 PR6"
  branch scene/zhiraffik-episode-05
  commit id: "4c77932 @zhiraffik S5"
  commit id: "9bf1b55 index"
  checkout main
  merge scene/zhiraffik-episode-05 id: "e3ca06c PR7"
  branch scene/episode-03
  commit id: "b5020a4 @Fugel7 S3"
  commit id: "05fdf6b sync main"
  checkout main
  merge scene/episode-03 id: "0a848e1 PR4"
  branch scene/scene04
  commit id: "abc8fee @oneza S4"
  commit id: "f0fc47d canon/index"
  commit id: "b270703 sync main"
  checkout main
  merge scene/scene04 id: "9cefdc7 PR5"
  branch scene/scene-06
  commit id: "2bbbc91 @soldevvi S6"
  commit id: "5ca4dbb sync main"
  checkout main
  merge scene/scene-06 id: "972dd8a PR3"
  branch scene/scene-07
  commit id: "4b65fc9 @joy1135 S7"
  commit id: "a279aa5 sync main"
  checkout main
  merge scene/scene-07 id: "413cde2 PR2"
  checkout scene-1
  commit id: "1ec947d sync main"
  checkout main
  merge scene-1 id: "8cd9e63 PR8"
```
