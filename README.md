# TP-lab09

Лабораторная работа №9 по ТиМП.

## Описание

Проект изучает GitHub Release.

В проект добавлен workflow, который при создании git-тега собирает проект, создаёт архив-артефакт и публикует его в GitHub Release.

## Release

Для создания релиза используется тег:

```bash
git tag -a v0.1.0.0 -m "lab09 release"
git push origin main --tags
```

После этого GitHub Actions создаёт release и загружает архив из папки `artifacts`.
