---
id: TASK-45
title: 'Kod po angielsku: nazwy i komentarze w kodzie'
status: To Do
assignee: []
created_date: '2026-12-22 15:42'
labels:
  - kod-po-angielsku
dependencies: []
priority: high
ordinal: 54000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Przetłumaczyć kod na angielski wg zasady „Kod po angielsku” (globalny `~/.claude/CLAUDE.md`): nazwy zmiennych, funkcji, klas i plików kodu oraz komentarze i docstringi. Teksty UI, dokumentacja dla ludzi i commity zostają po polsku; nazwy własne i terminy dziedzinowe też.

Dotyczy: garmanki. Grupa w przeglądzie: publiczne.

Stan z przeglądu 22 XII 2026 (`~/konfig/dev/kod-po-angielsku.md`):
- komentarze po polsku: 4 / 629
- nazwy: czysto
- Drobne. Repo publiczne: push tylko za zgodą usera.

Nazw, od których zależy coś na zewnątrz (klucze zapisanych danych i ustawień, pola API i bazy, flagi CLI, pliki czytane przez inne programy), nie zmieniać bez migracji i zgody usera.

Zrobione, gdy: `python3 ~/konfig/dev/kod-po-angielsku-skan.py .` nie pokazuje polskich komentarzy ani polskich słów w nazwach (poza wyjątkami), testy przechodzą, a wiersz w przeglądzie jest poprawiony.

Zbiorczy tiket: dev TASK-34 (apki publiczne).
<!-- SECTION:DESCRIPTION:END -->
