# UniOptimus

UniOptimus is a campus simulator built with C++17, Flask and JavaScript. It shows how the choice of algorithm changes with the question you ask about a campus.

| Question | Approach | Source |
| --- | --- | --- |
| What's the shortest route between two buildings? | Dijkstra's algorithm on a weighted graph | [Navigation](navigation.h) |
| What's the cheapest way to connect all the buildings? | Kruskal's minimum spanning tree with disjoint sets | [Network](network.h) |
| How many activities fit in a day without overlapping? | Greedy selection by earliest finish time | [Scheduler](scheduler.h) |
| How can students be sorted and found by ID? | Merge sort, binary search and hash maps | [Registry](student_registry.h) |

## How a request works

The [browser client](script.js) sends a request to [Flask](server.py) on port 5000. Flask starts the [C++ program](main.cpp), passes input through standard input and returns the result to the browser. The student registry stores records in `records.dat`.

## Run locally on Windows

Install Python 3 and a C++17 compiler such as MinGW-w64 with `g++` on your PATH. Run these commands in PowerShell.

```powershell
git clone https://github.com/VIVEK-27UX/Unioptimus.git
cd Unioptimus
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install flask flask-cors
g++ -std=c++17 main.cpp -o a.exe
.\.venv\Scripts\python.exe server.py
```

Keep that terminal open. Flask expects `./a.exe` in its working directory. In a second terminal, open the same project folder and serve the frontend.

```powershell
python -m http.server 5500 --bind 127.0.0.1
```

Open [the campus simulator](http://127.0.0.1:5500/index.html). Try a route between two buildings, then compare the result with the network module's plan for connecting the whole campus.

## Author

[Vivek Mainali](https://github.com/VIVEK-27UX) · B.Tech Computer Science and Engineering, Graphic Era Deemed to be University
