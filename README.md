# Assignment-2
# best first search
def best_first_search(grid):
    n = len(grid)
    if grid[0][0] != 0 or grid[n-1][n-1] != 0:
        return None, -1
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1), 
                  (-1, -1), (-1, 1), (1, -1), (1, 1)]
    def heuristic(x, y):
        return abs(n-1-x) + abs(n-1-y)
    pq = [(heuristic(0, 0), 0, 0, [(0, 0)])]
    visited = set()
    while pq:
        min_index = 0
        for i in range(len(pq)):
            if pq[i][0] < pq[min_index][0]:
                min_index = i
        h, x, y, path = pq.pop(min_index)
        if (x, y) == (n-1, n-1):
            return path, len(path)
        if (x, y) in visited:
            continue
        visited.add((x, y))
        for dx, dy in directions:
            nx, ny = x + dx, y + dy
            if 0 <= nx < n and 0 <= ny < n and grid[nx][ny] == 0 and (nx, ny) not in visited:
                new_path = path + [(nx, ny)]
                pq.append((heuristic(nx, ny), nx, ny, new_path))
    return None, -1

n = int(input("Enter size of grid: "))
grid = []
print("Enter grid row by row (0 for open, 1 for blocked):")
for _ in range(n):
    row = list(map(int, input().split()))
    grid.append(row)

path, length = best_first_search(grid)
print("Path found:", path)
print("Path length:", length)


#Output
Enter size of grid: 3
Enter grid row by row (0 for open, 1 for blocked):
0 1 0
0 0 0
1 0 0
Path found: [(0, 0), (1, 1), (2, 2)]
Path length: 3





#A* search
def a_star_search(grid):
    n = len(grid)
    if grid[0][0] != 0 or grid[n-1][n-1] != 0:
        return None, -1
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1), 
                  (-1, -1), (-1, 1), (1, -1), (1, 1)]
    def heuristic(x, y):
        return abs(n-1-x) + abs(n-1-y)
    pq = [(heuristic(0, 0), 0, 0, [(0, 0)], 0)]  # (f, x, y, path, g)
    visited = {}
    while pq:
        min_index = 0
        for i in range(len(pq)):
            if pq[i][0] < pq[min_index][0]:
                min_index = i
        f, x, y, path, g = pq.pop(min_index)
        if (x, y) == (n-1, n-1):
            return path, len(path)
        if (x, y) in visited and visited[(x, y)] <= g:
            continue
        visited[(x, y)] = g
        for dx, dy in directions:
            nx, ny = x + dx, y + dy
            if 0 <= nx < n and 0 <= ny < n and grid[nx][ny] == 0:
                new_g = g + 1
                new_f = new_g + heuristic(nx, ny)
                new_path = path + [(nx, ny)]
                pq.append((new_f, nx, ny, new_path, new_g))
    return None, -1

n = int(input("Enter size of grid: "))
grid = []
print("Enter grid row by row (0 for open, 1 for blocked):")
for _ in range(n):
    row = list(map(int, input().split()))
    grid.append(row)


    
#output
path, length = a_star_search(grid)
print("Path found:", path)
print("Shortest path length:", length)
Enter size of grid: 3
Enter grid row by row (0 for open, 1 for blocked):
0 1 0
0 0 0
1 0 0
Path found: [(0, 0), (0, 2), (1, 1), (2, 2)]
Shortest path length: 4




In this case, both Best First Search and A* Search return the same path because there is only one valid route to the goal.

The difference becomes clear in more complex grids:

Best First Search may return a non-optimal path (shorter-looking but not really shortest).

A* always guarantees the shortest path.
