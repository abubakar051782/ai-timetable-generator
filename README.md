# AI University Timetable Generator

A small Python app that builds a clash-free weekly timetable for a university. It runs in a Jupyter notebook with a simple form, so no code editing is needed.

This was my Artificial Intelligence Lab project.

![Generated timetable](images/generated.png)

## What it does

- Takes the number of teachers, classrooms and lab rooms, plus the courses and labs of each section
- Checks if a timetable is possible, and says what to add or remove if it is not
- Shares classes between teachers so the workload stays balanced
- Builds a timetable with no teacher, section or room clash
- Shows one table per section and one per teacher
- Saves the result as `timetable.html` and `timetable.csv`

## How it works

The timetable is treated as a constraint satisfaction problem and solved with a greedy search:

1. Split every course and lab into weekly sessions.
2. Place the labs first, because they need 2 slots in a row.
3. For each session, skip the positions that clash and take the one with the best score. The score prefers quiet days, early slots and no gaps.
4. If a session has no free position, start again in a new random order (60-second limit).
5. Check the finished timetable once more for clashes.

It does not use machine learning. It is a search-based AI method.

## Run it

```bash
pip install -r requirements.txt
jupyter lab Timetable_Generator.ipynb
```

Then choose **Run > Run All Cells** and fill in the form under the last cell.

## Screenshots

**Adding a section**

![Section form](images/section_form.png)

**One section's timetable**

![Section timetable](images/section_timetable.png)

**Impossible input is explained**

![Impossible input](images/impossible_input.png)

The sections and courses shown are sample data. The generated files are in `sample_output/`.

## Settings

Days, working hours, break time and class length can be changed at the top of Cell 1. The default is Monday to Friday, 8:00 to 4:00, with a break from 1:00 to 2:00.

## Limitations

- Teachers are named T1, T2 and so on. You cannot yet choose who teaches which course.
- Teachers' free days and preferred hours are not supported.
- The timetable is clash-free, but it may not be the best possible one.
- Do not name a section like a teacher (for example `T1`), because the clash check mixes them up.

## Built with

Python, Jupyter Notebook, ipywidgets
