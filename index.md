---
title: Welcome to my blog!
date: 2026-12-14
---
## My Python Tower of Hanoi solution!
```python
def hanoi_solver(num_of_disks):
    rods = [[*reversed(range(1, num_of_disks + 1))], [], []]
    solve_steps = [' '.join(str(rod) for rod in rods)]
    start = 0
    aux = 1
    target = 2
    if len(rods[0]) % 2 != 0:
        aux = 2
        target = 1
    temp = 0
    while len(rods[2]) != num_of_disks:
        if len(rods[0]) != num_of_disks:
            if empty_rod(rods) is not None:
                rods = move(rods, find_biggest(rods), empty_rod(rods))
            else:
                rods = move(rods, find_biggest(rods, True), find_biggest(rods))
            solve_steps.append(' '.join(str(rod) for rod in rods))
            temp = start
            start = target
            target = aux
            aux = temp
        
        rods = move(rods, start, aux)
        solve_steps.append(' '.join(str(rod) for rod in rods))
        if num_of_disks == 1:
            break
        rods = move(rods, start, target)
        solve_steps.append(' '.join(str(rod) for rod in rods))
        rods = move(rods, aux, target)
        solve_steps.append(' '.join(str(rod) for rod in rods))

    return '\n'.join(solve_steps)

def move(rods, start, end):
    rods[end].append(rods[start][-1])
    rods[start].pop()
    return rods

def find_biggest(rods, next_in_line = False):
    biggest = 0
    index = 0
    for i, rod in enumerate(rods):
        if not rod:
            continue
        elif rod[-1] > biggest:
            biggest = rod[-1]
            index = i
    if next_in_line:
        biggest = 0
        ignore_index = index
        for i, rod in enumerate(rods):
            if not rod or i == ignore_index:
                continue
            elif rod[-1] > biggest:
                biggest = rod[-1]
                index = i
    return index

def empty_rod(rods):
    for i, rod in enumerate(rods):
        if not rod:
            return i
```
