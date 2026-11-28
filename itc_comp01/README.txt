ITC-2007 Track 3 (Curriculum-based Course Timetabling), instance comp01 (Fis0506-1), real data from the University of Udine.
Source file: comp01.ctt (from the itc2007-cct archive). The CSV files are the same data in tables.
comp01_classes.csv: every lecture is one class (160 classes). Use this as the program input.
comp01_courses.csv: course, teacher, number of lectures, minimum working days, number of students.
comp01_rooms.csv: room and capacity. comp01_curricula.csv: groups of courses that share students (cannot be at the same time).
comp01_unavailability.csv: course cannot be in this day and period (day and period start at 0).
comp01_slots.csv: 30 periods (5 days x 6 periods), same size as the IIUC routine.
