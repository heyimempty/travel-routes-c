# Travel Routes in C

Travel route management in C with dynamic data structures (linked lists) and a genetic algorithm for route optimisation.

The code has two parts:

- A genetic algorithm that evolves round-trip routes through a set of cities, using their `x` and `y` coordinates.
- Linked-list data structures and functions to manage clients, cities and trips.

Current status: `main()` only runs the genetic algorithm (`doseed(); init_ag();`). The client, city and trip functions are implemented in `main.c` and declared in `projeto.h`, but nothing calls them yet: there is no menu or user interface.

## Features

### Genetic algorithm

- A chromosome is a route: an array of genes (cities). The first and last city are always the same, so the route is a round trip.
- Populations of 10 chromosomes over 20 generations, with 20 cities per route (`MAX_GENERATIONS`, `POP_SIZE`, `CHROMOSOME_SIZE` in `projeto.h`).
- Fitness is `1 / sqrt(sum of squared distances between consecutive cities)`, so shorter routes score higher.
- Selection by roulette wheel, with elitism (the 4 best chromosomes are kept, `ELITISM_SIZE`).
- Crossover by slicing two parent routes; duplicated cities are replaced with cities read back from the input file.
- Swap mutation with probability 0.5 (`MUTATION`).
- Every generation is stored as a node in a linked list of populations and the whole list is printed at the end (chromosomes, genes and fitness).

### Linked lists

- Clients: insert, remove, find by NIF or name, print and sort by NIF.
- Cities: insert, remove, find, print, and edit information and points of interest.
- Trips: insert, remove, find by NIF or name, edit the cities or name of a trip and print the trips of a client.

## Tech stack

- C, with the standard library plus `<sys/time.h>` (`gettimeofday`, used to seed the random generator) and `<math.h>`.
- Written for a POSIX-style toolchain (Linux, macOS or MinGW).

## Project layout

```
main.c      Genetic algorithm, linked-list implementations and main()
projeto.h   Structs, genetic-algorithm parameters and function declarations
```

## Input data

The program reads a file called `cities.txt` from the working directory. It is not included in this repository. Each line must hold one city as `id`, `x`, `y` and `name`, separated by single characters (the code reads each line with the format `%d%*c%d%*c%d%*c%s`), for example:

```
1;10;20;Porto
```

The file needs at least 20 cities, since `CHROMOSOME_SIZE` is 20. City names must not contain spaces and must be shorter than 20 characters.

## Build and run

Any C compiler should work. For example, with GCC (not tested here):

```bash
gcc main.c -o travel-routes -lm
./travel-routes
```

Run it from the directory that contains `cities.txt`.

## Known limitations

- Populations are copied between generations by struct assignment, so chromosomes in different generations can share the same gene arrays. Treat the genetic algorithm as a learning project rather than a tuned optimiser.
- The fitness uses the square root of the summed squared distances, not the sum of the distances themselves.
- The program prints every generation but does not report the best route found.
- The header declares `insert_cliente_cabeca`, but `main.c` defines `insert_cliente`.

## Authors

- Gil Silva
- João Silva
