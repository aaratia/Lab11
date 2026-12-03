import os
import matplotlib.pyplot as plt

def load_data():
    students = {}
    if os.path.exists('data/students.txt'):
        with open('data/students.txt') as f:
            for line in f:
                line = line.strip()
                if line:
                    students[line[3:].strip().lower()] = line[:3]
                    students[line[3:].strip()] = line[:3]

    assignments = {}
    total_pts = 0
    if os.path.exists('data/assignments.txt'):
        with open('data/assignments.txt') as f:
            lines = [l.strip() for l in f if l.strip()]
            i = 0
            while i < len(lines):
                if not lines[i][0].isdigit():
                    name = lines[i]
                    aid = lines[i+1]
                    pts = float(lines[i+2])
                    assignments[name.lower()] = (aid, pts)
                    assignments[name] = (aid, pts)
                    total_pts += pts
                    i += 3
                else:
                    parts = lines[i].split()
                    if len(parts) >= 3:
                        aid = parts[0]
                        pts = float(parts[1])
                        name = " ".join(parts[2:])
                        assignments[name.lower()] = (aid, pts)
                        assignments[name] = (aid, pts)
                        total_pts += pts
                    i += 1

    if total_pts == 0:
        total_pts = 1000.0

    submissions = []
    sub_dir = 'data/submissions'
    if os.path.exists(sub_dir):
        for fn in os.listdir(sub_dir):
            fp = os.path.join(sub_dir, fn)
            if os.path.isfile(fp):
                with open(fp) as f:
                    for line in f.read().strip().splitlines():
                        line = line.strip()
                        if line:
                            parts = line.replace('|', ' ').split()
                            if len(parts) >= 3:
                                submissions.append((parts[0], parts[1], float(parts[2])))

    return students, assignments, submissions, total_pts

def main():
    students, assignments, submissions, total_pts = load_data()
    
    print("1. Student grade")
    print("2. Assignment statistics")
    print("3. Assignment graph")
    choice = input("Enter your selection: ").strip()
    
    if choice == '1':
        name = input("What is the student's name: ").strip()
        sid = students.get(name) or students.get(name.lower())
        if not sid:
            print("Student not found")
            return
            
        pts = {v[0]: v[1] for v in assignments.values()}
        earned = 0
        for sub in submissions:
            sub_sid, sub_aid, score = sub[0], sub[1], sub[2]
            if score <= 1.0:
                score *= 100
            if sub_sid == sid and sub_aid in pts:
                earned += pts[sub_aid] * (score / 100)
                
        print(f"{round((earned / total_pts) * 100)}%")
        
    elif choice == '2':
        name = input("What is the assignment name: ").strip()
        info = assignments.get(name) or assignments.get(name.lower())
        if not info:
            print("Assignment not found")
            return
        aid = info[0]
        
        scores = []
        for sub in submissions:
            sub_aid, score = sub[1], sub[2]
            if sub_aid == aid:
                if score <= 1.0:
                    score *= 100
                scores.append(score)
                
        if scores:
            print(f"Min: {round(min(scores))}%")
            print(f"Avg: {int(sum(scores) / len(scores))}%")
            print(f"Max: {round(max(scores))}%")
            
    elif choice == '3':
        name = input("What is the assignment name: ").strip()
        info = assignments.get(name) or assignments.get(name.lower())
        if not info:
            print("Assignment not found")
            return
        aid = info[0]
        
        scores = []
        for sub in submissions:
            sub_aid, score = sub[1], sub[2]
            if sub_aid == aid:
                if score <= 1.0:
                    score *= 100
                scores.append(score)
                
        if scores:
            plt.figure()
            plt.hist(scores, bins=[50, 55, 60, 65, 70, 75, 80, 85, 90, 95, 100])
            plt.savefig('assignment_graph.png')
            print("Graph saved as assignment_graph.png")
            plt.show()

if __name__ == '__main__':
    main()
