<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/syntax-platform/syntax/main/public/assets/syntax-pixel-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/syntax-platform/syntax/main/public/assets/syntax-pixel-banner-light.png" />
    <img alt="Syntax Course" src="https://raw.githubusercontent.com/syntax-platform/syntax/main/public/assets/syntax-pixel-banner-light.png" width="100%" />
  </picture>
</p>

<h1 align="center">Syntax Course</h1>

<p align="center">The first home of the Syntax course core. It now lives inside the Syntax repository.</p>

> [!IMPORTANT]
> **Retired.** The course core moved into [`packages/course`](https://github.com/syntax-platform/syntax/tree/main/packages/course) in the Syntax repository, where it keeps growing. This copy stopped on 2026-12-11; the repository will be archived and kept read-only. Open issues and pull requests on [syntax-platform/syntax](https://github.com/syntax-platform/syntax).

## What It Was

The course core as it was on 2026-12-11: one shared idea of what a course is, written in TypeScript.

| Piece | What it does |
| :--- | :--- |
| The document (`Course`) | Plain JSON. A course has lessons, a lesson has pages, and each page is one component of a declared kind. |
| The checker (`checkCourse`) | Returns every problem at once, each with where it is and what to write instead. |
| The edits (`applyOp`, `listOps`) | Every change is a named operation that checks its arguments and returns its own undo. |
| The store and views | One storage interface, progress kept apart from the course, and a registry of views and page renderers. |
| The CLI (`syntax-course`) | `new`, `check`, `work`, `apply`, `ops`, `schema` and `kinds` on a `.syntax` course file. |

## Run It

```sh
git clone https://github.com/syntax-platform/syntax-course.git
cd syntax-course
npm install
npm run check   # types and tests
```

## License

This repository has no license file yet, so the default copyright applies. The owner will choose one licence for all Syntax repositories.
