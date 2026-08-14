# Task Prompt 03 — Active Editor & Unsaved Buffer

## Goal

Cline runtime이 RAD Studio의 현재 project/editor context와 **저장되지 않은 editor buffer**를 읽을 수 있게 한다.

## In scope

- active project
- active module/file
- open editor list
- modified state
- selection
- caret
- editor buffer read
- buffer revision identifier
- editor switch/change event

## Core invariant

열려 있는 파일은 disk가 아니라 editor buffer를 읽는다.

## Acceptance criteria

1. `Unit1.pas`를 수정하고 저장하지 않는다.
2. runtime에서 `editor.readBuffer(Unit1.pas)` 호출.
3. 결과가 disk 내용이 아니라 IDE의 최신 unsaved text다.
4. Korean/Unicode text가 깨지지 않는다.
5. 파일 전환 시 active file event가 runtime에 전달된다.
6. IDE 종료 중 callback exception이 없다.

## Out of scope

- edit/write
- diff
- compile
- Ghost Text

## Manual test

1. disk: `OldValue`
2. IDE unsaved buffer: `NewValue`
3. Agent context에는 반드시 `NewValue`가 보여야 한다.
