---
id: TASK-45
title: 'Kod po angielsku: nazwy i komentarze w kodzie'
status: Done
assignee: []
created_date: '2026-12-22 15:42'
updated_date: '2026-12-22 17:12'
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

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
22 XII 2026: przetłumaczono jedyny polski komentarz (4 linie, watch/source/ui/ReviewView.mc, _splitFields). Skan: 0 / 629 komentarzy PL, nazwy czysto. Słowniczek pusty (nic do mapowania), dopisano sekcję 'Code language' w CLAUDE.md. Bez wydania i bez podbicia wersji (decyzja usera 22 XII 2026); zmiana tylko w komentarzu, build nie był potrzebny. Repo publiczne: commit lokalnie, bez pushu.

Wydanie 1.3.3 zegarka wysłane do Connect IQ (/update, 22 XII 2026, na polecenie usera); czeka na zatwierdzenie Garmina. Companion Android bez zmian.
<!-- SECTION:NOTES:END -->
