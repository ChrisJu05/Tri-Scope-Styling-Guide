# Tri-Scope C/C++ Style Guide

Version 1.0 · 16 December 2026

Tri-Scope is a C and C++ style built on one idea: every scope has three sections, INIT, WORK and CLEANUP. It draws on the Linux kernel style and the SDL3 style.

**How to read a rule.** Each rule is one line: ID, level, then the rule.

| Part | Meaning |
| --- | --- |
| `NAM-7` | Chapter code + number. Stable, never reused. |
| MUST | Required. Reviews reject code that breaks it. |
| SHOULD | Preferred. Break it only with a reason. |
| REC | Optional, recommended. |
| SC | Recommended for safety-critical code only (Appendix A). |
| C++ | The rule applies to C++ only. |

Chapter codes: TRI functions and scopes, FMT formatting, NAM naming, CMT comments, ERR error handling, MEM memory and ownership, FILE files and modules, TYP types and macros, CPP C++. In all examples `QTS_` stands for any module prefix.

## Contents

- [Quick reference](#quick-reference)
  - [Q1. Tri-Scope function template](#q1-tri-scope-function-template)
  - [Q2. Names at a glance](#q2-names-at-a-glance)
  - [Q3. Pointer prefixes](#q3-pointer-prefixes)
  - [Q4. Shape markers and stacking](#q4-shape-markers-and-stacking)
  - [Q5. Formatting numbers](#q5-formatting-numbers)
  - [Q6. What to return](#q6-what-to-return)
  - [Q7. Comment forms](#q7-comment-forms)
  - [Q8. Header and source skeletons](#q8-header-and-source-skeletons)
  - [Q9. Function head template](#q9-function-head-template)
  - [Q10. C++ in one table](#q10-c-in-one-table)
- [1. Tri-Scope functions and scopes (TRI)](#1-tri-scope-functions-and-scopes-tri)
  - [1.1 The three sections](#11-the-three-sections)
  - [1.2 Where it applies](#12-where-it-applies)
  - [1.3 Section markers](#13-section-markers)
  - [1.4 Reaching cleanup](#14-reaching-cleanup)
  - [1.5 Function size and design](#15-function-size-and-design)
  - [1.6 Prototypes](#16-prototypes)
- [2. Formatting (FMT)](#2-formatting-fmt)
  - [2.1 Indentation and nesting](#21-indentation-and-nesting)
  - [2.2 Line length](#22-line-length)
  - [2.3 Braces](#23-braces)
  - [2.4 Spaces](#24-spaces)
  - [2.5 Statements and declarations](#25-statements-and-declarations)
  - [2.6 Blank lines and whitespace](#26-blank-lines-and-whitespace)
  - [2.7 Preprocessor and tools](#27-preprocessor-and-tools)
- [3. Naming (NAM)](#3-naming-nam)
  - [3.1 Case by kind of name](#31-case-by-kind-of-name)
  - [3.2 Prefixes and namespaces](#32-prefixes-and-namespaces)
  - [3.3 Function names](#33-function-names)
  - [3.4 Words and units](#34-words-and-units)
  - [3.5 Pointer prefixes](#35-pointer-prefixes)
  - [3.6 Shape markers and stacking](#36-shape-markers-and-stacking)
  - [3.7 Macro and inline names](#37-macro-and-inline-names)
- [4. Comments (CMT)](#4-comments-cmt)
  - [4.1 Principles](#41-principles)
  - [4.2 File heads](#42-file-heads)
  - [4.3 Function heads](#43-function-heads)
  - [4.4 Inside functions](#44-inside-functions)
  - [4.5 Ownership comments](#45-ownership-comments)
  - [4.6 Struct members](#46-struct-members)
  - [4.7 TODO, FIXME and HACK](#47-todo-fixme-and-hack)
- [5. Error handling (ERR)](#5-error-handling-err)
  - [5.1 Return values](#51-return-values)
  - [5.2 Error messages](#52-error-messages)
  - [5.3 Argument validation](#53-argument-validation)
  - [5.4 Recovery](#54-recovery)
  - [5.5 Testing failure paths](#55-testing-failure-paths)
- [6. Memory and ownership (MEM)](#6-memory-and-ownership-mem)
  - [6.1 Create and destroy](#61-create-and-destroy)
  - [6.2 Allocation](#62-allocation)
  - [6.3 Sizes and bounds](#63-sizes-and-bounds)
  - [6.4 Arrays and strings](#64-arrays-and-strings)
  - [6.5 NULL parameters](#65-null-parameters)
  - [6.6 const](#66-const)
- [7. Files and modules (FILE)](#7-files-and-modules-file)
  - [7.1 Project folders](#71-project-folders)
  - [7.2 Modules](#72-modules)
  - [7.3 Header files](#73-header-files)
  - [7.4 Source files](#74-source-files)
  - [7.5 Extensions and platform code](#75-extensions-and-platform-code)
  - [7.6 Tests](#76-tests)
- [8. Types, macros and preprocessor (TYP)](#8-types-macros-and-preprocessor-typ)
  - [8.1 Types and typedefs](#81-types-and-typedefs)
  - [8.2 bool, enums and flags](#82-bool-enums-and-flags)
  - [8.3 Macros](#83-macros)
- [9. C++ additions (CPP)](#9-c-additions-cpp)
  - [9.1 Scope of C++ rules](#91-scope-of-c-rules)
  - [9.2 Classes](#92-classes)
  - [9.3 Resources and ownership](#93-resources-and-ownership)
  - [9.4 Errors](#94-errors)
- [Appendix A. Safety-critical rules (SC)](#appendix-a-safety-critical-rules-sc)
  - [A.1 Asserts](#a1-asserts)
  - [A.2 Checked results](#a2-checked-results)
  - [A.3 Persistent data](#a3-persistent-data)
- [Appendix B. Safe-coding tips](#appendix-b-safe-coding-tips)
- [Appendix C. Tool setup](#appendix-c-tool-setup)
  - [C.1 Compiler flags](#c1-compiler-flags)
  - [C.2 .clang-format](#c2-clang-format)
  - [C.3 .editorconfig](#c3-editorconfig)
  - [C.4 Doxygen](#c4-doxygen)
- [Appendix D. Rule origin map](#appendix-d-rule-origin-map)
- [Open points](#open-points)

## Quick reference

The ten blocks below answer most daily questions. Every row ends with the rule that explains it.

### Q1. Tri-Scope function template

```c
QTS_Timer* QTS_TimerCreate(const char* ptrc_name, uint64_t interval_ns)
{
        // ---- INIT ----
        QTS_Timer* ptro_timer = NULL;                   // TRI-2
        char* ptro_name = NULL;
        QTS_Timer* ptr_result = NULL;

        // Validate input
        if (ptrc_name == NULL) {                        // TRI-3, ERR-14
                SDL_SetError("ptrc_name is NULL");
                return NULL;
        }

        ptro_timer = QTS_calloc(1, sizeof(*ptro_timer)); // MEM-13
        ptro_name = QTS_strdup(ptrc_name);
        if (ptro_timer == NULL || ptro_name == NULL) {
                SDL_SetError("out of memory");         // ERR-8
                goto cleanup;                           // TRI-10
        }

        // ---- WORK ----
        // Fill in the timer.
        ptro_timer->interval_ns = interval_ns;
        // ptro_name PASS TO ptro_timer
        ptro_timer->ptro_name = ptro_name;              // CMT-20
        ptro_name = NULL;                               // MEM-5

        // ptro_timer PASS TO caller
        ptr_result = ptro_timer;
        ptro_timer = NULL;

        // ---- CLEANUP ----
cleanup:
        // ptro_name PASS TO ptro_timer
        QTS_free(ptro_name);                            // TRI-12, TRI-14
        // ptro_timer PASS TO caller
        QTS_free(ptro_timer);
        return ptr_result;
}
```

### Q2. Names at a glance

| Kind | Style | Example | Rule |
| --- | --- | --- | --- |
| Core function (fixed verb list) | Prefix + PascalCase | `QTS_TimerCreate()` | NAM-9 |
| Other public function | Prefix + snake\_case | `QTS_timer_set_interval()` | NAM-10 |
| Static helper | snake\_case, no prefix | `layout_children()` | NAM-2 |
| Type | Prefix + PascalCase | `QTS_Timer`, `struct QTS_Rect` | NAM-1, TYP-1 |
| Constant, macro | Prefix + UPPER\_SNAKE | `QTS_TIMER_MAX_SLOTS` | NAM-1, NAM-25 |
| Enum value | Repeats the type name | `QTS_TIMER_STATE_RUNNING` | NAM-3 |
| Function-like macro, lower case | `mc_` prefix | `QTS_mc_clamp()`, `mc_clamp()` | NAM-25 |
| Inline function | `inl_` after the prefix | `QTS_inl_rect_area()`, `inl_rect_area()` | NAM-26 |
| Local, struct member | snake\_case | `text_size`, `interval_ns` | NAM-1, NAM-17 |
| C++ namespace | Reflects the prefix | `QTS::`, `Gfx::` | NAM-6 |
| Header guard | FILE NAME + `_HEADER_GUARD` | `QTS_TIMER_HEADER_GUARD` | FILE-10 |

Word order is prefix, object, verb, detail (NAM-8). Predicates use `is`/`has`/`can` (NAM-12), counts end in `_count` (NAM-13), several objects in `_lst` or `_arr` (NAM-14).

### Q3. Pointer prefixes

| Prefix | Meaning | Who frees | Rule |
| --- | --- | --- | --- |
| `ptr_` | Default; ownership not stated by the name | Depends | NAM-19 |
| `ptro_` | Owns the target | This pointer | NAM-18 |
| `ptrb_` | Borrowed, may read and change | Someone else | NAM-18 |
| `ptrc_` | Borrowed, read-only by intent | Someone else | NAM-18 |
| `ptrrc_` | Reference-counted object | Last holder, at count 0 | MEM-7 |
| `ptrx_` | Part of a structure with no single owner (exception) | The structure's teardown | NAM-20, MEM-6 |
| `fnptr_` | Function pointer | Nothing to free | NAM-18 |

A parameter's prefix is its contract: a `ptro_` parameter takes ownership (NAM-21).

### Q4. Shape markers and stacking

| Marker | Meaning | Example |
| --- | --- | --- |
| `lst`, `slst`, `dlst` | List, singly, doubly linked | `widgets_lst` |
| `arr` | Array | `widgets_arr` |
| `str` | String | `title_str` |
| `stc` | Struct or interconnected structure | `layout_stc` |
| `uin_` | Union value (prefix) | `uin_event` |

Pointer prefixes come first, outermost first; a marker trails what it describes (NAM-23). `ptro_ptrb_arr_my_windows` = owning pointer to an array of borrowed window pointers. Link fields are `next` and `prev` (NAM-24).

### Q5. Formatting numbers

| Item | Value | Rule |
| --- | --- | --- |
| Indent | 8 columns, tabs or spaces | FMT-1 |
| Nesting | Max 4 levels from the function body | FMT-2 |
| Line length | 80 columns preferred | FMT-5 |
| Function brace | On its own line | FMT-9 |
| Pointer star | On the type: `char* ptr_name` | FMT-17 |
| Between functions | 3 blank lines | FMT-21 |
| Preprocessor | Always column 0 | FMT-23 |

### Q6. What to return

| Function kind | Returns | Rule |
| --- | --- | --- |
| Action | `bool`, true on success | ERR-1 |
| Action whose callers branch on the reason | `...Result` enum, 0 = success | ERR-2 |
| Predicate | `bool`, named as a question | ERR-3 |
| Returns a pointer | `NULL` on failure, nothing else | ERR-4 |
| Failable computation | `bool` + value through an out-pointer | ERR-5 |
| ID or handle | 0 is reserved as invalid | ERR-6 |
| Cannot fail on valid input | `void` | ERR-7 |

Every failure reports its reason (ERR-8). C++: no exceptions (CPP-12).

### Q7. Comment forms

| Form | Used for | Rule |
| --- | --- | --- |
| `/** */` | File and function heads only | CMT-3 |
| `/* */` | Multi-line prose, asterisk column | CMT-3 |
| `//` | One-liners and per-statement stacks | CMT-3, CMT-18 |
| `// ---- INIT ----` | Section markers: INIT, WORK, CLEANUP | TRI-7 |
| `// Step.` | Above each logical block | CMT-16 |
| `// ptro_x PASS TO y VIA z` | Ownership hand-off and cleanup | CMT-20 to CMT-22 |
| `// ...` past column 80 | Struct member comments | CMT-23 |
| `// TODO:` `// FIXME:` `// HACK:` | Unfinished or fragile code | CMT-25 |

### Q8. Header and source skeletons

```c
// SPDX-License-Identifier: MIT                         // CMT-6
/**
 * \file
 * One-line summary.
 *
 * Overview: purpose, main types, how a caller uses it.  // CMT-8
 */
#ifndef QTS_TIMER_HEADER_GUARD                          // FILE-9, FILE-10
#define QTS_TIMER_HEADER_GUARD

#include <stdbool.h>
#include <stdint.h>

#include "qts_clock.h"                                  // FILE-12

#ifdef __cplusplus
extern "C" {
#endif

// macros and constants, then types

// ---- qts_timer.c ----                                // FILE-14
// prototypes, with heads

// inline functions

#ifdef __cplusplus
}
#endif

#endif // QTS_TIMER_HEADER_GUARD
```

```c
// SPDX-License-Identifier: MIT
/**
 * \file
 * One-line summary.
 */
#include "qts_timer.h"                                  // FILE-16
#include "qts_internal.h"

#include <stdlib.h>
#include <string.h>

// private macros and constants, private types,
// static globals, then functions bottom-up            // FILE-17, FILE-18
```

### Q9. Function head template

```c
/**
 * One-line summary.
 *
 * Usage: how and when to call it, what the caller must do
 * before or after.
 *
 * \param ptrc_name what it is. May be NULL.
 * \returns what comes back, including the failure value.
 * \owner who owns the result; free it with QTS_TimerDestroy().
 * \sa QTS_TimerDestroy
 */
```

Parts and order: CMT-10. Only these four tags: CMT-14.

### Q10. C++ in one table

| Topic | C++ rule | Rule |
| --- | --- | --- |
| Module prefix | Namespace reflecting the prefix: `QTS::` | NAM-6 |
| Cleanup | RAII instead of the CLEANUP section | CPP-5 |
| Errors | No exceptions; `bool`, `std::optional`, `std::expected` | CPP-12, CPP-13 |
| Fallible setup | Private constructor + static `create()` | CPP-14 |
| Owner | `std::unique_ptr` = `ptro_` | CPP-7 |
| Shared owner | `std::shared_ptr` = `ptrrc_` | CPP-7 |
| Borrow | Reference if required, raw pointer if optional | CPP-8 |
| Pointer + count | `std::span`, `std::string_view` | CPP-11 |

## 1. Tri-Scope functions and scopes (TRI)

### 1.1 The three sections

Every function body runs INIT, WORK, CLEANUP, so a reader always knows where resources appear and where they go.

- **TRI-1 MUST** A function body has three sections in this order: INIT, WORK, CLEANUP. An input check may stand before INIT (TRI-3).
- **TRI-2 MUST** INIT declares every variable of the scope at its top with a safe value. Pointers are `NULL` or valid, never uninitialised.
- **TRI-3 MUST** INIT runs in this order: declare, validate input, acquire. Validation goes under a one-line `// Validate input` title and may return directly, because nothing is owned yet. It may also stand before INIT, so an invalid call wastes no time on setup.
- **TRI-4 MUST** WORK does the job. It writes outputs last, just before CLEANUP (ERR-15).
- **TRI-5 MUST** CLEANUP mirrors INIT: every resource variable from INIT has a release call or a `PASS TO` comment there (CMT-22).

```c
bool QTS_text_load(const char* ptrc_path, char** ptrb_out_text)
{
        // ---- INIT ----
        FILE* ptro_file = NULL;
        char* ptro_text = NULL;
        bool ok = false;

        // Validate input
        if (ptrc_path == NULL || ptrb_out_text == NULL)
                return SDL_SetError("invalid argument");

        ptro_file = fopen(ptrc_path, "rb");
        if (ptro_file == NULL) {
                SDL_SetError("cannot open %s", ptrc_path);
                goto cleanup;
        }

        // ---- WORK ----
        // Read the whole file into one NUL-terminated buffer.
        if (!read_all(ptro_file, &ptro_text))
                goto cleanup;

        // ptro_text PASS TO caller
        *ptrb_out_text = ptro_text;
        ptro_text = NULL;
        ok = true;

        // ---- CLEANUP ----
cleanup:
        // ptro_text PASS TO caller VIA ptrb_out_text
        QTS_free(ptro_text);
        if (ptro_file != NULL)
                fclose(ptro_file);
        return ok;
}
```

See also: ERR-13 (validation), MEM-5 (NULL after hand-off), CPP-5 (C++).

### 1.2 Where it applies

The layout is required for function bodies and optional for inner scopes.

- **TRI-6 MUST** Every function body uses the three sections. An inner scope, such as a loop body, uses them only when it acquires resources itself.

```c
        for (size_t i = 0; i < path_count; i++) {
                // ---- INIT ----
                QTS_Image* ptro_image = NULL;

                ptro_image = QTS_ImageOpen(ptrc_paths_arr[i]);
                if (ptro_image == NULL)
                        continue;

                // ---- WORK ----
                draw_thumbnail(ptrb_view, ptro_image, i);

                // ---- CLEANUP ----
                QTS_ImageClose(ptro_image);
                ptro_image = NULL;
        }
```

### 1.3 Section markers

Fixed marker comments make the sections visible and searchable.

- **TRI-7 MUST** Mark the sections with exactly `// ---- INIT ----`, `// ---- WORK ----` and `// ---- CLEANUP ----`.
- **TRI-8 MUST** Put one blank line before the WORK and CLEANUP markers. INIT follows the opening brace, or the validation block when that comes first. The CLEANUP marker sits directly above `cleanup:`.

See also: CMT-16 (step comments inside a section).

### 1.4 Reaching cleanup

All failure paths jump to one label, and CLEANUP releases everything without checks.

- **TRI-9 MUST** A function that releases anything has exactly one label, `cleanup:`, at the start of CLEANUP. No other labels.
- **TRI-10 MUST** `goto` only jumps forward to `cleanup:`.
- **TRI-11 MUST** Once INIT has acquired anything, every exit goes through `cleanup:`.
- **TRI-12 MUST** Every release function accepts the "not held" value (`NULL`), so CLEANUP releases unconditionally. A third-party release function that doesn't, such as fclose(), gets an if check.
- **TRI-13 MUST** A resource with no `NULL` form, such as a held lock, gets a state flag in INIT that CLEANUP checks.
- **TRI-14 SHOULD** CLEANUP releases in reverse order of acquisition.
- **TRI-15 MUST** A function that releases nothing has no `cleanup:` label; its CLEANUP section holds only the `return`.

```c
bool QTS_queue_push(QTS_Queue* ptrb_queue, int value)
{
        // ---- INIT ----
        bool locked = false;
        bool ok = false;

        // Validate input
        if (ptrb_queue == NULL)
                return SDL_SetError("ptrb_queue is NULL");

        QTS_mutex_lock(ptrb_queue->ptro_mutex);
        locked = true;

        // ---- WORK ----
        if (ptrb_queue->count == ptrb_queue->capacity) {
                SDL_SetError("queue full");
                goto cleanup;
        }
        ptrb_queue->ptro_values_arr[ptrb_queue->count] = value;
        ptrb_queue->count++;
        ok = true;

        // ---- CLEANUP ----
cleanup:
        if (locked)
                QTS_mutex_unlock(ptrb_queue->ptro_mutex);
        return ok;
}
```

### 1.5 Function size and design

Small functions with one job keep the three sections short.

- **TRI-16 SHOULD** A function does one job and fits on one or two screens.
- **TRI-17 SHOULD** Split complex logic into `static` helpers, defined before use (FILE-18).
- **TRI-18 SHOULD** Reuse existing helpers instead of writing new ones.
- **TRI-19 SHOULD** Avoid global variables; pass state through parameters or a context struct.

### 1.6 Prototypes

Prototypes are complete and read the same everywhere.

- **TRI-20 MUST** Prototypes name every parameter.
- **TRI-21 SHOULD** Write prototype parts in this order: storage class, attributes, return type, name, parameters.

```c
static QTS_NODISCARD bool parse_header(const uint8_t* ptrc_data,
                                       size_t data_size,
                                       struct QTS_Header* ptrb_out_header);
```

## 2. Formatting (FMT)

### 2.1 Indentation and nesting

Wide indents make deep nesting hurt, which keeps functions flat.

- **FMT-1 MUST** Indent 8 columns per level. Tabs, spaces, or a mix of both are allowed.
- **FMT-2 MUST** Nest at most 4 levels, counted from the function body.
- **FMT-3 MUST** Don't indent the contents of `namespace` and `extern "C"` blocks.
- **FMT-4 MUST** Align `case` labels with their `switch`.

```c
        switch (event_type) {
        case QTS_EVENT_TYPE_KEY:
                handle_key(ptrc_event);
                break;
        default:
                break;
        }
```

### 2.2 Line length

Short lines stay readable side by side and in diffs.

- **FMT-5 SHOULD** Keep lines within 80 columns.
- **FMT-6 MUST** Break long statements at sensible points; continuation lines sit clearly to the right of the first line.
- **FMT-7 MUST** Never split user-visible strings, so they can be found with grep.

### 2.3 Braces

Brace placement follows the kernel, with the function brace on its own line.

- **FMT-8 MUST** For `if`, `switch`, loops, `struct`, `enum` and `union`, the opening brace ends the line.
- **FMT-9 MUST** A function's opening brace goes on its own line.
- **FMT-10 MUST** A closing brace stands on its own line, except when followed by `else` or the `while` of a do loop.
- **FMT-11 MUST** No braces around a single simple statement.
- **FMT-12 MUST** If one branch of an `if`/`else` needs braces, brace all branches.
- **FMT-13 MUST** A loop body of more than one simple statement gets braces.

```c
        if (ptrb_timer->running) {
                stop_timer(ptrb_timer);
                ptrb_timer->running = false;
        } else {
                return;
        }
```

### 2.4 Spaces

Spacing follows the kernel; only the pointer star differs.

- **FMT-14 MUST** Put a space after `if`, `switch`, `case`, `for`, `do`, `while`. No space after `sizeof`, `alignof`, `typeof` or a function name.
- **FMT-15 MUST** No spaces just inside parentheses: `f(a, b)`, not `f( a, b )`.
- **FMT-16 MUST** One space around binary and ternary operators. No space after unary operators, before postfix `++`/`--`, or around `.` and `->`.
- **FMT-17 MUST** The `*` attaches to the type: `char* ptr_name`. The pointer prefix already marks the variable.

```c
size_t size = sizeof(*ptro_node) + extra_size;
const char* ptrc_name = (ptrc_label != NULL) ? ptrc_label : "none";
```

### 2.5 Statements and declarations

One thing per line, so every line can be read and debugged on its own.

- **FMT-18 MUST** One statement per line.
- **FMT-19 MUST** One assignment per statement. No comma-operator tricks or other clever expressions.
- **FMT-20 MUST** One variable per declaration. This also avoids the `char* a, b` trap.

### 2.6 Blank lines and whitespace

Three blank lines make function boundaries easy to see.

- **FMT-21 MUST** Put 3 blank lines between functions.
- **FMT-22 MUST** No trailing whitespace. Every file ends with a newline.

### 2.7 Preprocessor and tools

Directives stand out at the left edge, and tools apply this chapter automatically.

- **FMT-23 MUST** Preprocessor directives always start at column 0, even inside nested `#if` blocks.
- **FMT-24 MUST** Projects check in a `.clang-format` and an `.editorconfig` (Appendix C). FMT-21 and CMT-23 are checked by review.

```c
#if defined(_WIN32)
#include <windows.h>
#else
#include <unistd.h>
#endif // _WIN32
```

## 3. Naming (NAM)

### 3.1 Case by kind of name

Each kind of name has its own look, so you can tell what a name is from how it is written.

- **NAM-1 MUST** Use the case style of the table in Q2: types `QTS_PascalCase`, constants and macros `QTS_UPPER_SNAKE`, locals and members `snake_case`.
- **NAM-2 MUST** Only public symbols carry the module prefix. A `static` helper drops it and uses `snake_case`.
- **NAM-3 MUST** Enum values repeat their type name: `QTS_TIMER_STATE_RUNNING` in `enum QTS_TimerState`.

```c
enum QTS_TimerState {
        QTS_TIMER_STATE_STOPPED,
        QTS_TIMER_STATE_RUNNING,
};
```

### 3.2 Prefixes and namespaces

The prefix names the module and groups its symbols in autocomplete.

- **NAM-4 MUST** One module has one prefix: a short upper-case word plus underscore, such as `QTS_`.
- **NAM-5 SHOULD** A group of backend functions gets a second prefix: `QTS_GL_ContextCreate()`.
- **NAM-6 MUST C++** A namespace reflects the module prefix and may replace it: `QTS_` becomes `QTS::`, `Gfx_` becomes `Gfx::`. All caps is not required.
- **NAM-7 SHOULD C++** Open the module's namespace in each file that defines its symbols. `using namespace` is allowed, also in headers.

### 3.3 Function names

Object-first names put everything you can do to one object next to each other.

- **NAM-8 MUST** Word order is prefix, object, verb, detail: `QTS_TimerCreate()`, `QTS_timer_set_interval()`.
- **NAM-9 MUST** Core functions use PascalCase after the prefix. Core verbs: Create, Destroy, Init, Quit, Open, Close, Draw, Update, HandleEvent.
- **NAM-10 SHOULD** Other public functions use `snake_case` after the prefix. Use PascalCase when a reader must look at the function first to understand the calling code.
- **NAM-11 MUST** Verbs come in fixed pairs: create/destroy, open/close, init/quit, acquire/release, lock/unlock, get/set.
- **NAM-12 MUST** Predicates read as questions with `is`, `has` or `can`: `QTS_widget_is_visible()`.
- **NAM-13 MUST** A function that returns a count ends in `_count`: `QTS_window_get_widget_count()`.
- **NAM-14 MUST** A function that returns several objects ends in `_lst` or `_arr`: `QTS_window_get_widget_arr()`.

### 3.4 Words and units

Global names explain themselves; local names stay short.

- **NAM-15 MUST** Global names use full words. Allowed short forms: `len`, `buf`, `idx`, `tmp`, `init`, `min`, `max`.
- **NAM-16 SHOULD** Local names are short: `i` for a loop counter, `tmp` for a temporary.
- **NAM-17 MUST** A value with a unit carries the unit as a suffix: `interval_ns`, `buffer_size` (bytes), `sample_count` (elements). Time is a 64-bit count of nanoseconds.

### 3.5 Pointer prefixes

The prefix tells the reader who frees the target (table in Q3). The compiler doesn't check it.

- **NAM-18 MUST** Every pointer variable, parameter and struct member starts with a pointer prefix: `ptr_`, `ptro_`, `ptrb_`, `ptrc_`, `ptrrc_`, `ptrx_` or `fnptr_`.
- **NAM-19 SHOULD** `ptr_` is the default. Use `ptro_`, `ptrb_`, `ptrc_` or `ptrrc_` wherever ownership matters to the reader: parameters, members, anything that gets freed.
- **NAM-20 MUST** `ptrx_` is the exception, only for structures with no single clear owner, such as nodes that all point to each other.
- **NAM-21 MUST** A parameter's prefix states the contract. A `ptro_` parameter takes ownership; `ptrb_` and `ptrc_` only borrow.

```c
// The list borrows its root and takes ownership of the node.
bool QTS_list_add_node(struct QTS_Node* ptrb_root, struct QTS_Node* ptro_node);
```

### 3.6 Shape markers and stacking

Optional markers show the shape of the data (table in Q4). They are a visual aid, not strictly enforced.

- **NAM-22 REC** Add a shape marker where it helps: `lst`, `slst`, `dlst`, `arr`, `str`, `stc`, and `uin_` for union values.
- **NAM-23 SHOULD** Pointer prefixes come first, outermost first, in the order you follow the pointers. A marker trails what it describes.
- **NAM-24 MUST** Link fields in linked structures are named `next` and `prev`, with their pointer prefix: `ptr_next`, `ptr_prev`.

| Name | Reads as |
| --- | --- |
| `ptro_ptrb_arr_my_windows` | Owning pointer to an array of borrowed pointers to windows |
| `ptro_ptrb_my_windows_arr` | Owning pointer to a borrowed pointer to an array of windows |
| `ptrb_ptro_nodes_lst` | Borrowed pointer to the owning pointer of a node list |

### 3.7 Macro and inline names

Upper case warns that a macro is not a function; `mc_` and `inl_` mark the lower-case exceptions.

- **NAM-25 MUST** All macros are `QTS_UPPER_SNAKE`. A function-like macro may instead be lower `snake_case` with an `mc_` prefix: `QTS_mc_clamp()` public, `mc_clamp()` file-local.
- **NAM-26 MUST** Inline functions carry `inl_` after the module prefix: `QTS_inl_rect_area()` public, `inl_rect_area()` file-local.

See also: TYP-11 (when to use inline), CPP-2 (C++ classes).

## 4. Comments (CMT)

### 4.1 Principles

Comments explain how to use the code and why it does what it does. The code shows how.

- **CMT-1 MUST** Comments say what and why, never how. If a comment must explain how, make the code clearer.
- **CMT-2 MUST** A function head explains how to use the function; short step comments inside say what each block does.
- **CMT-3 MUST** Each form has one job: `/** */` for file and function heads only; `/* */` for multi-line prose; `//` for one-liners and per-statement stacks.
- **CMT-4 MUST** No commented-out code. Delete it, or wrap it in `#if 0` with a comment saying why it stays.
- **CMT-5 MUST** No editor modelines, author, date or changelog lines. Git records those.

```c
        /*
         * Old files store the size big-endian. Swap it here so the
         * rest of the loader only sees host order.
         */
```

### 4.2 File heads

Every file opens with its license and a short summary.

- **CMT-6 MUST** The first line of every file is an SPDX license identifier.
- **CMT-7 MUST** Next comes a `/** \file */` comment starting with a one-line summary. In a source file the summary is enough.
- **CMT-8 MUST** In a header, a paragraph after the summary gives the module overview: purpose, main types, how a caller uses it.

```c
// SPDX-License-Identifier: MIT
/**
 * \file
 * Timers that fire callbacks on the main loop.
 *
 * Create a timer with QTS_TimerCreate(), start it with
 * QTS_timer_start() and destroy it with QTS_TimerDestroy().
 * Callbacks run on the thread that calls QTS_timer_poll().
 */
```

### 4.3 Function heads

Public functions are documented once, on their declaration, in Doxygen form.

- **CMT-9 MUST** Every public function has a head on its declaration in the public header. The definition doesn't repeat it.
- **CMT-10 MUST** Head parts in order: one-line summary, usage paragraph, `\param`, `\returns`, `\owner`, `\sa`.
- **CMT-11 MUST** `\param` is one phrase without the type. Optional pointers end with "May be NULL."; required ones say nothing.
- **CMT-12 MUST** `\returns` is present for every non-void function and names the failure value.
- **CMT-13 MUST** `\owner` is present whenever ownership moves into or out of the function: who owns afterwards, and which function frees.
- **CMT-14 MUST** Use only `\param`, `\returns`, `\owner` and `\sa`, with backslash syntax (not `@param`).
- **CMT-15 SHOULD** A `static` function gets a one-line `/** */` summary when its name doesn't say everything. A full head is optional.

```c
/**
 * Load a texture from an image file.
 *
 * The whole file is decoded before this returns, so the file can
 * be changed or deleted afterwards.
 *
 * \param ptrc_path file to load.
 * \param ptrb_out_width filled with the width in pixels. May be NULL.
 * \returns the new texture, or NULL on failure.
 * \owner the caller owns the texture; free it with QTS_TextureDestroy().
 * \sa QTS_TextureDestroy
 */
QTS_Texture* QTS_TextureLoad(const char* ptrc_path, int* ptrb_out_width);
```

### 4.4 Inside functions

Step comments label blocks; they never narrate line by line.

- **CMT-16 MUST** Put a one-line `//` step comment above each logical block: what it does and, where not obvious, why.
- **CMT-17 MUST** Don't comment single lines that read clearly on their own.
- **CMT-18 MUST** When several comment lines each belong to one statement, use `//` on each line, one per statement.
- **CMT-19 MUST** End-of-line comments only on variable declarations, struct members and enum values.

```c
        // Read the header first; the body size depends on it.
        if (!read_header(ptrb_file, &header))
                goto cleanup;
```

See also: TRI-7 (section markers).

### 4.5 Ownership comments

A `PASS TO` comment shows where an object went, so an allocation with no free is never a mystery.

- **CMT-20 MUST** Put `// <pointer> PASS TO <receiver>` directly above every statement that hands off ownership. One line per pointer.
- **CMT-21 MUST** The keywords `PASS TO` and `VIA` are upper case. `VIA <component>` names who did the move and is optional.
- **CMT-22 MUST** CLEANUP has a `PASS TO` line for every object whose ownership changed, naming its final owner. Where the hand-off only happens on success, the line sits above the release call, which stays and does nothing once the pointer is `NULL`.

```c
        // ---- WORK ----
        // ptro_window PASS TO QTS_app_attach
        // ptro_renderer PASS TO QTS_app_attach
        QTS_app_attach(ptrb_app, ptro_window, ptro_renderer);
        ptro_window = NULL;
        ptro_renderer = NULL;

        // ---- CLEANUP ----
        // ptro_window PASS TO ptrb_app VIA QTS_app_attach
        // ptro_renderer PASS TO ptrb_app VIA QTS_app_attach
        return true;
```

See also: MEM-5 (set to NULL after hand-off).

### 4.6 Struct members

Member comments sit in one column past the line limit, out of the code's way.

- **CMT-23 MUST** Member comments use `//` and start past column 80. Longer ones continue on the next lines in the same column. They are exempt from the line limit and the formatter.
- **CMT-24 REC** Use `//!<` instead only when the member should appear in Doxygen output.

```c
struct QTS_Timer {
        uint64_t interval_ns;                   // Time between firings.
        uint64_t next_fire_ns;                  // Absolute time of the next firing,
                                                // in the QTS_clock_now() time base.
        QTS_TimerFn fnptr_callback;             // Called on every firing.
        void* ptrb_userdata;                    // Passed to fnptr_callback unchanged.
};
```

The comment column is shortened here to fit the page.

### 4.7 TODO, FIXME and HACK

Three fixed markers make open work findable with one grep.

- **CMT-25 MUST** Use only `TODO:` (something is missing), `FIXME:` (known bug, say when it fails) and `HACK:` (works but fragile, say why), in a `//` comment. An issue number is optional: `// FIXME(#42): crashes when the list is empty.`

## 5. Error handling (ERR)

### 5.1 Return values

The return type alone tells the caller how failure looks.

- **ERR-1 MUST** A function that performs an action returns `bool`, true on success.
- **ERR-2 MUST** A result enum replaces `bool` only where callers must react differently to different failures. Its zero value is success and its name ends in `Result`.
- **ERR-3 MUST** Predicates return `bool` and are named as questions (NAM-12).
- **ERR-4 MUST** A function that returns a pointer returns `NULL` on failure, and only then. No error codes hidden in pointers.
- **ERR-5 MUST** A computation that can fail returns `bool` (or a result enum) and passes its value out through a pointer. No `-1` sentinels.
- **ERR-6 MUST** ID and handle types reserve 0 as the invalid value.
- **ERR-7 MUST** A function that cannot fail on valid input returns `void`. Passing `NULL` as the object does nothing.

```c
enum QTS_ConnectResult {
        QTS_CONNECT_RESULT_OK = 0,
        QTS_CONNECT_RESULT_BUSY,                // Retry later.
        QTS_CONNECT_RESULT_NOT_FOUND,           // Fall back to another host.
};

bool QTS_file_get_size(QTS_File* ptrb_file, uint64_t* ptrb_out_size);
```

### 5.2 Error messages

The reason for a failure travels as a message beside the return value, SDL style.

- **ERR-8 MUST** Every failure reports a human-readable reason through the error system of the platform the code builds on: `SDL_SetError()` in SDL code, usually `errno` in other C code.
- **ERR-9 MUST** Decide failure from the return value only, never from the error string.
- **ERR-10 MUST** Copy the message if you need it later; the next failure overwrites it.
- **ERR-11 MUST** In SDL code the setter is printf-style and returns `false`, so one line fails and reports.
- **ERR-12 MUST** If a callee already set the message, just return `false`; don't overwrite it.

```c
        if (ptro_file == NULL)
                return SDL_SetError("cannot open %s", ptrc_path);

        // parse_header() already set the message.
        if (!parse_header(ptro_data, data_size, &header))
                goto cleanup;
```

### 5.3 Argument validation

Public functions defend themselves, in release builds too.

- **ERR-13 MUST** Public entry points validate their arguments first, before acquiring anything (TRI-3).
- **ERR-14 MUST** A `NULL` required pointer makes a public function set the message and return its failure value.

See also: SC-5 (entry asserts for safety-critical code).

### 5.4 Recovery

A failure never leaves a mess, and the code with context decides what happens next.

- **ERR-15 MUST** On failure, outputs and shared state stay exactly as before the call. Work on locals and write outputs as the last step of WORK.
- **ERR-16 MUST** Low-level functions report failure and don't pick fallbacks. The caller that knows the goal decides to retry, fall back, skip or degrade.
- **ERR-17 MUST** Every subsystem can tear itself down and return to a known-good state, so a failure never spreads past it.

```c
        // ---- WORK ----
        // Build the new settings in a local copy.
        if (!parse_settings(ptrc_text, &settings))
                goto cleanup;

        // Publish only once everything succeeded.
        *ptrb_out_settings = settings;
        ok = true;
```

### 5.5 Testing failure paths

Recovery code that never runs in tests is probably broken.

- **ERR-18 REC** Test every failure path by injection: the allocator's test mode fails the Nth allocation, and the tester loops N = 1, 2, 3 until the call succeeds. See Appendix B.

## 6. Memory and ownership (MEM)

### 6.1 Create and destroy

Every object has one way in and one way out, and every pointer is `NULL` once it no longer owns.

- **MEM-1 MUST** Every create function has exactly one matching destroy function. They use a fixed verb pair (Create/Destroy, Open/Close, Acquire/Release) and are declared next to each other.
- **MEM-2 MUST** An object from a create function is freed only through its destroy function, never with a plain `free()`.
- **MEM-3 MUST** A destroy function takes the pointer itself, not its address. Passing `NULL` does nothing.
- **MEM-4 MUST** Set the pointer to `NULL` on the line right after it is freed or destroyed.
- **MEM-5 MUST** When ownership moves out, set the giving pointer to `NULL` right after the hand-off.
- **MEM-6 MUST** Every `ptrx_` structure has one documented teardown function that frees the whole structure. A single `ptrx_` pointer never frees a node.
- **MEM-7 MUST** A reference-counted struct keeps its count in a `size_t ref_count`. Shared between threads, it is atomic: `_Atomic size_t` in C, `std::atomic<size_t>` in C++.

```c
        QTS_WindowDestroy(ptro_window);
        ptro_window = NULL;
```

See also: CMT-20 to CMT-22 (PASS TO comments).

### 6.2 Allocation

Allocation is visible, swappable, and documented where it crosses a function boundary.

- **MEM-8 SHOULD** Prefer caller-owned memory: the caller passes a buffer or struct and the function fills it in.
- **MEM-9 MUST** A function that allocates what it returns names the freeing function in its `\owner` tag.
- **MEM-10 MUST** All allocation goes through one project allocator pair (`QTS_malloc()`, `QTS_free()`). Special allocators name their own free function.
- **MEM-11 MUST** A function that returns borrowed memory states in its head how long it stays valid.
- **MEM-12 MUST** Never store a borrowed pointer past the call, unless the function head allows it.

```c
/**
 * Get the window's title.
 *
 * \param ptrc_window the window to query.
 * \returns the title, or NULL on failure.
 * \owner the window keeps ownership; the string stays valid until the
 *        title changes or the window is destroyed.
 */
const char* QTS_window_get_title(const QTS_Window* ptrc_window);
```

### 6.3 Sizes and bounds

Sizes come from the pointer, and array sizes are checked for overflow.

- **MEM-13 MUST** Size an allocation from the pointer, not the type: `sizeof(*ptro_node)`.
- **MEM-14 MUST** Allocate arrays through an overflow-checked helper (`calloc()` or `QTS_alloc_array(count, size)`), never a raw `count * size`.
- **MEM-15 MUST** In C, don't cast the result of `malloc()`.

```c
        ptro_node = QTS_malloc(sizeof(*ptro_node));
        ptro_samples_arr = QTS_alloc_array(sample_count,
                                           sizeof(*ptro_samples_arr));
```

### 6.4 Arrays and strings

Every buffer travels with its size.

- **MEM-16 MUST** Every array parameter is directly followed by a `size_t` count, named for elements (`_count`) or bytes (`_size`). A read-only NUL-terminated string needs no count; a buffer the function writes does.
- **MEM-17 MUST** A function that returns an array reports its length through a required `size_t*` out-parameter.
- **MEM-18 MUST** Strings (`char` arrays) are NUL-terminated unless the function head says otherwise.

```c
void QTS_audio_mix(float* ptrb_samples, size_t sample_count);
bool QTS_name_read(char* ptrb_buffer, size_t buffer_size);
QTS_Widget** QTS_window_get_widget_arr(QTS_Window* ptrb_window,
                                       size_t* ptrb_out_count);
```

### 6.5 NULL parameters

Required is the default, so optional pointers are the ones that get marked.

- **MEM-19 MUST** Pointer parameters are required by default. An optional one says "May be NULL." in its `\param` (CMT-11).

See also: ERR-14 (what to do with a NULL required pointer).

### 6.6 const

`const` documents intent and lets the compiler check it.

- **MEM-20 REC** A pointer parameter the function doesn't write through is `const T*`. String literals are always `const char*`. `const` locals are encouraged.

## 7. Files and modules (FILE)

### 7.1 Project folders

Every project has the same top-level layout.

- **FILE-1 MUST** Top-level folders: `include/<project>/` for public headers, `src/` for sources and private headers, `tests/` for testers, `third_party/` for vendored code.
- **FILE-2 REC** A module may have its own subfolder in `src/` and `include/<project>/`. Tightly coupled modules may share one.

```text
project/
        include/project/
                qts_timer.h
        src/
                qts/
                        qts_timer.c
                        qts_timer_posix.c
                        qts_timer_win32.c
                        qts_internal.h
        tests/
                qts_timer_test.c
        third_party/
```

### 7.2 Modules

A module is a prefix, a public header and its sources; everything else is hidden.

- **FILE-3 MUST** A module has one prefix, one public header, one or more source files, and optionally one private header for internals shared by its own sources.
- **FILE-4 MUST** Other modules include only a module's public header, never its private header or sources.
- **FILE-5 MUST** Anything with a lifetime is an opaque handle: the public header declares the struct but never defines it. Only plain data structs are defined in public headers.
- **FILE-6 MUST** Every function and global not declared in a header of its module is `static`. Missing-declaration warnings enforce it (Appendix C).
- **FILE-7 SHOULD** One source file covers one concern. About 1000 lines is a signal to split it.

```c
// Public header: users only ever hold a pointer.
typedef struct QTS_Timer QTS_Timer;
```

### 7.3 Header files

Every header has the same skeleton (Q8) and compiles on its own.

- **FILE-8 MUST** Header order: SPDX line and file comment, include guard, includes, `extern "C"` guard, macros and constants, types, prototypes, inline functions, closing guards.
- **FILE-9 MUST** Include guards use `#ifndef` / `#define` / `#endif`, never `#pragma once`.
- **FILE-10 MUST** The guard name is the file name in upper case without extension, plus `_HEADER_GUARD`: `qts_timer.h` uses `QTS_TIMER_HEADER_GUARD`.
- **FILE-11 MUST** Every header includes everything its own declarations need.
- **FILE-12 MUST** A module's headers are the only place that lists the modules it uses. Dependencies the public API needs go in the public header; dependencies only the implementation needs go in the private header.
- **FILE-13 MUST** Use `<>` for standard library and third-party headers, `""` for project headers.
- **FILE-14 MUST** Group prototypes in blocks by the source file that defines them, each block with a title comment naming that file.

```c
// ---- qts_timer.c ----
QTS_Timer* QTS_TimerCreate(const char* ptrc_name, uint64_t interval_ns);
void QTS_TimerDestroy(QTS_Timer* ptro_timer);

// ---- qts_timer_posix.c, qts_timer_win32.c ----
uint64_t QTS_timer_read_ticks(void);
```

### 7.4 Source files

A source file includes little, defines helpers before use, and mirrors its header.

- **FILE-15 MUST** A source file includes only its own module's headers and standard library headers.
- **FILE-16 MUST** Include order: own public header first (proves it compiles alone), then the private header, then standard headers. Alphabetical within a group, blank line between groups.
- **FILE-17 MUST** Source order: SPDX line and file comment, includes, private macros and constants, private types, static globals, functions.
- **FILE-18 MUST** Functions are ordered bottom-up: a helper is defined before its first caller, so no forward declarations are needed. Public functions follow the header's order.

See also: Q8 (source skeleton).

### 7.5 Extensions and platform code

Platform differences live in whole files, never in fragments.

- **FILE-19 MUST** Use `.c`/`.h` for C and `.cpp`/`.hpp` for C++. A header used from both is a `.h` with an `extern "C"` guard.
- **FILE-20 MUST** Headers are platform independent. Platform code goes in suffixed source files (`qts_timer_posix.c`, `qts_timer_win32.c`); portable files have no suffix.
- **FILE-21 MUST** Compile out whole functions or whole files, never fragments of functions or expressions.
- **FILE-22 MUST** Comment the condition after any non-trivial `#endif`.

```c
#if defined(QTS_ENABLE_PROFILER)
static void profiler_dump(void)
{
        ...
}
#endif // QTS_ENABLE_PROFILER
```

### 7.6 Tests

Every module has a tester, kept apart from the sources.

- **FILE-23 MUST** Every module has a tester at `tests/<module>_test.c` (or `.cpp`).
- **FILE-24 MUST** Testers live only in `tests/`, never in `src/`.

## 8. Types, macros and preprocessor (TYP)

### 8.1 Types and typedefs

A typedef hides what a type is, so it is kept for the fundamental units of the system.

- **TYP-1 MUST** Type names are prefix + PascalCase, typedef'd or not: `QTS_Timer`, `struct QTS_Rect`.
- **TYP-2 MUST** Use a typedef only for opaque handles, ID types, flag types, and fixed-width or configuration-dependent integer aliases.
- **TYP-3 MUST** Plain structs are written with the keyword: `struct QTS_Rect rect;`.
- **TYP-4 MUST** A typedef'd struct, union or enum has a tag with the same name.
- **TYP-5 MUST** Use `<stdint.h>` and `<stddef.h>` types (`uint32_t`, `size_t`). No own short aliases such as `u32`.

```c
typedef struct QTS_Window QTS_Window;           // opaque handle
typedef uint32_t QTS_WindowID;                  // ID, 0 = invalid

struct QTS_Rect {
        int32_t x;
        int32_t y;
        int32_t width;
        int32_t height;
};
```

### 8.2 bool, enums and flags

Pick the type that says what the value means.

- **TYP-6 MUST** Use `bool` from `<stdbool.h>` for truth values.
- **TYP-7 MUST** No `bool` in layout-sensitive structs (file formats, network packets, hardware); use a fixed-width integer.
- **TYP-8 SHOULD** Replace several related `bool` members with one flags value.
- **TYP-9 SHOULD** Use an `enum` for a set of related constants.
- **TYP-10 MUST** Bit flags are a fixed-width unsigned integer plus `#define`s, not an enum. The typedef is optional.

```c
typedef uint32_t QTS_WindowFlags;

#define QTS_WINDOW_FLAG_RESIZABLE  0x00000001u
#define QTS_WINDOW_FLAG_HIDDEN     0x00000002u
```

### 8.3 Macros

A function is safer than a macro; when a macro is needed, it follows the kernel's safety rules.

- **TYP-11 SHOULD** Prefer a `static inline` function (named `inl_`, NAM-26) over a function-like macro.
- **TYP-12 MUST** Inline only functions of about 3 lines or fewer.
- **TYP-13 MUST** Wrap multi-statement macros in `do { ... } while (0)`.
- **TYP-14 MUST** No hidden control flow in macros: no `return`, `goto` or `break`.
- **TYP-15 MUST** A macro never depends on a local variable with a magic name.
- **TYP-16 MUST** Never use a macro as an l-value.
- **TYP-17 MUST** Parenthesize every argument and the whole expression. Avoid evaluating an argument twice.

```c
#define QTS_MAX_TEXTURE_SIZE    (16 * 1024)
#define QTS_mc_clamp(v, lo, hi) ((v) < (lo) ? (lo) : ((v) > (hi) ? (hi) : (v)))

static inline int32_t inl_rect_area(const struct QTS_Rect* ptrc_rect)
{
        return ptrc_rect->width * ptrc_rect->height;
}
```

The `QTS_mc_clamp()` macro evaluates `v` twice; prefer an `inl_` function where the type is known (TYP-11, TYP-17).

## 9. C++ additions (CPP)

### 9.1 Scope of C++ rules

C and C++ share one rule set; this chapter only adds what C++ needs.

- **CPP-1 MUST** Chapters 1 to 8 apply to C++ unchanged, except where a rule here replaces them.

### 9.2 Classes

Class layout is fixed, and headers hold declarations.

- **CPP-2 MUST** Class members are ordered public, protected, private. Within each: types, constructors and destructor, functions, data members.
- **CPP-3 MUST** Function bodies go in the `.cpp`, except templates and trivial functions of about 3 lines or fewer.
- **CPP-4 SHOULD** Member functions use lower `snake_case`: `set_interval()`. Major functions may use PascalCase like core functions (NAM-9), at the author's judgment: `Draw()`.

### 9.3 Resources and ownership

RAII does the job of the CLEANUP section, and smart pointers carry the ownership prefixes.

- **CPP-5 MUST** RAII replaces the CLEANUP section: no `goto` and no `cleanup:` label in C++. Destructors release in reverse order on scope exit. The INIT and WORK markers stay.
- **CPP-6 MUST** No bare `new` or `delete` outside a class that owns the resource.
- **CPP-7 MUST** `std::unique_ptr` is the default owner and counts as `ptro_`. `std::shared_ptr` is used only for truly shared ownership and counts as `ptrrc_`.
- **CPP-8 MUST** A raw pointer or reference always borrows. Use a reference when the argument is required, a pointer when it is optional.
- **CPP-9 MUST** Wrap a C handle in a `std::unique_ptr` with its destroy function as the deleter.
- **CPP-10 SHOULD** Follow the rule of zero: no hand-written copy, move or destructor unless the class owns a raw resource.
- **CPP-11 MUST** `std::span` and `std::string_view` replace the pointer-and-count pair of MEM-16.

### 9.4 Errors

C++ uses the same error model as C: failure is a return value, never an exception.

- **CPP-12 MUST** No exceptions in own code.
- **CPP-13 MUST** Failable operations return `bool`, `std::optional<T>`, or `std::expected<T, E>` when the reason matters.
- **CPP-14 MUST** A type whose setup can fail has a private constructor and a static `create()` returning `std::optional` or a null `std::unique_ptr`.
- **CPP-15 MUST** Destructors and move operations never fail and are `noexcept`.
- **CPP-16 MUST** Catch third-party exceptions where the library is called and turn them into return values.

```cpp
namespace QTS {

class Texture {
public:
        static std::unique_ptr<Texture> create(std::string_view path);
        ~Texture() noexcept = default;

private:
        using SdlTexturePtr = std::unique_ptr<SDL_Texture,
                                              decltype(&SDL_DestroyTexture)>;

        Texture() = default;

        SdlTexturePtr ptro_texture{nullptr, &SDL_DestroyTexture};
};

} // namespace QTS
```

## Appendix A. Safety-critical rules (SC)

These rules are optional for normal code. Use them where a failure can cause harm or data loss.

### A.1 Asserts

Asserts catch programmer bugs early; they never handle runtime errors.

- **SC-1** Never assert on runtime errors (missing file, bad input, out of memory). Return failure (ERR-1, ERR-8). *Why: release builds remove asserts.*
- **SC-2** Catch programmer bugs, such as a broken invariant, with `assert()` in internal code. *Why: debug builds stop at the bug, not later.*
- **SC-3** An `assert()` never contains code that must run. *Why: it disappears with `NDEBUG`.*
- **SC-4** Use `static_assert` wherever the compiler can check something. *Why: it costs nothing at run time.*
- **SC-5** Public functions may also assert required pointers on entry, in addition to returning the failure value (ERR-14). *Why: misuse shows up in debug builds.*

```c
static_assert(sizeof(struct QTS_FileHeader) == 16, "header layout changed");

static void node_link(struct QTS_Node* ptrb_node, struct QTS_Node* ptrb_next)
{
        assert(ptrb_node != ptrb_next);
        ptrb_node->ptrb_next = ptrb_next;
}
```

### A.2 Checked results

The compiler checks that no failure is silently ignored.

- **SC-6** Mark every failable function `[[nodiscard]]` (C23, C++17), or `QTS_NODISCARD` over `__attribute__((warn_unused_result))` for older C. *Why: an ignored failure is a hidden bug.*
- **SC-7** Ignore a result deliberately only with a `(void)` cast and a comment saying why it is safe.

```c
        // Best effort: a missing cache file is rebuilt on the next start.
        (void)QTS_cache_save(ptrb_cache);
```

### A.3 Persistent data

Data read back from disk or the network is checked before use.

- **SC-8** Every file or message starts with a magic number, a format version and the payload size, and ends with a checksum such as CRC32.
- **SC-9** Verify all of them before using any data. A mismatch is a runtime error (ERR-1, ERR-8), never an assert.
- **SC-10** Save by writing a temporary file and renaming it over the old one, so a crash never leaves a half-written file (ERR-15 applied to disk).

```c
struct QTS_FileHeader {
        uint32_t magic;                         // QTS_FILE_MAGIC
        uint16_t version;                       // Format version.
        uint16_t reserved;                      // Always 0.
        uint64_t payload_size;                  // Bytes after the header.
};
```

## Appendix B. Safe-coding tips

One line each, grouped by when you need them.

| Group | Tip |
| --- | --- |
| Testing | Give the allocator a test mode that fails the Nth allocation. Loop N = 1, 2, 3 until the call succeeds; every run must return failure, keep state unchanged (ERR-15) and leak nothing. |
| Testing | Run testers under AddressSanitizer and UndefinedBehaviorSanitizer. |
| Build | Treat warnings as errors in CI (`-Werror`). Run clang-tidy. |
| Integers | Check for overflow before arithmetic on sizes and counts. |
| Integers | Use `size_t` for sizes and counts. Don't mix signed and unsigned in comparisons. |
| Strings and buffers | Always pass the buffer size. Use `snprintf()`, never `sprintf()`, and check for truncation. |
| Control flow | Give every loop a known upper bound. |
| Control flow | Avoid recursion whose depth depends on input. No variable-length arrays. |
| Input | Treat all file and network input as hostile: validate before use. Fuzz every parser. |

## Appendix C. Tool setup

Copy these into the project root. They apply most of chapter 2 automatically.

### C.1 Compiler flags

```text
# All builds (C); for C++ drop -Wmissing-prototypes        FILE-6
-Wall -Wextra -Wpedantic -Wmissing-declarations -Wmissing-prototypes

# Clang: check \param names and know the \owner tag         CMT-14
-Wdocumentation -fcomment-block-commands=owner

# CI
-Werror

# Test builds                                              Appendix B
-fsanitize=address,undefined -fno-omit-frame-pointer
```

### C.2 .clang-format

```yaml
BasedOnStyle: LLVM
IndentWidth: 8
TabWidth: 8
UseTab: Never                   # or ForIndentation (FMT-1)
ColumnLimit: 80
BreakBeforeBraces: Custom
BraceWrapping:
  AfterFunction: true
  AfterControlStatement: Never
  AfterStruct: false
  AfterEnum: false
  AfterUnion: false
  BeforeElse: false
  BeforeWhile: false
IndentCaseLabels: false
NamespaceIndentation: None
IndentExternBlock: NoIndent
IndentPPDirectives: None
PointerAlignment: Left
DerivePointerAlignment: false
SpaceBeforeParens: ControlStatements
AllowShortIfStatementsOnASingleLine: Never
AllowShortLoopsOnASingleLine: false
AllowShortFunctionsOnASingleLine: None
MaxEmptyLinesToKeep: 3
IncludeBlocks: Preserve
SortIncludes: CaseSensitive
AlignTrailingComments:
  Kind: Leave
ReflowComments: false
```

clang-format can only cap blank lines at 3, not require them, and it can't place member comments past column 80. Reviews check FMT-21 and CMT-23.

### C.3 .editorconfig

```ini
root = true

[*.{c,h,cpp,hpp}]
indent_style = tab              # or space (FMT-1)
indent_size = 8
tab_width = 8
max_line_length = 80
trim_trailing_whitespace = true
insert_final_newline = true
```

### C.4 Doxygen

```text
# Doxyfile: render \owner as its own section (CMT-13)
ALIASES += "owner=@par Ownership:^^"
```

clangd shows function heads on hover with no extra setup.

## Appendix D. Rule origin map

Where each guide rule came from. CS, MS, C, E and R are the project's topic rules; K and S are the kernel and SDL3 research numbers.

| Guide rules | Sources | Changes |
| --- | --- | --- |
| TRI-1 to TRI-5 | CS24, CS25, CS26, MS13, MS30, S38 |  |
| TRI-6 | CS27 |  |
| TRI-7, TRI-8 | C24 |  |
| TRI-9 to TRI-15 | E4, K46, K47 | One `cleanup:` label; reverse order is SHOULD |
| TRI-16 to TRI-19 | K38, K40, K95, K27 | K38 soft |
| TRI-20, TRI-21 | K43, K45 | K45 soft |
| FMT-1 to FMT-4 | CS34, K2, K3, K4 | Tabs or spaces; 4 nesting levels instead of 3 |
| FMT-5 to FMT-7 | K10, K11, K12 | 80 columns preferred, not enforced |
| FMT-8 to FMT-13 | K13 to K18, S73 |  |
| FMT-14 to FMT-17 | K19 to K21, K23 to K25 | Star on the type, replacing K22 |
| FMT-18 to FMT-20 | K6, K7, K8, K54 |  |
| FMT-21, FMT-22 | K41, K9 | 3 blank lines instead of 1 |
| FMT-23, FMT-24 | CS35, K102 |  |
| NAM-1 to NAM-3 | Naming case table, K26, K55, S5 | Each kind of name has its own case |
| NAM-4 to NAM-7 | CS3, CS28, S6 | Namespace reflects the prefix, not all caps |
| NAM-8 to NAM-14 | Naming word order, S9, S10, S11, S12, K68 | Object first; `_lst`/`_arr` and `_count` suffixes |
| NAM-15 to NAM-17 | K28, K29, S14, S26 |  |
| NAM-18 to NAM-21 | MS1, MS21 | `ptr_` default, `ptrx_` exception |
| NAM-22 to NAM-24 | Naming shape markers, MS31, MS32 | `inl` moved to NAM-26 |
| NAM-25, NAM-26 | K57, K58 | `mc_` prefix for lower-case macros; `inl_` prefix |
| CMT-1 to CMT-5 | C1 to C5, K50, K51, K53, K101 |  |
| CMT-6 to CMT-8 | C6, C7, S59, S61 |  |
| CMT-9 to CMT-15 | C8 to C11, C22, S54, S61 |  |
| CMT-16 to CMT-19 | C12 to C15, K54 |  |
| CMT-20 to CMT-22 | C16 to C19, MS29, MS30 |  |
| CMT-23 to CMT-25 | C20, C21 |  |
| ERR-1 to ERR-7 | E1, E3, K68, K69, S27, S28, S37, MS16 | `bool` instead of K67's `-Exxx` |
| ERR-8 to ERR-12 | E2, S31 to S35 |  |
| ERR-13, ERR-14 | S38, MS15 | Assert part moved to SC-5 |
| ERR-15 to ERR-18 | R1, R2, R3, K49 | K49 is REC |
| MEM-1 to MEM-7 | MS2 to MS7, MS22, S50, S51 |  |
| MEM-8 to MEM-12 | MS8 to MS12, S48, S49, S52, S55, S56 |  |
| MEM-13 to MEM-15 | MS18, MS19, K80 | K80 for C only |
| MEM-16 to MEM-18 | MS20, S53 | Count through an out-parameter |
| MEM-19, MEM-20 | MS14, MS17, S54 | MS17 is REC |
| FILE-1 to FILE-7 | CS1 to CS6, CS16, CS23 |  |
| FILE-8 to FILE-14 | CS7 to CS12, CS33, S57 | Guard name replaces S7 |
| FILE-15 to FILE-18 | CS11, CS13, CS14, CS15 |  |
| FILE-19 to FILE-24 | CS17, CS18, CS20, CS21, CS22, K85, K86, K89 |  |
| TYP-1 to TYP-5 | K32, K34, S24, naming typedef list | `<stdint.h>` replaces K36 |
| TYP-6 to TYP-10 | K56, K71, K72, K73, S17, S20 |  |
| TYP-11 to TYP-17 | K58, K60 to K65 |  |
| CPP-1 to CPP-4 | CS19, CS30, CS31 |  |
| CPP-5 to CPP-11 | CS32, MS23 to MS28 |  |
| CPP-12 to CPP-16 | E5 |  |
| SC-1 to SC-10 | E6, E7, MS15, checksum decision | Optional, safety-critical only |
| Appendix B, C | K49, K102, CS16, C23 |  |

**Not adopted**

| Rule | Why |
| --- | --- |
| K22 star next to the name | The star goes on the type (FMT-17) |
| K35 sparse typedefs | Kernel tool only |
| K36 `u8` to `u64` aliases | `<stdint.h>` types (TYP-5) |
| K42 `EXPORT_SYMBOL` | Kernel only |
| K47 descriptive labels | The only label is `cleanup:` (TRI-9) |
| K48 one label per step | One cleanup section (TRI-9) |
| K67 `0` / `-Exxx` returns | `bool` or result enum (ERR-1, ERR-2) |
| S7 `SDL_file_h_` guards | `_HEADER_GUARD` names (FILE-10) |
| S8 verb first | Object first (NAM-8) |
| CS29 one class per file pair | Dropped in the structuring discussion |

## Open points

None. The points raised while writing were settled on 16 Dec 2026.
