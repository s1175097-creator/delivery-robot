# Delivery Robot · 小小快递员

An algorithm-teaching game for INT6064 *Coding and Computational Thinking* (Individual Teaching Module).

**Play it:** https://s1175097-creator.github.io/delivery-robot/

## What it teaches

Students do not steer the robot. They **write a program** — forward, turn left, turn right, repeat N times — and press Run.
The robot executes one instruction at a time; if an instruction does not fit the map, it stops and reports **which instruction failed**, so the student debugs one line instead of rewriting everything.

| Level | Task | Computational thinking |
|---|---|---|
| 1 Straight delivery | collect the parcel, go straight home | algorithm (sequence) |
| 2 Around the walls | route around obstacles | decomposition |
| 3 The power of repeat | a route with an obvious pattern | pattern recognition + loops |

Stars reward **shorter programs**, so students evaluate solutions rather than simply passing.

## Target learners

Upper primary to junior secondary (P5–S2), one 40-minute lesson.

## How to run

Open `index.html` in any modern browser. No installation, no account, no internet.

## Platform justification

Browser + JavaScript is the "other justified platform" allowed by the course guidelines:

1. Students type instructions, which is closer to writing a program than dragging blocks, but without Python's syntax load.
2. Hong Kong school laptops often block installations; a single HTML file runs anywhere.
3. The source is readable, so students can move from *playing* to *reading* to *modifying* the code — something Scratch does not support.

## Teacher materials

Lesson plan, CT mapping, assessment, differentiation and design limitations are in `Teacher_Notes_Delivery_Robot.docx`.
The 150–300-word artifact description is in `Artifact_Description_Delivery_Robot.docx`.

## Limitations

The game teaches sequencing and repetition but not selection (if-statements); a follow-up lesson is needed for conditionals.
The star rating rewards short programs, so the teacher should also ask for readable ones.
