import java.util.*;

class Subject {
    String name;
    String teacher;
    String room;

    public Subject(String name, String teacher, String room) {
        this.name = name;
        this.teacher = teacher;
        this.room = room;
    }
}

public class SmartTimetable {

    static List<Subject> subjects = new ArrayList<>();
    static String[] slots = {"Slot1", "Slot2", "Slot3", "Slot4"};

    static Subject[] timetable = new Subject[slots.length];
    static boolean isSafe(Subject subject, int slotIndex) {

        for (int i = 0; i < slotIndex; i++) {
            Subject assigned = timetable[i];

            // Teacher conflict
            if (assigned.teacher.equals(subject.teacher)) {
                return false;
            }

            // Room conflict
            if (assigned.room.equals(subject.room)) {
                return false;
            }
        }

        return true;
    }

    static boolean backtrack(int subjectIndex) {

        if (subjectIndex == subjects.size()) {
            return true;
        }

        Subject current = subjects.get(subjectIndex);

        for (int i = 0; i < slots.length; i++) {

            if (timetable[i] == null && isSafe(current, i)) {

               
                timetable[i] = current;

                
                if (backtrack(subjectIndex + 1)) {
                    return true;
                }

                timetable[i] = null;
            }
        }

        return false;
    }

    static void generateTimetable() {
        if (backtrack(0)) {
            System.out.println("✅ Valid Timetable Generated:\n");
            for (int i = 0; i < slots.length; i++) {
                Subject s = timetable[i];
                System.out.println(slots[i] + " -> " + s.name +
                        " | Teacher: " + s.teacher +
                        " | Room: " + s.room);
            }
        } else {
            System.out.println("❌ No valid timetable possible.");
        }
    }

    public static void main(String[] args) {

        subjects.add(new Subject("Math", "A", "R1"));
        subjects.add(new Subject("Physics", "B", "R2"));
        subjects.add(new Subject("Chemistry", "A", "R3"));
        subjects.add(new Subject("Biology", "C", "R1"));

        generateTimetable();
    }
}
