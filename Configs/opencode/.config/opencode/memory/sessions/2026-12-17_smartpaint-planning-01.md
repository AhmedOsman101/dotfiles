# SmartPaint Assignment II planning and baseline audit

**Date**: 2026-12-17
**Checkpoint**: 01
**Context**: auto
**Project**: java-gui

Official Assignment II PDF is binding; Lecture 1 Swing spec is invalid. User decisions: one JavaFX program, Maven+OpenJFX 21/JDK 21, EllipseShape as 5th shape, hybrid click-to-place + press-drag-to-size, doc skeletons now. Teammate's working project in java-gui/.tmp audited: zero critical defects; F1 blocking (plain click places nothing because handleReleased always calls defineByDrag on zero delta), F4 missing D4 evaluation/UI evidence, F2 two toolbar lambdas lack try/catch/finally, F3 %.2f serialization loses sub-0.005 shapes, F5 exec plugin undeclared. Recommend adopt-and-harden (ADR 0003). Created docs/SPEC.md, REPORT.md, TEST_PLAN.md, adr/0001-0003.md, plans/2026-12-17-smartpaint.md. Verified mvn -o compile works; mvn -o exec:java -Dexec.mainClass=smartpaint.tests.LogicTests already passes 12/0; mvn -o clean fails due broken local maven-clean-plugin. Deadline 2026-12-25; Task 2 must be handwritten.
